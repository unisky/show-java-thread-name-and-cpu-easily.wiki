

### usage
```
python cpu.py pid interval



```


### example
```
python cpu.py 22286 1.5

show cpu info each 1.5 seconds
```

```
pid   cpu   threadName
22286 99.9   VM Thread
22274 0.0   main
22275 0.0   Gang worker#0 (Parallel GC Threads)
22276 0.0   Gang worker#1 (Parallel GC Threads)
22277 0.0   Gang worker#2 (Parallel GC Threads)
22278 0.0   Gang worker#3 (Parallel GC Threads)
22279 0.0   G1 Concurrent Refinement Thread#4
22280 0.0   G1 Concurrent Refinement Thread#3
22281 0.0   G1 Concurrent Refinement Thread#2
22282 0.0   G1 Concurrent Refinement Thread#1
22283 0.0   G1 Concurrent Refinement Thread#0
22284 0.0   G1 Main Concurrent Mark GC Thread
22285 0.0   Gang worker#0 (G1 Parallel Marking Threads)
22287 0.0   Reference Handler
22288 0.0   Finalizer
22289 0.0   Surrogate Locker Thread (Concurrent GC)
22290 0.0   Signal Dispatcher
22291 0.0   JDWP Transport Listener: dt_socket
22292 0.0   JDWP Event Helper Thread
22293 0.0   C2 CompilerThread0
22294 0.0   C2 CompilerThread1
22295 0.0   C2 CompilerThread2
22296 0.0   C1 CompilerThread3
22297 0.0   Service Thread
22298 0.0   RMI TCP Accept-0
22299 0.0   RMI TCP Accept-20003
22300 0.0   RMI TCP Accept-0
22301 0.0   VM Periodic Task Thread
22303 0.0   Log4j2-TF-1-AsyncLogger[AsyncContext@43d7741f]-1
```