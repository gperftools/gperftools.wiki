# gperftools/tcmalloc areas of complexity

Gperftools contains a somewhat advanced malloc, which also has several diagnostic features. Those advanced and diagnostic features rely on OS features that sometimes invoke malloc. This kind of mutual recursion creates an occasional challenge to avoid deadlocks or crashes.

## Thread-local storage
Being thread-caching malloc, we need efficient thread-local storage (commonly abbreviated as TLS) access. In addition to simple access, we need TLS storage cleanup to avoid leaking per-thread caches.

### TLS access
We distinguish systems into two classes: "good TLS" systems (Linux, BSDs, Solaris, Windows) and everyone else (this, notably, includes OSX).

On "good" systems, TLS access happens via a dedicated TLS address register (or segment offset on x86). The linker reserves the actual TLS storage. The threading library allocates this storage with the thread stack and the rest of the metadata. So, accessing TLS on such systems is fast and doesn't invoke any runtime facilities. As a result, it avoids any recursions back into malloc. Note that on ELF systems (i.e., GNU/Linux, BSDs, Solaris, etc.), we configure TLS variables with an initial-exec model to prevent dynamic linker-related runtime calls. "ELF Handling For Thread Local Storage" by Ulrich Drepper describes TLS access in detail.

"Bad" TLS systems use pthreads TLS access (via thin wrappers in threading.h). We assume that pthread_getspecific won't recurse to malloc and won't take any locks. Most implementations satisfy that assumption.

Some POSIX threads TLS implementations have a relatively small fixed-size per-thread TLS array indexed by pthread_key_t values. Both "set" and "get" operations are safe w.r.t. possible malloc recursion in those implementations. Other POSIX threads TLS implementations implement dynamically growable TLS arrays. Those do call malloc when growing TLS arrays. We implement a careful workaround to handle such recursion. See SlowTLS class in thread_cache_ptr.cc.

However, please note that we cannot protect against all cases of mutual recursion. Specifically, if the first thread's call to malloc is from pthread_setspecific, then this malloc initializes the thread's per-thread cache and calls pthread_setspecific to remember this value. Such recursion tends not to work in various ways.

Our "primary" target GNU libc is a hybrid w.r.t. malloc and TLS interaction. They have space for 32 pthread_key_t "slots" allocated with the thread's stack and the rest of the thread's metadata. Glibc mallocs additional memory when it handles more than 32 pthread_key_t-s. We usually expect to create our pthread_key_t early enough to get one of those "safe" TLS keys (numerically less than 32). We have a special disabled by-default test case that exercises what happens in the "bad" case of mutual recursion on glibc. See[ here](https://github.com/gperftools/gperftools/blob/825b6638cf76aecc5a540d3fa662d157760fc11e/src/tests/thread_dealloc_unittest.cc#L56) for an in-depth explanation and more details.

### TLS cleanup
Even on platforms with "good" TLS, we use the pthreads thread-specific storage facility to arrange for ThreadCache instances' cleanup. I.e., we have the thread_local ThreadCache pointer variable and the pthread_setspecific thingy, both pointing to the same ThreadCache. The former is used for actual ThreadCache access during allocation and deallocation, and the latter is used for cleanup.

Cleanup has one subtle aspect. Our TLS destructor might run before other libraries/modules destructors. Those destructors might use a memory allocator. We expect them to free memory, but they might allocate. Imagine that our TLS destructor cleans up and frees the ThreadCache instance. Then, the subsequent TLS destructor calls to malloc again, reinitializing ThreadCache for the thread. Thankfully, pthreads standard documents this case, requiring that runtime will continue looping over un-destroyed TLS values and destroying them up to a certain number of times. However, there are certain other things that the threading facility might destroy, including freeing memory, which happens after TLS cleanup is finished (a good example is freeing TLS storage). So we have this notable subtlety: free/operator delete will not initialize missing ThreadCache instance but will free into a central free list instead. The downside is if a thread never mallocs but only frees memory, we face a slow and unscalable path in the code. We're unaware of this happening in practice, but it could happen at some point.

Windows lacks pthreads. By the way, winpthreads that come with mingw are hopelessly incompatible with tcmalloc's assumptions by taking an internal lock even for pthread_getspecific calls. So, on Windows, we currently rely on a combination of some linker tricks (on MSVC) or DllMain callback (on mingw). Both of those lack the "looping" behavior described above, so we might occasionally leak thread caches in some cases on Windows.

### (Non)alternatives

In the modern world, there are multiple ways to do TLS. There is the C++ thread_local keyword. There is the C11 standard, which has a very pthread-like API. MSVC and gcc (on specific platforms) have their own TLS extensions from pre-standard times.

So why don't we use the C++ TLS facility for everything? We do use it for TLS access on "good" TLS platforms. But we cannot use it to arrange cleanup. Using C++ TLS for cleanup would require a non-trivial destructor for our TLS storage. The non-trivial destructor will make the C++ compiler generate a runtime call when the variable is first accessed to arrange for cleanup (on GCC-based systems, it calls __cxa_thread_atexit;[ https://godbolt.org/z/9ornPMf4q](https://godbolt.org/z/9ornPMf4q)) and that runtime call usually mallocs. We could have considered separate C++ TLS instances for the cleanup as we do with pthread_setspecific. Still, the C++ TLS cleanup facility seemingly lacks the "looping" behavior, and it would give us little benefits (maybe some Windows portability).

On "non-good" systems, we cannot rely on the C++ TLS facility at all. Examples of such systems are OSX and all GCC-based systems that use[ emutls](https://github.com/gcc-mirror/gcc/blob/ae91b5dd14920ff9671db8ff80c0d763d25f977f/libgcc/emutls.c) (e.g., QNX). The issue with those systems is that even reading trivial TLS variables (like pointers) will call into the runtime facility. And that facility allocates space for the variables, which calls back into malloc (sometimes with its internal locks held). Specifically, where pthread_getspecific will safely return a null pointer for an unset TLS variable, emutls will return the malloced address of a null-initialized pointer. I am unaware of any reasonably efficient tricks to detect and handle this use case, given that even the most trivial TLS access leads to a mutual TLS/malloc recursion. So, "bad TLS" systems only do (somewhat slower) pthreads TLS (and SlowTLS for transitions, as described above).

We could have tried using the C11 TLS API. It is similar to pthreads but is likely(?) available on MSVC (because the C++ 17 standard requires C11). But we still have to deal with mingw versions that lack C11 threads. Also, even on GNU/Linux, C11 thread support is relatively novel. So we end up with Windows doing their own WIN32-specific thing and everyone else doing pthreads (which is, in practice, more portable than the C11 standard).

## Malloc initialization

Usually, the first call to malloc in the process' lifetime happens quite early. It sometimes happens before many other facilities are initialized. For example, on FreeBSD, we cannot even call the write function (i.e., output log message) when it is that early for some obscure reason around how their thread facility initializes itself. For the same reason, pthread_self will crash if invoked early enough.

For that reason, we postpone initializing the TLS storage key. See above for details on TLS challenges.

There are a few places where we initialize things in our malloc.

Early malloc initialization happens on the first call to malloc. It initializes core data structures such as page heap, page map, central free lists, etc. See ThreadCache::InitModule. We can allocate memory at this point, but memory allocation is still slow because TLS (thread-local storage) is not fully initialized.

Late malloc initialization happens at the C++ static initializer (see TCMallocGuard class); its main job is to initialize TLS. This initialization is in ThreadCachePtr::InitThreadCachePtrLate. Its job is to allocate pthread_key_t for TLS cleanup. We do it relatively "late" and from a static initializer, first because of the FreeBSD issue mentioned above and second to ensure we're not recursing back into pthreads. I.e., the first call to malloc, and thus early initialization, could be due to some pthreads stuff calling malloc (we observe that on modern FreeBSD from some libc++ initialization bits). If we call back into pthread_key_create, that recursion will likely fail.

Another initialization happens for each created thread when it runs its first memory allocation. In this case, a ThreadCache instance is allocated and assigned to the thread's TLS.

## Malloc fast-path

A few years back, we found that the best performance is achieved if we structure performance-critical parts of the memory allocator to be as small as possible. They cover (with careful use of inlining) the most typical case of allocating relatively small objects and obtaining them from ThreadCache (which is, therefore, present). All the complications, e.g., sampling, hooks, and thread lacking thread cache, are handled by tail-calling to "slow-path" (see do_allocate_full). Tail-call is another vital aspect. While we cannot guarantee tail-call optimization, for all recent compilers, it happens automatically, and it lets compilers produce the tightest possible code. However, we have to structure the code accordingly to enable this optimization.

Notably, some of our competition has done similar optimization. For example, observe clear fast/slow path separation in[ jemalloc](https://github.com/jemalloc/jemalloc/blob/867c6dd7dc88adb0489b8b815dd70c68807325fc/src/jemalloc_cpp.cpp#L159) (and particularly, liberal and strategic use of "always-inline" and "noinline" attributes).

## pthread_atfork

When a fork call is made, the state of memory is frozen. If other threads are running, they might be "caught" in the middle of holding some lock(s) and in the middle of some destructive mutations of some state. So, a fork-frozen snapshot of memory will occasionally be in an unusable state. To prevent this issue, POSIX has pthread_atfork. This facility enables locks to be taken in the parent before the fork; then, they're released in the parent and child. So, the child gets a consistent copy of the parent's memory.

Despite threads' wide and reliable availability, some programs still use fork() for parallelism. The most famous examples are Oracle and PostgreSQL, but there are many more. For programs like these, another use of pthread_atfork is to deal with resources that are not automatically duplicated by forking—for example, memory-mapped hardware resources or shared memory segments. The best example was the NVidia drivers (e.g., see[ here](https://groups.google.com/a/chromium.org/g/chromium-dev/c/uLf5l669dCk)), where they probably needed to reinitialize some hardware state in the child to make it different from the parents'. I inspected the latest OpenGL and Vulkan drivers from NVidia, and they seemingly don't do it anymore (maybe they handle it in the kernel, or they found some other way). But in their libcuda, I see pthread_atfork still being used. It is a trivial handler, though, and they're not interacting with malloc anymore. However, some other uses of pthread_atfork in other libraries are still running non-trivial codes.

pthread_atfork is controversial. It is because mixing fork() with threads is difficult or, in fact, nearly impossible to get right due to the difficulty of controlling the order of atfork handlers. Old NVidia drivers were one example. And[ here](https://github.com/gperftools/gperftools/issues/932) is another. If some module or library (e.g., libGL or LTTng) needs to do atfork and they exercise malloc (or any other lower-level facility), their pre-fork handler must run before ours. Otherwise, their pre-fork handler will find malloc locks taken and will deadlock.

Another similar and essentially the same, but more subtle possibility is some thread holding their internal lock and sleeping on the tcmalloc lock. Then the tcmalloc lock is taken by a forking thread (by our pre-fork handler), and their atfork handler tries and deadlocks on taking the internal lock.

In general, in multi-module programs with complex dependencies, it is hard to ensure the correct order of pthread_atfork registrations is followed. This is the reason why Google's Internal policy forbids pthread_atfork usage outright. Unfortunately, I was unable to locate a copy of this policy on the general Internet, but it essentially refers to the general difficulty of ensuring the right ordering of atfork registrations.

For gperftools, we're in a privileged position as the first malloc call in the program usually happens early enough. We can perform the first (or nearly first) pthread_atfork handler registration. And with that, we can alleviate ordering concerns, at least regarding malloc. So, despite controversy and some ~good reasons not to bother with pthread_atfork, we bother, and we think we have it right. And, yes, in the wild, we face other people doing atfork handlers and fork-for-parallelism, or even fork+exec cases that are in principle okay to do without atfork handlers but which become an issue due to other people's atfork handlers. So we found that gperftools dealing with atfork is the right thing to do.

However, it is worth noting that we only take a subset of locks in our atfork handlers. We can expand this to get things right entirely. See[ here](https://github.com/gperftools/gperftools/issues/1425). But covering 100% of locks (even those "hidden" inside higher-level primitives like TrivialOnce) is not a trivial challenge.

Another notable thing is that on OSX, they have a special hook to do malloc state locking and unlocking around forks. So, on this OS, we do that instead of pthread_atfork. But we run the same code we do in atfork handlers, so all the same general concerns apply.

Finally, all programs and libraries (especially) should strongly prefer spawning processes via posix_spawn rather than manually doing fork+exec. The reason is that posix_spawn is likely to be implemented via vfork or clone with CLONE_VFORK, which bypasses atfork handlers and thus has a strong chance of avoiding any trouble. It is faster, more modern, and generally a better-designed API. All recent versions of glibc do the right thing, too, for their implementations of higher-level process spawning APIs like popen or system.

Capturing backtraces and emergency malloc

Gperftools captures backtraces in various places, such as for heap growth tracking, heap sampling, heap checker, etc. Unfortunately, there is no universally available and completely robust backtrace capturing implementation. So we have a number and let people choose at build time and run time. See[ https://github.com/gperftools/gperftools/wiki/gperftools'-stacktrace-capturing-methods-and-their-issues](https://github.com/gperftools/gperftools/wiki/gperftools'-stacktrace-capturing-methods-and-their-issues) for details.

Some backtrace capturing methods call into malloc (or other facilities that call into malloc).

To deal with such recursion, we have a special Emergency Malloc facility.

We enable Emergency Malloc mode per thread around calls to backtracing functions. Emergency Malloc reserves 16 megs of virtual address space (which lets us implement IsEmergencyPtr cheaply) and manages this memory by the LowLevelAlloc facility (which itself uses a form of skip-lists to implement a best-fit allocator efficiently). This allocator wraps one giant spinlock around all its operations, as performance is not critical. We deliberately avoid calling any malloc hooks when dealing with emergency mode allocations (so emergency allocations are invisible to things such as heap checker or heap profiler, which, among other things, prevents more backtracing recursion). Another notable thing is that we only support C malloc/free APIs to avoid performance impact, specifically avoiding sized delete cases. It enables us to keep regular deletion fast-path simple and quick by only dealing with emergency mode deletions after we find that the size class of the pointer we're freeing is unknown.

Relevant code is in thread_cache_ptr.h, emergency_malloc.{h,cc} and low_level_alloc.{cc,h}. Also, Emergency Malloc is only linked into "non-minimal" tcmalloc builds, as libtcmalloc_minimal doesn't do any backtraces.

## MallocHook_GetCallerStackTrace

As part of malloc hooks (see malloc_hooks.h header), we offer this API that allows the caller to obtain a backtrace up to the innermost memory allocator call. The hook can get part of the backtrace leading directly to the new/delete/malloc call that led to the hook being invoked instead of trying to guess the skip count or play any other tricks.

In practice, only the heap checker needs GetCallerStackTrace. The heap checker needs this for some heuristics to detect low-level system activities, like threading facilities allocating TLS. By the way, we're not able to verify those heuristics in unit tests, and there is a good chance many of them are likely obsolete.

The implementation uses GCC and ELF-specific section attribute declaration to place entry points of the allocator functions into a special ELF section. We rely on a common linker extension that "generates __{start,stop}_<section_name>" symbols. So then we can detect by instruction pointer which functions are malloc entry points, and then everything up to that place is the backtrace we want.

OSX support had a similar trick, but OSX's equivalent of the section attribute has been deprecated for some time now and has become increasingly broken. Windows never had anything for this feature.

Because we plan to discontinue heap checker support entirely, we'll also discontinue this GetCallerStackTrace feature. We'll likely keep the function to maintain format ABI compatibility, but it'll produce a regular backtrace.
