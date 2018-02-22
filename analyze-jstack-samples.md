# analyze-jstack-samples

Analyze output of `jstack-profiler` tool.

You can also analyze the output of continuous [top-threads](top-threads) monitoring.
See [Example: Continuous monitoring using `watch` command](top-threads#example-continuous-monitoring-using-watch-command)

There are two reports.

1. Stack Samples Count by Thread State (Default report)
2. Average CPU Usage of Threads (using both thread dump and `ps` output)

The first report also supports detecting Java level deadlocks.

## Usage

```
./analyze-jstack-samples -h

Usage: 
analyze-jstack-samples -d <samples_directory> [-s <number_of_stack_trace_samples>] [-l <number_of_stack_trace_lines>] [-t] [-w <stack_trace_column_width>] [[-u] [-n <number_of_threads>]] [-h]

-d: The directory containing jstack samples
-s: Number of stack trace samples to show. Default: 5
-l: Number of stack trace lines to show. Default: 20
-t: Show stack trace samples.
-w: Width of stack trace column. Default 80
-u: Show CPU usage report instead of stack sample count
-n: Number of top threads to display. Default: 10. Works with -u option
-h: Display this help
```

**Note:** This tool collapses the stack traces into a single line.

For example, consider following stack trace.

```
        at java.lang.StrictMath.atan(Native Method)
        at java.lang.Math.atan(Math.java:222)
        at com.github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:32)
        at java.lang.Thread.run(Thread.java:748)
```

Above stack trace is collapsed into one line as follows:

```
java.lang.StrictMath.atan(Native Method);java.lang.Math.atan(Math.java:222);com.github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:32);java.lang.Thread.run(Thread.java:748)
```

The '`;`' character is used to separate each method.

## Example: Analyzing the `jstack-profiler` output from [highcpu sample program](https://github.com/chrishantha/sample-java-programs/tree/master/highcpu)

By default, this shows the stack sample count by thread state.

```
./analyze-jstack-samples -d /tmp/jstack-profiler.TbxkWJ 
Analysis completed.
Thread State     Samples  Percentage
RUNNABLE             193      42.00%
Thread State     Samples  Percentage
BLOCKED               50      11.00%
Thread State     Samples  Percentage
WAITING               60      13.00%
Thread State     Samples  Percentage
TIMED_WAITING        147      32.00%
```

## Example: Show sample count with stack traces

```
./analyze-jstack-samples -d /tmp/jstack-profiler.TbxkWJ -t
Analysis completed.
Thread State     Samples  Percentage
RUNNABLE             193      42.00%

 Samples  Percentage  Stack Trace
      54  27.00%      java.util.Arrays.copyOf(Arrays.java:3332);java.lang.AbstractStringBuilder.ensure
                      CapacityInternal(AbstractStringBuilder.java:124);java.lang.AbstractStringBuilder
                      .append(AbstractStringBuilder.java:448);java.lang.StringBuilder.append(StringBui
                      lder.java:136);com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWo
                      rker.java:39);java.lang.Thread.run(Thread.java:748)
      44  22.00%      java.util.Arrays.copyOfRange(Arrays.java:3664);java.lang.String.<init>(String.ja
                      va:207);java.lang.StringBuilder.toString(StringBuilder.java:407);com.github.chri
                      shantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread
                      .run(Thread.java:748)
      36  18.00%      java.lang.StrictMath.atan(Native Method);java.lang.Math.atan(Math.java:222);com.
                      github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:32);java.lang.T
                      hread.run(Thread.java:748)
      22  11.00%      sun.security.provider.SHA.implCompress(SHA.java:117);sun.security.provider.SHA.i
                      mplDigest(SHA.java:98);sun.security.provider.DigestBase.engineDigest(DigestBase.
                      java:181);sun.security.provider.DigestBase.engineDigest(DigestBase.java:160);jav
                      a.security.MessageDigest$Delegate.engineDigest(MessageDigest.java:592);java.secu
                      rity.MessageDigest.digest(MessageDigest.java:365);sun.security.provider.SecureRa
                      ndom.engineNextBytes(SecureRandom.java:244);sun.security.provider.NativePRNG$Ran
                      domIO.implNextBytes(NativePRNG.java:534);sun.security.provider.NativePRNG$Random
                      IO.access$400(NativePRNG.java:331);sun.security.provider.NativePRNG.engineNextBy
                      tes(NativePRNG.java:220);java.security.SecureRandom.nextBytes(SecureRandom.java:
                      468);java.util.UUID.randomUUID(UUID.java:145);com.github.chrishantha.sample.high
                      cpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread.run(Thread.java:74
                      8)
       5  2.00%       sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun
                      .security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.secur
                      ity.provider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.Secur
                      eRandom.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145
                      );com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39)
                      ;java.lang.Thread.run(Thread.java:748)


Thread State     Samples  Percentage
BLOCKED               50      11.00%

 Samples  Percentage  Stack Trace
      41  82.00%      sun.security.provider.SecureRandom.engineNextBytes(SecureRandom.java:215);sun.se
                      curity.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun.secur
                      ity.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.security.pr
                      ovider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.SecureRando
                      m.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145);com.
                      github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.
                      lang.Thread.run(Thread.java:748)
       8  16.00%      sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:543);sun
                      .security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.secur
                      ity.provider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.Secur
                      eRandom.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145
                      );com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39)
                      ;java.lang.Thread.run(Thread.java:748)
       1  2.00%       java.util.Arrays.copyOfRange(Arrays.java:3664);java.lang.String.<init>(String.ja
                      va:207);java.lang.StringBuilder.toString(StringBuilder.java:407);com.github.chri
                      shantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread
                      .run(Thread.java:748)


Thread State     Samples  Percentage
WAITING               60      13.00%

 Samples  Percentage  Stack Trace
      30  50.00%      java.lang.Object.wait(Native Method);java.lang.ref.ReferenceQueue.remove(Referen
                      ceQueue.java:143);java.lang.ref.ReferenceQueue.remove(ReferenceQueue.java:164);j
                      ava.lang.ref.Finalizer$FinalizerThread.run(Finalizer.java:212)
      30  50.00%      java.lang.Object.wait(Native Method);java.lang.Object.wait(Object.java:502);java
                      .lang.ref.Reference.tryHandlePending(Reference.java:191);java.lang.ref.Reference
                      $ReferenceHandler.run(Reference.java:153)


Thread State     Samples  Percentage
TIMED_WAITING        147      32.00%

 Samples  Percentage  Stack Trace
     117  79.00%      java.lang.Thread.sleep(Native Method);com.github.chrishantha.sample.highcpu.Slee
                      pingWorker.run(SleepingWorker.java:33);java.lang.Thread.run(Thread.java:748)
      30  20.00%      java.lang.Object.wait(Native Method);java.util.TimerThread.mainLoop(Timer.java:5
                      52);java.util.TimerThread.run(Timer.java:505)



```

## Example: Average CPU Usage of Threads

This report uses the CPU usage from individual `ps` command outputs to calculate the Average CPU usage of a particular
thread.

```
./analyze-jstack-samples -d /tmp/jstack-profiler.TbxkWJ -u
Analysis completed.
Avg %CPU  Thread Name
   54.12  "Thread 0: Math"
   52.33  "Thread 1: Math"
   36.67  "Thread 5: Hashing"
   36.29  "Thread 0: Hashing"
   36.23  "Thread 3: Hashing"
   36.09  "Thread 1: Hashing"
   35.74  "Thread 4: Hashing"
   35.30  "Thread 2: Hashing"
    2.59  "VM Thread"
    1.75  "C2 CompilerThread1"
```

## Example: Average CPU Usage of Threads with stack traces

```
./analyze-jstack-samples -d /tmp/jstack-profiler.TbxkWJ -u -t
Analysis completed.
Avg %CPU  Thread Name
   54.12  "Thread 0: Math"

 Samples  Percentage  State       Stack Trace
      19      65.00%  RUNNABLE    java.lang.StrictMath.atan(Native Method);java.lang.Math.atan(Math.java:222);com.
                                  github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:32);java.lang.T
                                  hread.run(Thread.java:748)
       2       6.00%  RUNNABLE    sun.misc.FloatingDecimal$BinaryToASCIIBuffer.access$100(FloatingDecimal.java:259
                                  );sun.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1785);
                                  sun.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1738);su
                                  n.misc.FloatingDecimal.toJavaFormatString(FloatingDecimal.java:70);java.lang.Dou
                                  ble.toString(Double.java:204);java.math.BigDecimal.valueOf(BigDecimal.java:1274)
                                  ;com.github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:36);java.l
                                  ang.Thread.run(Thread.java:748)
       1       3.00%  RUNNABLE    sun.misc.FloatingDecimal$BinaryToASCIIBuffer.dtoa(FloatingDecimal.java:760);sun.
                                  misc.FloatingDecimal$BinaryToASCIIBuffer.access$100(FloatingDecimal.java:259);su
                                  n.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1785);sun.
                                  misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1738);sun.mi
                                  sc.FloatingDecimal.toJavaFormatString(FloatingDecimal.java:70);java.lang.Double.
                                  toString(Double.java:204);java.math.BigDecimal.valueOf(BigDecimal.java:1274);com
                                  .github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:36);java.lang.
                                  Thread.run(Thread.java:748)
       1       3.00%  RUNNABLE    sun.misc.FloatingDecimal$BinaryToASCIIBuffer.dtoa(FloatingDecimal.java:702);sun.
                                  misc.FloatingDecimal$BinaryToASCIIBuffer.access$100(FloatingDecimal.java:259);su
                                  n.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1785);sun.
                                  misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1738);sun.mi
                                  sc.FloatingDecimal.toJavaFormatString(FloatingDecimal.java:70);java.lang.Double.
                                  toString(Double.java:204);java.math.BigDecimal.valueOf(BigDecimal.java:1274);com
                                  .github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:36);java.lang.
                                  Thread.run(Thread.java:748)
       1       3.00%  RUNNABLE    sun.misc.FloatingDecimal$BinaryToASCIIBuffer.dtoa(FloatingDecimal.java:700);sun.
                                  misc.FloatingDecimal$BinaryToASCIIBuffer.access$100(FloatingDecimal.java:259);su
                                  n.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1785);sun.
                                  misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1738);sun.mi
                                  sc.FloatingDecimal.toJavaFormatString(FloatingDecimal.java:70);java.lang.Double.
                                  toString(Double.java:204);java.math.BigDecimal.valueOf(BigDecimal.java:1274);com
                                  .github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:34);java.lang.
                                  Thread.run(Thread.java:748)


Avg %CPU  Thread Name
   52.33  "Thread 1: Math"

 Samples  Percentage  State       Stack Trace
      17      58.00%  RUNNABLE    java.lang.StrictMath.atan(Native Method);java.lang.Math.atan(Math.java:222);com.
                                  github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:32);java.lang.T
                                  hread.run(Thread.java:748)
       3      10.00%  RUNNABLE    sun.misc.FloatingDecimal$BinaryToASCIIBuffer.access$100(FloatingDecimal.java:259
                                  );sun.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1785);
                                  sun.misc.FloatingDecimal.getBinaryToASCIIConverter(FloatingDecimal.java:1738);su
                                  n.misc.FloatingDecimal.toJavaFormatString(FloatingDecimal.java:70);java.lang.Dou
                                  ble.toString(Double.java:204);java.math.BigDecimal.valueOf(BigDecimal.java:1274)
                                  ;com.github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:36);java.l
                                  ang.Thread.run(Thread.java:748)
       2       6.00%  RUNNABLE    java.math.BigDecimal.valueOf(BigDecimal.java:1242);java.math.BigDecimal.add(BigD
                                  ecimal.java:4483);java.math.BigDecimal.add(BigDecimal.java:1295);com.github.chri
                                  shantha.sample.highcpu.MathWorker.run(MathWorker.java:34);java.lang.Thread.run(T
                                  hread.java:748)
       2       6.00%  RUNNABLE    java.math.BigDecimal.<init>(BigDecimal.java:383);java.math.BigDecimal.<init>(Big
                                  Decimal.java:806);java.math.BigDecimal.valueOf(BigDecimal.java:1274);com.github.
                                  chrishantha.sample.highcpu.MathWorker.run(MathWorker.java:36);java.lang.Thread.r
                                  un(Thread.java:748)
       1       3.00%  RUNNABLE    sun.misc.FloatingDecimal$BinaryToASCIIBuffer.toJavaFormatString(FloatingDecimal.
                                  java:301);sun.misc.FloatingDecimal.toJavaFormatString(FloatingDecimal.java:70);j
                                  ava.lang.Double.toString(Double.java:204);java.math.BigDecimal.valueOf(BigDecima
                                  l.java:1274);com.github.chrishantha.sample.highcpu.MathWorker.run(MathWorker.jav
                                  a:34);java.lang.Thread.run(Thread.java:748)


Avg %CPU  Thread Name
   36.67  "Thread 5: Hashing"

 Samples  Percentage  State       Stack Trace
      11      37.00%  RUNNABLE    java.util.Arrays.copyOf(Arrays.java:3332);java.lang.AbstractStringBuilder.ensure
                                  CapacityInternal(AbstractStringBuilder.java:124);java.lang.AbstractStringBuilder
                                  .append(AbstractStringBuilder.java:448);java.lang.StringBuilder.append(StringBui
                                  lder.java:136);com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWo
                                  rker.java:39);java.lang.Thread.run(Thread.java:748)
      10      34.00%  BLOCKED     sun.security.provider.SecureRandom.engineNextBytes(SecureRandom.java:215);sun.se
                                  curity.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun.secur
                                  ity.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.security.pr
                                  ovider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.SecureRando
                                  m.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145);com.
                                  github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.
                                  lang.Thread.run(Thread.java:748)
       5      17.00%  RUNNABLE    java.util.Arrays.copyOfRange(Arrays.java:3664);java.lang.String.<init>(String.ja
                                  va:207);java.lang.StringBuilder.toString(StringBuilder.java:407);com.github.chri
                                  shantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread
                                  .run(Thread.java:748)
       3      10.00%  RUNNABLE    sun.security.provider.SHA.implCompress(SHA.java:117);sun.security.provider.SHA.i
                                  mplDigest(SHA.java:98);sun.security.provider.DigestBase.engineDigest(DigestBase.
                                  java:181);sun.security.provider.DigestBase.engineDigest(DigestBase.java:160);jav
                                  a.security.MessageDigest$Delegate.engineDigest(MessageDigest.java:592);java.secu
                                  rity.MessageDigest.digest(MessageDigest.java:365);sun.security.provider.SecureRa
                                  ndom.engineNextBytes(SecureRandom.java:244);sun.security.provider.NativePRNG$Ran
                                  domIO.implNextBytes(NativePRNG.java:534);sun.security.provider.NativePRNG$Random
                                  IO.access$400(NativePRNG.java:331);sun.security.provider.NativePRNG.engineNextBy
                                  tes(NativePRNG.java:220);java.security.SecureRandom.nextBytes(SecureRandom.java:
                                  468);java.util.UUID.randomUUID(UUID.java:145);com.github.chrishantha.sample.high
                                  cpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread.run(Thread.java:74
                                  8)
       1       3.00%  RUNNABLE    sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun
                                  .security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.secur
                                  ity.provider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.Secur
                                  eRandom.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145
                                  );com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39)
                                  ;java.lang.Thread.run(Thread.java:748)


Avg %CPU  Thread Name
   36.29  "Thread 0: Hashing"

 Samples  Percentage  State       Stack Trace
       9      31.00%  RUNNABLE    java.util.Arrays.copyOfRange(Arrays.java:3664);java.lang.String.<init>(String.ja
                                  va:207);java.lang.StringBuilder.toString(StringBuilder.java:407);com.github.chri
                                  shantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread
                                  .run(Thread.java:748)
       8      27.00%  RUNNABLE    java.util.Arrays.copyOf(Arrays.java:3332);java.lang.AbstractStringBuilder.ensure
                                  CapacityInternal(AbstractStringBuilder.java:124);java.lang.AbstractStringBuilder
                                  .append(AbstractStringBuilder.java:448);java.lang.StringBuilder.append(StringBui
                                  lder.java:136);com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWo
                                  rker.java:39);java.lang.Thread.run(Thread.java:748)
       7      24.00%  BLOCKED     sun.security.provider.SecureRandom.engineNextBytes(SecureRandom.java:215);sun.se
                                  curity.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun.secur
                                  ity.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.security.pr
                                  ovider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.SecureRando
                                  m.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145);com.
                                  github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.
                                  lang.Thread.run(Thread.java:748)
       3      10.00%  RUNNABLE    sun.security.provider.SHA.implCompress(SHA.java:117);sun.security.provider.SHA.i
                                  mplDigest(SHA.java:98);sun.security.provider.DigestBase.engineDigest(DigestBase.
                                  java:181);sun.security.provider.DigestBase.engineDigest(DigestBase.java:160);jav
                                  a.security.MessageDigest$Delegate.engineDigest(MessageDigest.java:592);java.secu
                                  rity.MessageDigest.digest(MessageDigest.java:365);sun.security.provider.SecureRa
                                  ndom.engineNextBytes(SecureRandom.java:244);sun.security.provider.NativePRNG$Ran
                                  domIO.implNextBytes(NativePRNG.java:534);sun.security.provider.NativePRNG$Random
                                  IO.access$400(NativePRNG.java:331);sun.security.provider.NativePRNG.engineNextBy
                                  tes(NativePRNG.java:220);java.security.SecureRandom.nextBytes(SecureRandom.java:
                                  468);java.util.UUID.randomUUID(UUID.java:145);com.github.chrishantha.sample.high
                                  cpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread.run(Thread.java:74
                                  8)
       1       3.00%  RUNNABLE    sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun
                                  .security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.secur
                                  ity.provider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.Secur
                                  eRandom.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145
                                  );com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39)
                                  ;java.lang.Thread.run(Thread.java:748)


Avg %CPU  Thread Name
   36.23  "Thread 3: Hashing"

 Samples  Percentage  State       Stack Trace
      12      41.00%  RUNNABLE    java.util.Arrays.copyOf(Arrays.java:3332);java.lang.AbstractStringBuilder.ensure
                                  CapacityInternal(AbstractStringBuilder.java:124);java.lang.AbstractStringBuilder
                                  .append(AbstractStringBuilder.java:448);java.lang.StringBuilder.append(StringBui
                                  lder.java:136);com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWo
                                  rker.java:39);java.lang.Thread.run(Thread.java:748)
       8      27.00%  RUNNABLE    java.util.Arrays.copyOfRange(Arrays.java:3664);java.lang.String.<init>(String.ja
                                  va:207);java.lang.StringBuilder.toString(StringBuilder.java:407);com.github.chri
                                  shantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread
                                  .run(Thread.java:748)
       4      13.00%  RUNNABLE    sun.security.provider.SHA.implCompress(SHA.java:117);sun.security.provider.SHA.i
                                  mplDigest(SHA.java:98);sun.security.provider.DigestBase.engineDigest(DigestBase.
                                  java:181);sun.security.provider.DigestBase.engineDigest(DigestBase.java:160);jav
                                  a.security.MessageDigest$Delegate.engineDigest(MessageDigest.java:592);java.secu
                                  rity.MessageDigest.digest(MessageDigest.java:365);sun.security.provider.SecureRa
                                  ndom.engineNextBytes(SecureRandom.java:244);sun.security.provider.NativePRNG$Ran
                                  domIO.implNextBytes(NativePRNG.java:534);sun.security.provider.NativePRNG$Random
                                  IO.access$400(NativePRNG.java:331);sun.security.provider.NativePRNG.engineNextBy
                                  tes(NativePRNG.java:220);java.security.SecureRandom.nextBytes(SecureRandom.java:
                                  468);java.util.UUID.randomUUID(UUID.java:145);com.github.chrishantha.sample.high
                                  cpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread.run(Thread.java:74
                                  8)
       4      13.00%  BLOCKED     sun.security.provider.SecureRandom.engineNextBytes(SecureRandom.java:215);sun.se
                                  curity.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun.secur
                                  ity.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.security.pr
                                  ovider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.SecureRando
                                  m.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145);com.
                                  github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.
                                  lang.Thread.run(Thread.java:748)
       2       6.00%  BLOCKED     sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:543);sun
                                  .security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.secur
                                  ity.provider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.Secur
                                  eRandom.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145
                                  );com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39)
                                  ;java.lang.Thread.run(Thread.java:748)


Avg %CPU  Thread Name
   36.09  "Thread 1: Hashing"

 Samples  Percentage  State       Stack Trace
      10      34.00%  RUNNABLE    java.util.Arrays.copyOf(Arrays.java:3332);java.lang.AbstractStringBuilder.ensure
                                  CapacityInternal(AbstractStringBuilder.java:124);java.lang.AbstractStringBuilder
                                  .append(AbstractStringBuilder.java:448);java.lang.StringBuilder.append(StringBui
                                  lder.java:136);com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWo
                                  rker.java:39);java.lang.Thread.run(Thread.java:748)
       9      31.00%  RUNNABLE    java.util.Arrays.copyOfRange(Arrays.java:3664);java.lang.String.<init>(String.ja
                                  va:207);java.lang.StringBuilder.toString(StringBuilder.java:407);com.github.chri
                                  shantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread
                                  .run(Thread.java:748)
       7      24.00%  BLOCKED     sun.security.provider.SecureRandom.engineNextBytes(SecureRandom.java:215);sun.se
                                  curity.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun.secur
                                  ity.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.security.pr
                                  ovider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.SecureRando
                                  m.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145);com.
                                  github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.
                                  lang.Thread.run(Thread.java:748)
       2       6.00%  RUNNABLE    sun.security.provider.SHA.implCompress(SHA.java:117);sun.security.provider.SHA.i
                                  mplDigest(SHA.java:98);sun.security.provider.DigestBase.engineDigest(DigestBase.
                                  java:181);sun.security.provider.DigestBase.engineDigest(DigestBase.java:160);jav
                                  a.security.MessageDigest$Delegate.engineDigest(MessageDigest.java:592);java.secu
                                  rity.MessageDigest.digest(MessageDigest.java:365);sun.security.provider.SecureRa
                                  ndom.engineNextBytes(SecureRandom.java:244);sun.security.provider.NativePRNG$Ran
                                  domIO.implNextBytes(NativePRNG.java:534);sun.security.provider.NativePRNG$Random
                                  IO.access$400(NativePRNG.java:331);sun.security.provider.NativePRNG.engineNextBy
                                  tes(NativePRNG.java:220);java.security.SecureRandom.nextBytes(SecureRandom.java:
                                  468);java.util.UUID.randomUUID(UUID.java:145);com.github.chrishantha.sample.high
                                  cpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread.run(Thread.java:74
                                  8)
       2       6.00%  BLOCKED     sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:543);sun
                                  .security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.secur
                                  ity.provider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.Secur
                                  eRandom.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145
                                  );com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39)
                                  ;java.lang.Thread.run(Thread.java:748)


Avg %CPU  Thread Name
   35.74  "Thread 4: Hashing"

 Samples  Percentage  State       Stack Trace
       9      31.00%  BLOCKED     sun.security.provider.SecureRandom.engineNextBytes(SecureRandom.java:215);sun.se
                                  curity.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun.secur
                                  ity.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.security.pr
                                  ovider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.SecureRando
                                  m.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145);com.
                                  github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.
                                  lang.Thread.run(Thread.java:748)
       6      20.00%  RUNNABLE    java.util.Arrays.copyOf(Arrays.java:3332);java.lang.AbstractStringBuilder.ensure
                                  CapacityInternal(AbstractStringBuilder.java:124);java.lang.AbstractStringBuilder
                                  .append(AbstractStringBuilder.java:448);java.lang.StringBuilder.append(StringBui
                                  lder.java:136);com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWo
                                  rker.java:39);java.lang.Thread.run(Thread.java:748)
       5      17.00%  RUNNABLE    java.util.Arrays.copyOfRange(Arrays.java:3664);java.lang.String.<init>(String.ja
                                  va:207);java.lang.StringBuilder.toString(StringBuilder.java:407);com.github.chri
                                  shantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread
                                  .run(Thread.java:748)
       3      10.00%  RUNNABLE    sun.security.provider.SHA.implCompress(SHA.java:117);sun.security.provider.SHA.i
                                  mplDigest(SHA.java:98);sun.security.provider.DigestBase.engineDigest(DigestBase.
                                  java:181);sun.security.provider.DigestBase.engineDigest(DigestBase.java:160);jav
                                  a.security.MessageDigest$Delegate.engineDigest(MessageDigest.java:592);java.secu
                                  rity.MessageDigest.digest(MessageDigest.java:365);sun.security.provider.SecureRa
                                  ndom.engineNextBytes(SecureRandom.java:244);sun.security.provider.NativePRNG$Ran
                                  domIO.implNextBytes(NativePRNG.java:534);sun.security.provider.NativePRNG$Random
                                  IO.access$400(NativePRNG.java:331);sun.security.provider.NativePRNG.engineNextBy
                                  tes(NativePRNG.java:220);java.security.SecureRandom.nextBytes(SecureRandom.java:
                                  468);java.util.UUID.randomUUID(UUID.java:145);com.github.chrishantha.sample.high
                                  cpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread.run(Thread.java:74
                                  8)
       2       6.00%  RUNNABLE    sun.security.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun
                                  .security.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.secur
                                  ity.provider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.Secur
                                  eRandom.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145
                                  );com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39)
                                  ;java.lang.Thread.run(Thread.java:748)


Avg %CPU  Thread Name
   35.30  "Thread 2: Hashing"

 Samples  Percentage  State       Stack Trace
       8      27.00%  RUNNABLE    java.util.Arrays.copyOfRange(Arrays.java:3664);java.lang.String.<init>(String.ja
                                  va:207);java.lang.StringBuilder.toString(StringBuilder.java:407);com.github.chri
                                  shantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread
                                  .run(Thread.java:748)
       7      24.00%  RUNNABLE    sun.security.provider.SHA.implCompress(SHA.java:117);sun.security.provider.SHA.i
                                  mplDigest(SHA.java:98);sun.security.provider.DigestBase.engineDigest(DigestBase.
                                  java:181);sun.security.provider.DigestBase.engineDigest(DigestBase.java:160);jav
                                  a.security.MessageDigest$Delegate.engineDigest(MessageDigest.java:592);java.secu
                                  rity.MessageDigest.digest(MessageDigest.java:365);sun.security.provider.SecureRa
                                  ndom.engineNextBytes(SecureRandom.java:244);sun.security.provider.NativePRNG$Ran
                                  domIO.implNextBytes(NativePRNG.java:534);sun.security.provider.NativePRNG$Random
                                  IO.access$400(NativePRNG.java:331);sun.security.provider.NativePRNG.engineNextBy
                                  tes(NativePRNG.java:220);java.security.SecureRandom.nextBytes(SecureRandom.java:
                                  468);java.util.UUID.randomUUID(UUID.java:145);com.github.chrishantha.sample.high
                                  cpu.HashingWorker.run(HashingWorker.java:39);java.lang.Thread.run(Thread.java:74
                                  8)
       7      24.00%  RUNNABLE    java.util.Arrays.copyOf(Arrays.java:3332);java.lang.AbstractStringBuilder.ensure
                                  CapacityInternal(AbstractStringBuilder.java:124);java.lang.AbstractStringBuilder
                                  .append(AbstractStringBuilder.java:448);java.lang.StringBuilder.append(StringBui
                                  lder.java:136);com.github.chrishantha.sample.highcpu.HashingWorker.run(HashingWo
                                  rker.java:39);java.lang.Thread.run(Thread.java:748)
       4      13.00%  BLOCKED     sun.security.provider.SecureRandom.engineNextBytes(SecureRandom.java:215);sun.se
                                  curity.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun.secur
                                  ity.provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.security.pr
                                  ovider.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.SecureRando
                                  m.nextBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145);com.
                                  github.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.
                                  lang.Thread.run(Thread.java:748)
       1       3.00%  RUNNABLE    sun.security.provider.SHA.implDigest(SHA.java:98);sun.security.provider.DigestBa
                                  se.engineDigest(DigestBase.java:181);sun.security.provider.DigestBase.engineDige
                                  st(DigestBase.java:160);java.security.MessageDigest$Delegate.engineDigest(Messag
                                  eDigest.java:592);java.security.MessageDigest.digest(MessageDigest.java:365);sun
                                  .security.provider.SecureRandom.engineNextBytes(SecureRandom.java:244);sun.secur
                                  ity.provider.NativePRNG$RandomIO.implNextBytes(NativePRNG.java:534);sun.security
                                  .provider.NativePRNG$RandomIO.access$400(NativePRNG.java:331);sun.security.provi
                                  der.NativePRNG.engineNextBytes(NativePRNG.java:220);java.security.SecureRandom.n
                                  extBytes(SecureRandom.java:468);java.util.UUID.randomUUID(UUID.java:145);com.git
                                  hub.chrishantha.sample.highcpu.HashingWorker.run(HashingWorker.java:39);java.lan
                                  g.Thread.run(Thread.java:748)


Avg %CPU  Thread Name
    2.59  "VM Thread"
Avg %CPU  Thread Name
    1.75  "C2 CompilerThread1"
```

## Example: Deadlock detection when analyzing the `jstack-profiler` output from [deadlock sample program](https://github.com/chrishantha/sample-java-programs/tree/master/deadlock)

If there are deadlocks found in the thread dumps, there will be a warning when analyzing the stack sample count.

The path for the last thread dump with deadlock information is shown with the warning.


```
./analyze-jstack-samples -d /tmp/jstack-profiler.uDzOz2 -t
Analysis completed.
Thread State     Samples  Percentage
BLOCKED              530      94.00%

 Samples  Percentage  Stack Trace
     530  100.00%     com.github.chrishantha.sample.deadlock.DeadlockApplication$SampleLockThread.run(
                      DeadlockApplication.java:53)


Thread State     Samples  Percentage
WAITING               20       3.00%

 Samples  Percentage  Stack Trace
      10  50.00%      java.lang.Object.wait(Native Method);java.lang.ref.ReferenceQueue.remove(Referen
                      ceQueue.java:143);java.lang.ref.ReferenceQueue.remove(ReferenceQueue.java:164);j
                      ava.lang.ref.Finalizer$FinalizerThread.run(Finalizer.java:212)
      10  50.00%      java.lang.Object.wait(Native Method);java.lang.Object.wait(Object.java:502);java
                      .lang.ref.Reference.tryHandlePending(Reference.java:191);java.lang.ref.Reference
                      $ReferenceHandler.run(Reference.java:153)


Thread State     Samples  Percentage
TIMED_WAITING         10       1.00%

 Samples  Percentage  Stack Trace
      10  100.00%     java.lang.Thread.sleep(Native Method);com.github.chrishantha.sample.deadlock.Dea
                      dlockApplication.start(DeadlockApplication.java:72);com.github.chrishantha.sampl
                      e.base.App.main(App.java:59)


WARN: Found deadlock(s) in 10 thread dump(s). Refer thread dump: /tmp/jstack-profiler.uDzOz2/1519290041024-thread-dump.txt
```
