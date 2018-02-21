# top-threads

Show top CPU consuming threads.

## Usage

```
./top-threads -h

Usage: 
top-threads -p <pid> [-n <number_of_threads>] [-x] [-o <output_directory>] [-t] [-l <number_of_lines>] [-h]

-p: The Java Process ID
-n: Number of top threads to display. Default: 10.
-x: Do not save thread dump and PS output
-o: Output directory to save results. Works with -s option. A temp directory is used by default.
-t: Print stack traces.
-l: Number of lines to print in stack traces. Works with -t option. Default: 3.
-h: Display this help.
```

## Example: Monitoring [highcpu sample program](https://github.com/chrishantha/sample-java-programs/tree/master/highcpu)

```
./top-threads -p `pgrep -f highcpu`
Name                                %CPU  %MEM  Thread Status   State Nice  CPU Time        LWP    NID   
"Thread 1: Math"                    63.2  9.0   RUNNABLE        R     0     00:00:12        28540  0x6f7c
"Thread 0: Math"                    61.9  9.0   RUNNABLE        R     0     00:00:11        28539  0x6f7b
"Thread 3: Hashing"                 36.6  9.0   RUNNABLE        R     0     00:00:06        28532  0x6f74
"Thread 1: Hashing"                 36.0  9.0   RUNNABLE        R     0     00:00:06        28530  0x6f72
"Thread 0: Hashing"                 35.5  9.0   BLOCKED         R     0     00:00:06        28529  0x6f71
"Thread 4: Hashing"                 35.2  9.0   RUNNABLE        R     0     00:00:06        28533  0x6f75
"Thread 5: Hashing"                 35.1  9.0   RUNNABLE        R     0     00:00:06        28534  0x6f76
"Thread 2: Hashing"                 34.7  9.0   RUNNABLE        R     0     00:00:06        28531  0x6f73
"C2 CompilerThread0"                4.1   9.0   RUNNABLE        S     0     00:00:00        28523  0x6f6b
"C2 CompilerThread1"                3.4   9.0   RUNNABLE        S     0     00:00:00        28524  0x6f6c
PS output saved:   /tmp/top-threads.aKNeIx/1519209481871-ps.txt      
Thread dump saved: /tmp/top-threads.aKNeIx/1519209481871-thread-dump.txt
Top threads saved: /tmp/top-threads.aKNeIx/1519209481871-top-threads.txt
```

## Example: Show thread stack trace

```
./top-threads -p `pgrep -f highcpu` -t
Name                                %CPU  %MEM  Thread Status   State Nice  CPU Time        LWP    NID   
"Thread 1: Math"                    67.8  8.9   RUNNABLE        R     0     00:00:04        28928  0x7100
"Thread 1: Math" #21 prio=5 os_prio=0 tid=0x00007fcf34261000 nid=0x7100 runnable [0x00007fcf135f4000]
   java.lang.Thread.State: RUNNABLE
	at java.lang.StrictMath.atan(Native Method)
	at java.lang.Math.atan(Math.java:222)
	at com.github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:32)

"Thread 0: Math"                    67.1  8.9   RUNNABLE        R     0     00:00:04        28927  0x70ff
"Thread 0: Math" #20 prio=5 os_prio=0 tid=0x00007fcf3425f000 nid=0x70ff runnable [0x00007fcf136f5000]
   java.lang.Thread.State: RUNNABLE
	at sun.misc.FloatingDecimal$BinaryToASCIIBuffer.access$100(FloatingDecimal.java:259)
	at sun.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1785)
	at sun.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1738)

"Thread 3: Hashing"                 32.1  8.9   BLOCKED         R     0     00:00:01        28920  0x70f8
"Thread 3: Hashing" #13 prio=5 os_prio=0 tid=0x00007fcf34252000 nid=0x70f8 waiting for monitor entry [0x00007fcf13dfc000]
   java.lang.Thread.State: BLOCKED (on object monitor)
	at sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:543)
	- locked <0x0000000087408a78> (a java.lang.Object)
	at sun.security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331)

"Thread 4: Hashing"                 31.0  8.9   BLOCKED         R     0     00:00:01        28921  0x70f9
"Thread 4: Hashing" #14 prio=5 os_prio=0 tid=0x00007fcf34254000 nid=0x70f9 waiting for monitor entry [0x00007fcf13cfb000]
   java.lang.Thread.State: BLOCKED (on object monitor)
	at sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:543)
	- waiting to lock <0x0000000087408a78> (a java.lang.Object)
	at sun.security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331)

"Thread 1: Hashing"                 30.8  8.9   RUNNABLE        R     0     00:00:01        28918  0x70f6
"Thread 1: Hashing" #11 prio=5 os_prio=0 tid=0x00007fcf3424e800 nid=0x70f6 runnable [0x00007fcf13ffe000]
   java.lang.Thread.State: RUNNABLE
	at sun.security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331)
	at sun.security.provider.NativePRNG.engineNextBytes(NativePRNG.java:220)
	at java.security.SecureRandom.nextBytes(SecureRandom.java:468)

"Thread 2: Hashing"                 30.5  8.9   RUNNABLE        R     0     00:00:01        28919  0x70f7
"Thread 2: Hashing" #12 prio=5 os_prio=0 tid=0x00007fcf34250800 nid=0x70f7 runnable [0x00007fcf13efd000]
   java.lang.Thread.State: RUNNABLE
	at java.util.Arrays.copyOf(Arrays.java:3332)
	at java.lang.AbstractStringBuilder.ensureCapacityInternal(AbstractStringBuilder.java:124)
	at java.lang.AbstractStringBuilder.append(AbstractStringBuilder.java:448)

"Thread 0: Hashing"                 30.1  8.9   RUNNABLE        S     0     00:00:01        28917  0x70f5
"Thread 0: Hashing" #10 prio=5 os_prio=0 tid=0x00007fcf3424b000 nid=0x70f5 runnable [0x00007fcf2011c000]
   java.lang.Thread.State: RUNNABLE
	at java.util.Arrays.copyOfRange(Arrays.java:3664)
	at java.lang.String.<init>(String.java:207)
	at java.lang.StringBuilder.toString(StringBuilder.java:407)

"Thread 5: Hashing"                 29.6  8.9   RUNNABLE        R     0     00:00:01        28922  0x70fa
"Thread 5: Hashing" #15 prio=5 os_prio=0 tid=0x00007fcf34255800 nid=0x70fa runnable [0x00007fcf13bfa000]
   java.lang.Thread.State: RUNNABLE
	at java.security.MessageDigest$Delegate.engineUpdate(MessageDigest.java:584)
	at java.security.MessageDigest.update(MessageDigest.java:335)
	at sun.security.provider.SecureRandom.engineNextBytes(SecureRandom.java:243)

"C2 CompilerThread1"                10.1  8.9   RUNNABLE        S     0     00:00:00        28912  0x70f0
"C2 CompilerThread1" #6 daemon prio=9 os_prio=0 tid=0x00007fcf34183800 nid=0x70f0 waiting on condition [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE

"C2 CompilerThread0"                6.3   8.9   RUNNABLE        S     0     00:00:00        28911  0x70ef
"C2 CompilerThread0" #5 daemon prio=9 os_prio=0 tid=0x00007fcf34180800 nid=0x70ef waiting on condition [0x0000000000000000]
   java.lang.Thread.State: RUNNABLE
PS output saved:   /tmp/top-threads.i1MYzA/1519209656311-ps.txt      
Thread dump saved: /tmp/top-threads.i1MYzA/1519209656311-thread-dump.txt
Top threads saved: /tmp/top-threads.i1MYzA/1519209656311-top-threads.txt
```

## Example: Continuous monitoring using `watch` command

```
watch -n 1 ./top-threads -p `pgrep -f highcpu` -o /tmp/highcpu-threads
```

It's highly recommended to use `-o` option with a directory when using `watch` command.

The output directory can be later used with [`analyze-jstack-samples`](analyze-jstack-samples) command.

