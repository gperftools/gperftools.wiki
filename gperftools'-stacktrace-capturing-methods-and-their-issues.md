gperftools offers a choice of stack trace capturing methods. Unfortunately, no stack trace capturing method in gperftools is 100% robust (I'm focusing in GNU/Linux and mostly x86).

Stack trace capturing is used in few places in malloc to capture call stack of malloc/free/mmap/etc. And it is used by cpu profiler to sample current stack trace. The latter is done from signal handler which places additional challenges, since signal handler may be called while certain locks are held.

# frame pointer

Frame pointer unwinding is simplest and fastest. And it almost never crashes (but see https://groups.google.com/forum/#!topic/gperftools/wWnRQWWQlzQ). It is usually robust w.r.t. unwinding from signal handler.

There are however two major problems with frame pointer unwinding:

* you need to build your code with -fno-omit-frame-pointer. Which may cause a tiny bit of performance regression.

* all libraries that you call need to be built with -fno-omit-frame-pointer.

So on platforms where default is to omit frame pointer (such as amd64) this may a bit tricky to set up fully. Also current arm frame pointer unwinder is built for abi that is not common anymore and thus isn't working at all in practice.

# libunwind

libunwind is the library which understands various stack unwinding formats (e.g. dwarf but other formats too) embedded in the program. libunwind also claims that it's stack trace capturing api is safe to use from signal handlers.

In theory you need to build your all your code with -fasync-unwind-tables to have working stack trace capturing from profiling signal, and this is good idea to do, but in practice, profiling seems to work fine without it.

Since stack trace capturing from unwind info requires more work than frame pointer unwinding, libunwind's methods is a lot slower than frame pointer unwinder. It is about 3 orders of magnitude slower. Which is usually not a problem, unless you're trying to use heap checker or heap profiler which may capture stack traces very often.

So in theory this is exactly what we need. And usually libunwind just works. In practice, however, there are occasional reports about deadlocks or crashes inside libunwind.

One particular source of libunwind issues is that it needs list of loaded .so modules from dynamic linker. It uses dl_iterate_phdr function for that. And that function is one cause of deadlocks when used from signal handler. It takes lock that guards list of modules. So sometimes profiling tick happens when this lock is unsafe to take and then deadlock occurs.

All recent glibc-s use recursive mutex for that lock, but there are still small window of few instructions _during_ taking the lock, where signal and another attempt to take the lock deadlocks. Recent report of such case is issue #775.

There is work around for that particular deadlock at https://github.com/alk/unwind_safeness_helper (also requires tiny bit of support from gperftools). This workaround simply produces empty stack trace when unwinding is not safe.  And is arguably too conservative. It is not merged to gperftools since it interposes itself around libdl symbols and thus cannot work in fully statically linked configuration.

We're also having occasional reports of libunwind crashes. Like issue #778 or issue #784 (this one is actually libgcc crash). Typically this seems to happen for functions where unwind information is missing. Those cases are arguably just libunwind bugs. I.e. even though it cannot unwind some function, it shouldn't crash doing so.

On ARM libunwind has additional issue w.r.t. being used from signal handler or from malloc. By default it uses fopen function to read some unwind info, which calls malloc. Recent introduction of emergency malloc feature to gperftools (released in 2.5) makes it work. There is also known workaround for this issue for older gperftools released. Which is setting environment variable UNW_ARM_UNWIND_METHOD=4.

Another possible cause of crashes for libunwind is when profiling tick happens during unloading some .so object. In that case recent glibc seems to unmap object's pages before removing it from list iterated by dl_iterate_phdr. That condition, however, is quite rare and short.

# libgcc's _Unwind_Backtrace

GCC's (and clang's) runtime has code to deal with unwinding as part of dealing with exceptions. GCC also has extension which simply returns current call stack chain without actually unwinding anything.

That code is distinct from libunwind. But note that libunwind usually interposes it's own versions of those functions when it is loaded (controlled by configure's --enable-cxx-exceptions flag).

libgcc's unwind method is not safe to use from signal handlers. One particular cause of deadlock is when profiling tick happens when program is propagating thrown exception.

Big advantage of libgcc is that it supports way more platforms then libunwind and that it is more widely used and better maintained. So it can be useful as alternative to libunwind, or when cpu profiling is not used, or when profiled code isn't dealing with exceptions. But in general it isn't good enough for all use-cases.

# libc's backtrace()

glibc's backtrace() implementation simply uses _Unwind_Backtrace from libgcc. It also dlopens libgcc at runtime on first use. And dlopen calls malloc. So using it requires emergency malloc feature. Other than that it should be mostly identical to libgcc w.r.t. features and anti-features.
