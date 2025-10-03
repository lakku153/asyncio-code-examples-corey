## scalene command to generate profile for code in uv environment

`uv run -m scalene --html --outfile profiler.html real_world_example_sync_v1.py`

sync download 19.32 secs processing took 17.26 secs (Complete synchronous code)
async v1 download 2.15 secs processing took 18.90 secs (multithreading on both download image and process image)
async v2 download 3.42 secs processing took 6.56 secs (multithreading on download image and multiprocessing on process image)

#### light blue color shows the system time, means time taken to wait for the network requests.... (thus this shows that this is a cpubound task).. more % of light blue color in function, means we have to use multithreading or asyncio there

#### dark blue color shows the python time, means this time is taken by cpu to complete the task.. though this shows cpu heavy tasks and its execution time, we can apply multiprocessing there from concurrent futures with processpoolexecutor.

### Threads are not session safe because threads share memory in parallel. A thread is jjust a execuutionable entity into a process. thus multiple threads may run on a single core using the context switching. thus this look concurrent execution (not parallelism) because they are not working simultaneously. but because of high speed of context switching, they appear that they are running code concurrently. And because threads share memory in parallel, sessions also share memory. thus multiple threads have the access to the same data.

### Analogy: suppose two running threads are writing the value of same variable. thus, this may raise conflict and it is called race condition. thus, threads are session safe.

session mmeans by
session=request.session()
session.get(url) #these sessions are not thread safe.

### there is a concept in python which is the GIL(Global interpreter lock) which means in simple words

#### --> multiple python threads can exist but there is only one can run at a time inside a interpreter.

#### so when we use multithreading, threads releases GIL, so one thread is waiting for some request, other thread can execute code concurrently.

### What the GIL means in practice

I/O-bound threads → ✅ Work well.

While one thread waits for network/disk, the GIL is released, another thread can run.

CPU-bound threads → ❌ Perform poorly.

Even if you spawn 10 threads for number crunching, only one will actually run at a time.

You don’t get true parallelism on CPU-bound code

## Multiprocesssing.

#### multiprocessing uses multiple cores to execute code. thus, this code is actual eexecutes in parallel.

## when words like calculate, process, compute appears, task is more likely cpubounnd

## when words like get,fetch, network requests, database queries appears, task is more likely ioobound task

# if possible to use built in libraries like httpx, aiohttp, aiofiles, we should use these rather than traditional asyncio

## coroutine: functions that are defined using the async keywords. theese are awaitables.

## futures: task is completed but result will be available later

## time.sleep() is not awaitable, thus no concurrency will be achived annd it will blcok all the code. rahter use asyncio.sleep()

## task: task schedules the coroutines into the event loop

## event loop execution always happens from top to bottom order without depending on the execution of code corouitne.

## it's necessary to be careful while using threads beacuse if one thread fail, the entire script may terminate and it can interrupt the entire execution of program.

## we can limit the tasks executing in multithreading simultaneously using semaphore. and in the multiprocessing we can define the max_workers

asynchronous sources:

for databases: asynchronous drivers are in market
for files: aiofiles
for web requests: httpx
for other: traditional method

### if sometimes, script is ran into 0 sec or 0.1sec that likely caused because of the tasks never executed or they ran very partially.
