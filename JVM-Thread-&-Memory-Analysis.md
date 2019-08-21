
A java application uses tens to hundreds of threads to process a large number of concurrent users. If two or more threads utilize the same resources, a contention between the threads is inevitable, and sometimes deadlock occurs.

**Thread contention** is a status in which one thread is waiting for a lock, held by another thread, to be lifted.

**Deadlock** is a special type of thread contention, in which two or more threads are waiting for the other threads to complete their tasks in order to complete their own tasks. 

_**Thread Status**_

* **NEW**: The thread is created but has not been processed yet.

* **RUNNABLE**: The thread is occupying the CPU and processing a task. (It may be in WAITING status due to the OS's resource distribution.)

* **BLOCKED**: The thread is waiting for a different thread to release its lock in order to get the monitor lock.

* **WAITING**: The thread is waiting by using a wait, join or park method.

* **TIMED_WAITING**: The thread is waiting by using a sleep, wait, join or park method. (The difference from WAITING is that the maximum waiting time is specified by the method parameter, and WAITING can be relieved by time as well as external changes.) 

Threads are classified in to two categories like _**Daemon**_ & _**Non-Daemon**_ Thread. 

Daemon threads existence is around Non-Daemon Threads, When all Non-Daemon threads dies then Daemon threads also automatically closes. Daemon threads is used by JVM to do some back ground processing tasks such as garbage collection.

## Thread Dump Analysis

Thread dump @ a given time shows state of all the Threads at that time , so it is advisable to take 5 to 10 times thread dumps in a interval of 5 seconds interval.

 **_Taking Thread Dump_**

Below are few ways to take Thread Dump

INML71KLJG5J:~ gopal$ jps -v

![jps-v](https://github.com/gopalkrushnapattanaik/Coding/blob/master/Thread-Dump/JPS%20-V.png)

Use the extracted PID as the parameter of jstack to obtain a thread dump.

NML71KLJG5J:~ gopal$ jstack -l 62075

![jstack](https://github.com/gopalkrushnapattanaik/Coding/blob/master/Thread-Dump/jstack.png)

Thread dump given below

![](https://github.com/gopalkrushnapattanaik/Coding/blob/master/Thread-Dump/ThreadDump-jstack.png)



JConsole & JVisualVM are very good tools to analyse heapdump and Thereaddump

https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jvisualvm.html
***

Here is sample Code that creates a Dead Lock , accessing locks on same set of objects in different order from two separate threads will create Dead Lock.

[https://github.com/gopalkrushnapattanaik/Coding/blob/master/Thread-Dump/deadlock/DeadLockTest.java](Dead Lock Code)

After running the above code lets get the thread dump by executing the below two commands

* jps -v
* jstack  -l  PID

![](https://github.com/gopalkrushnapattanaik/Coding/blob/master/Thread-Dump/ThreadDump-DeadLock)






