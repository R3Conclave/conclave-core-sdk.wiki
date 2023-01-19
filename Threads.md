# Using threads in enclaves

## Writing thread-safe enclaves

Writing a thread-safe enclave is no different from writing any other thread-safe code in Java as all the usual concurrency
tools are available. However, concurrency must be manually enabled, Otherwise, all calls that enter the enclave will execute
serially, blocking until the previous call ends. To opt into concurrency, you must override the `getThreadSafe` method of your enclave so that it
returns true.

When you return true from `getThreadSafe`, you are asserting to Conclave that you've taken the appropriate steps to ensure that your implementations of `receiveFromUntrustedHost` and `receiveMail` are thread-safe and able to be entered concurrently. When dealing with threaded enclaves, avoid race conditions, deadlocks, or other synchronization-related bugs.

This opt-in requirement is a safety mechanism intended to guard against the possibility of a malicious host attempting
to exploit user enclave code by unexpectedly entering it with multiple threads when it has not been designed for it.
This opt-in has the additional benefit of making threading a more visible concern to other developers and code
reviewers.

## The enclave current context

When your code runs inside an enclave, the CPU maintains a lot of state about your code and potentially
your private data. This information is all securely contained within the boundary of the SGX enclave: Code
outside the enclave cannot peek into the enclave CPU state to try to see these secrets.

This state information along with other private information such as the current stack contents is called
the _current context_. 

Now, when a host application calls into an enclave, the host itself has a current context. We could feasibly 
use the host's current context within the enclave as the host isn't hiding secrets from the enclave. However, 
when we are inside the enclave, we may potentially put some secret information into the context structures
which we don't want the host to know. When the enclave returns to the host, how do we make sure that
the current context does not contain any enclave secrets?

Intel SGX solves this by maintaining a different version of the current context inside the enclave to the
context outside the enclave. Whenever you make a call from the host to the enclave, the host context is
saved, and the context switches to an in-enclave current context that only the enclave can see. When the
enclave exits back to the host, the enclave's current context is saved in encrypted memory that only the
enclave can see, and the host context is restored. Thus the secrets inside the enclave remain safe.

## Thread Control Structure and threads

SGX stores the in-enclave current context in a Thread Control Structure (TCS) and related information in
a Save State Area (SSA). These live in a portion of EPC memory which is the
encrypted memory that only that exact instance of the enclave can access. When an enclave is first loaded,
the SGX platform reserves encrypted memory for the enclave, including any space required for TCSs that
the enclave will use. This forms part of the memory layout of the enclave that is fixed during
the build of the enclave and signed so it cannot be modified once deployed.

So, what if you want to execute multiple threads simultaneously inside the enclave? Each time the host
calls into the enclave the CPU needs to switch the current context from the host to the enclave context.
Therefore there must be enough TCS slots available in EPC memory to store the number of threads that
will simultaneously be running inside the enclave. If the enclave runs out of slots, it will not
allow the thread to enter the enclave.

As mentioned above, the TCS slots form part of the signed memory layout and cannot be dynamically changed,
therefore the number of TCS slots available to an enclave needs to be selected carefully by the developer
using [Conclave configuration](https://github.com/R3Conclave/conclave-core-sdk/wiki/Enclave-Configuration#maxthreads). The setting is dependent on the 
requirements of the host/enclave with regards to threading.

Why not just set an arbitrarily large value for the number of TCS slots? This is possible, but each TCS, along with the related SSA and stack space takes an amount of EPC. In current generations of SGX hardware, EPC can be very limited. You don't want to use it all up on slots that may not be required.

## How Conclave manages threads

Conclave attempts to hide many of the complexities that arise due to the fixed number of TCS slots
available at enclave runtime. It does this by arbitrating between threads that are contending for the
limited TCS slots.

Whenever the host calls into the enclave, a TCS slot is consumed. When the thread exits the enclave,
Conclave releases that TCS back to the pool allowing another thread to consume it. Conclave does not
require the context to be maintained between external calls to the enclave.

If the host attempts to call into the enclave when no TCS slots are available, the host thread is
blocked until another thread exits the enclave and a TCS slot is freed.

So, for example, this host code is perfectly acceptable to run on an enclave with ten TCS slots:

```java
    int numThreads = 100;
    ExecutorService executor = Executors.newFixedThreadPool(numThreads);
    List<Callable<Object>> todo = new ArrayList<Callable<Object>>(numThreads);
    for (int i = 0; i < numThreads; ++i) {
        todo.add(Executors.callable(new EnclaveRunnable()));
    }
    executor.invokeAll(todo);
```

The code above will create 100 threads all trying to call into the enclave simultaneously. When the TCS
slots are used up Conclave will block each host thread until a slot becomes available.

## Threads created inside the enclave

Enclaves themselves cannot create threads: SGX does not support creating threads inside enclaves.
When your code inside the enclave wants to create a thread, we need to enlist the help of the host
to create the thread for us. When a thread is created, the enclave calls out to the host and asks
it to create a thread on the enclave's behalf. The host creates a new thread and tells it to call
into the enclave. At the same time, the original thread returns to the enclave.

This diagram illustrates this. The host consumes the first TCS slot (TCS1) and calls into the enclave.
The enclave calls back out to the host on the same thread, still keeping TCS1 as the thread is
still valid inside the enclave although the thread is currently executing on the host. The host
creates a new thread and returns to the enclave using TCS1. The new thread calls into the enclave
using a new slot, TCS2.

![enclave-thread-tcs](https://user-images.githubusercontent.com/108324937/213375777-362a1213-067f-4207-81c8-2a33cba59e50.png)

What happens if the new thread cannot start due to no TCS slots being available? In this case, 
in exactly the same way as for threads created outside the enclave, the new thread is blocked 
from calling into the enclave until a TCS slot becomes available.

## Handling deadlocks

Arbitration between threads where the total thread number exceeds the number of TCS
slots available introduces the possibility of deadlock, where a thread is blocked from being 
created because there are no slots available, but no slots will be available because
they are all waiting for the new thread to do some work.

Expanding on the example in the previous section, the diagram below shows an extreme situation
where the enclave has been built to only support a single TCS slot. The host successfully
grabs TCS1 and calls into the enclave. The enclave calls the host to create a new thread.
This new thread then attempts to get allocate a new TCS slot to call back into the 
enclave, but it is blocked until one is available. However, at the same time, the original
host thread returns to the enclave which then waits for the (blocked) worker thread to
complete. In this situation, the enclave is deadlocked.

![enclave-thread-deadlock](https://user-images.githubusercontent.com/108324937/213375986-7df372cb-62ab-4da2-8366-cbbb33a1b25b.png)

Conclave detects this deadlock situation and aborts the enclave to alert the developer that the TCS slot count needs to be increased, or that the design of the enclave should be modified to prevent the deadlock.

The deadlock detection is achieved by seeing that all threads are waiting for a fixed amount
of time. This time defaults to 10 seconds but can be [configured when the enclave is built](https://github.com/R3Conclave/conclave-core-sdk/wiki/Enclave-Configuration#deadlocktimeout).
