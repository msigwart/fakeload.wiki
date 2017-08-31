The FakeLoad library can be used to generate 'fake' system loads in your applications or tests. This guide hopefully provides you with some more thorough and extensive information on how it can be used. For further information check out the [javadocs](https://msigwart.github.io/fakeload/releases/0.1.0/javadoc/).

# FakeLoad Creation
The most important concept of the library is a `FakeLoad`. Within a `FakeLoad` object you specify the kind of system load you want to simulate. So far, three kinds of system load are supported:
* **CPU**
* **Memory**
* **Disk I/O**

You can create FakeLoads in two different ways. One way is to use factory class `FakeLoads`, the other is to use the builder class `FakeLoadBuilder`.

To create a `FakeLoad` object using the factory, simply call:
```java
FakeLoad fakeload = FakeLoads.create();
```

The builder class follows the typical builder pattern:
```java
FakeLoad fakeload = new FakeLoadBuilder().lasting(10, TimeUnit.SECONDS).withCpu(50).build();
```

## Specifying System Load
A `FakeLoad` offers multiple ways to specify the kind of system load you want to generate. You can specify CPU, memory and Disk I/O load as well as the duration of how long you want to simulate the given system loads. You can also add "inner" `FakeLoad`s to a `FakeLoad` object, enabling you to create more elaborate load patterns.

`FakeLoad` objects are *immutable*. Therefore each setter method returns a new `FakeLoad` object. Keep this in mind while implementing. 

The following methods can be used to specify system load:

Signature | Description
--------- | -----------
`lasting(long, TimeUnit)`         | Specifies the duration of system load generation.
`repeat(int)`                     | Specifies how many times the FakeLoad is repeated during execution.
`withCpu(int)`                    | Sets the CPU load in percent. Can be anywhere from 0 to 100%.
`withMemory(long, MemoryUnit)`    | Sets the amount of memory that is to simulated. Enum `MemoryUnit` determines whether to simulate bytes, kilobytes, megabytes or gigabytes.
`withDiskInput(long, MemoryUnit)` | Sets the amount of disk input to be simulated. Disk input is specified as amount per second. Enum `MemoryUnit` determines the unit of the amount, e.g. bytes, kilobytes, megabytes or gigabytes. 
`withDiskOutput(long, MemoryUnit)`| Sets the amount of disk output to be simulated. Disk output is specified as amount per second. Enum `MemoryUnit` determines the unit of the amount, e.g. bytes, kilobytes, megabytes or gigabytes.
`addLoad(FakeLoad)`               | Adds the specified FakeLoad as a "child" to the `FakeLoad` object on which the method is called.
`addLoads(Collection<FakeLoad>`   | Adds all FakeLoads within the specified collection as "children" to the `FakeLoad` object on which the method is called.


As each of these methods also returns a `FakeLoad` object, you can simply chain methods together during creation. For instance, creating a `FakeLoad` that will simulate a CPU of 50%, a disk input of 20 MB/s and a disk output of 10 kB/s that will be executed all for a length of 10 seconds, you would type the following:
```java
FakeLoad fakeload = FakeLoads.create()
    .lasting(10, TimeUnit.SECONDS)
    .withCpu(50)
    .withDiskInput(20, MemoryUnit.MB)
    .withDiskOutput(10, MemoryUnit.KB);
```

To add inner "children" FakeLoads, simply use methods `addLoad(FakeLoad)` and `addLoads(Collection<FakeLoad>)`. For example, a FakeLoad that would produce a CPU of 10% for 10 seconds, 20% for 20 seconds, and so on all the way to 100%, could be created like this:
```java
FakeLoad f1 = FakeLoads.create().lasting(10, TimeUnit.SECONDS).withCpu(10);
FakeLoad f2 = FakeLoads.create().lasting(20, TimeUnit.SECONDS).withCpu(20);
    ...
FakeLoad f10 = FakeLoads.create().lasting(100, TimeUnit.SECONDS).withCpu(100);

FakeLoad fakeload = FakeLoads.create()
    .addLoad(f1)
    .addLoad(f2)
        ...
    .addLoad(f10);
```

# FakeLoad Execution
After we have created a `FakeLoad` object, we want to execute it. FakeLoads are executed with an executor class of type 
`FakeLoadExecutor`. The executor is responsible for how the system load specified within a FakeLoad object is actually simulated. A factory class `FakeLoadExecutors` is available to offer convenience methods for creating executors. So far only one kind of executor exists, the `DefaultFakeLoadExecutor`. This is how you would execute an existing FakeLoad object:
```java
FakeLoad fakeload = FakeLoads.create().lasting(10, TimeUnit.SECONDS).withCpu(...

FakeLoadExecutor executor = FakeLoadExecutors.newDefaultExecutor();
executor.execute(fakeload);
```
**Important:** Using the factory method is the preferred way to get an instance of the DefaultFakeLoadExecutor, as it takes care of setting up the simulation infrastructure in the background. Especially when you intend on executing FakeLoad objects concurrently from different threads, you should use the factory method for creating executor instances. FakeLoadExecutor instances created with the factory actually share the simulation infrastructure thus enabling correct concurrent execution of FakeLoads. If you do want to wire up DefaultFakeLoadExecutor instances by hand, be sure to use the same simulation infrastructure for all executors.

## Disk I/O
Disk I/O is simulated by reading/writing a specific amount of data from/to file. The `DefaultFakeLoadExecutor` uses files called *input.tmp* and *output.tmp* for disk input and output, respectively. These files need to be located in the temporary directory as indicated by system property **java.io.tmpdir**. This directory is typically "/tmp", or "/var/tmp" on Unix-like platforms. On Microsoft Windows systems the java.io.tmpdir property is typically "C:\\WINNT\\TEMP". You can set the property with `-Djava.io.tmpdir=/<tmpdirectory>`.

**To reliably simulate disk input, the *input.tmp* file should be at least twice as big as the available memory on your machine in order to prevent caching.** If you have a 16GB RAM the file should be at least 32GB big. Such a file could be created using the utility `dd` on Unix-like platforms, for example like this:

```bash
time sh -c "dd if=/dev/zero of=[PATH_TO_TMP_DIR]/input.tmp bs=[BLOCK_SIZE]k count=[LOOPS] && sync"
```
Below command will produce a 32GB file in /tmp/input.tmp:
```bash
time sh -c "dd if=/dev/zero of=/tmp/input.tmp bs=4k count=8388608 && sync"
8388608+0 records in
8388608+0 records out
34359738368 bytes transferred in 76.140237 secs (451269128 bytes/sec)
```
Command `time` is used to benchmark the write operation.

## Simulation Infrastructure
The DefaultFakeLoadExecutor consists of a `FakeLoadScheduler` and a `SimulationInfrastructure` instance. The scheduler is responsible for correctly scheduling system load instructions of a FakeLoad object for execution on the simulation infrastructure. The simulation infrastructure itself consists of multiple threads each responsible for a certain aspect of system load simulation. More information on how system load is actually generated can be found [here](https://github.com/msigwart/fakeload/wiki/Simulating-System-Load).

# Customization
All classes regarding the execution of FakeLoad objects have been designed with extensibility in mind. The interfaces `FakeLoadExecutor`, `FakeLoadScheduler`, `SimulationInfrastructure` and `LoadSimulator` can all be implemented by subclasses to create custom types. For more information consult the [javadocs](https://msigwart.github.io/fakeload/releases/0.1.0/javadoc/).