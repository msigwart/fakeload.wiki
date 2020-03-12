* [CPU load simulation does not work in Docker](https://github.com/msigwart/fakeload/wiki/FAQ#cpu-load-simulation-does-not-work-in-docker)
* [I'm getting a FileNotFoundException when trying to simulate Disk Input. What do I need to do?](https://github.com/msigwart/fakeload/wiki/FAQ#im-getting-a-filenotfoundexception-when-trying-to-simulate-disk-input-what-do-i-need-to-do)

## CPU load simulation does not work in Docker
In versions <= 0.4.0, the CPU load simulation does not work correctly if FakeLoad is executed in a containerized environment (e.g., Docker). This issue was [resolved](https://bugs.openjdk.java.net/browse/JDK-8228428) in Java 14. Thus, if you plan to use FakeLoad in containerized environment, you should use versions >= 0.5.0 and Java 14.

## I'm getting a FileNotFoundException when trying to simulate Disk Input. What do I need to do?
The FakeLoad library simulates disk input by reading bytes from a file. This file needs to be called input.tmp and needs to reside in the temporary directory as defined by Java system property `"java.io.tmpdir"`. This directory is typically "/tmp", or "/var/tmp" on Unix-like platforms. On Microsoft Windows systems the java.io.tmpdir property is typically "C:\WINNT\TEMP". You can set the property when starting the JVM with -Djava.io.tmpdir=/<tmpdirectory>.

When you receive a FileNotFoundException that means file "input.tmp" does not exist in the temporary directory. To create the file you could use utility `dd` on Unix-like platforms, for example like this:

`time sh -c "dd if=/dev/zero of=[PATH_TO_TMP_DIR]/input.tmp bs=[BLOCK_SIZE]k count=[LOOPS] && sync"`

E.g., below command will produce a 32GB file in /tmp/input.tmp:

`
time sh -c "dd if=/dev/zero of=/tmp/input.tmp bs=4k count=8388608 && sync"
8388608+0 records in
8388608+0 records out
34359738368 bytes transferred in 76.140237 secs (451269128 bytes/sec)
`

Command time is used to benchmark the write operation.

**Important!** To reliably simulate disk input, the input.tmp file should be at least twice as big as the available memory on your machine in order to prevent caching. If you have a 16GB RAM the file should be at least 32GB big.