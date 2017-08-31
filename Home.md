# User Guide
The FakeLoad library can be used to generate 'fake' system loads in your applications or tests. This wiki hopefully provides you with some more thorough and extensive information on how it can be used.

*This wiki is a work in progress, parts of it may not be complete*

## FakeLoad Creation
The most important concept of the library is a `FakeLoad`. Within a `FakeLoad` object you specify the kind of system load you want to simulate. So far, three kinds of system load are supported:
* CPU
* Memory
* Disk IO

You can create `FakeLoad`s in two different ways. One way is to use factory class `FakeLoads`, the other is to use the builder class `FakeLoadBuilder`.

To create a `FakeLoad` object using the factory, simply call:
```java
FakeLoad fakeload = FakeLoads.create();
```

The builder class follows the typical builder pattern:
```java
FakeLoad fakeload = new FakeLoadBuilder().lasting(10, TimeUnit.SECONDS).withCpu(50).build();
```

### Specifying System Load
A `FakeLoad` offers multiple ways to specify the kind of system load you want to generate. You can specify CPU, memory and Disk I/O load as well as the duration of how long you want to simulate the given system loads. You can also add "inner" `FakeLoad`s to a `FakeLoad` object, enabling you to create more elaborate load patterns.

`FakeLoad`s are *immutable*. Therefore each setter method returns a new `FakeLoad` object. Keep this in mind while implementing. 

The following methods can be used to specify system load:
| Signature                         | Description |
|-----------------------------------|-------------|
| `lasting(long, TimeUnit)`         | Specifies the duration of system load generation. |
| `repeat(int)`                     | Specifies how many times the `FakeLoad` is repeated during execution. |
| `withCpu(int)`                    | Sets the CPU load in percent. Can be anywhere from 0 to 100%. |
| `withMemory(long, MemoryUnit)`    | Sets the amount of memory that is to simulated. Enum `MemoryUnit` determines whether to simulate bytes, kilobytes, megabytes or gigabytes. |
| `withDiskInput(long, MemoryUnit)` | Sets the amount of disk input to be simulated. Disk input is specified as amount per second. Enum `MemoryUnit` determines the unit of the amount, e.g. bytes, kilobytes, megabytes or gigabytes. | 
| `withDiskOutput(long, MemoryUnit)`| Sets the amount of disk output to be simulated. Disk output is specified as amount per second. Enum `MemoryUnit` determines the unit of the amount, e.g. bytes, kilobytes, megabytes or gigabytes. |
| `addLoad(FakeLoad)`               | Adds the specified `FakeLoad` object as a "child" to the `FakeLoad` object on which the method is called. |
| `addLoads(Collection<FakeLoad>`   | Adds all `FakeLoad`s within the specified collection as "children" to the `FakeLoad` object on which the method is called. |

As each of these methods also returns a `FakeLoad` object, you can simply chain methods together during creation. For instance, creating a `FakeLoad` that will simulate a CPU of 50%, a disk input of 20 MB/s and a disk output of 10 kB/s that will be executed all for a length of 10 seconds, you would type the following:
```java
FakeLoad fakeload = FakeLoads.create()
    .lasting(10, TimeUnit.SECONDS)
    .withCpu(50)
    .withDiskInput(20, MemoryUnit.MB)
    .withDiskOutput(10, MemoryUnit.KB);
```
To add inner "children" `FakeLoad` objects, simply use methods `addLoad(FakeLoad)` and `addLoads(Collection<FakeLoad>)`. For example, a `FakeLoad` that would produce a CPU of 10% for 10 seconds, 20% for 20 seconds, and so on all the way to 100%, could be created like this:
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

## FakeLoad Execution
### Customization