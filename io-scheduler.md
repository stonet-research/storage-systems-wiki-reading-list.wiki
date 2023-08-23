Optimizations for Linux storage stack:

* Linux Block IO: Introducing Multi-queue SSD Access on Multi-core Systems, Systor 13
* Optimizing the Block I/O Subsystem for Fast Storage Devices, TOCS 14
* FlashShare: Punching Through Server Storage Stack from Kernel to Firmware for Ultra-Low Latency SSDs, OSDI 18
* Asynchronous I/O Stack: A Low-latency Kernel I/O Stack for Ultra-Low Latency SSDs, ATC 19
* Rearchitecting Linux Storage Stack for µs Latency and High Throughput, OSDI 21

User space I/O:

* SPDK: A Development Kit to Build High Performance Storage Applications, CloudCom 2017

I/O interface:

* Efficient IO with io_uring [link](https://kernel.dk/io_uring.pdf)
* Understanding Modern Storage APIs: A systematic study of libaio, SPDK, and io_uring, systor 22
* 

Others:

* IOCost: block IO control for containers in datacenters, ASPLOS 2022 

## Resources

### Linux Storage Stack

* [A Block Layer Introduction Part I: The bio Layer](https://lwn.net/Articles/736534/)
* [Block layer introduction part 2: the request layer](https://lwn.net/Articles/738449/)
* [The Multiqueue Block Layer](https://lwn.net/Articles/552904/)
* [A Description of Linux Storage Stack](https://wxdublin.gitbooks.io/deep-into-linux-and-beyond/content/io.html)
* [Lecture(IBM): An Introduction to the Linux Kernel Block I/O Stack](https://chemnitzer.linux-tage.de/2021/en/programm/beitrag/165)

### io_uring

* [What is io_uring?](https://unixism.net/loti/what_is_io_uring.html)
* [io_uring submission](https://unixism.net/loti/ref-liburing/submission.html#c.io_uring_submit)
* [io_uring submission](https://unixism.net/loti/tutorial/sq_poll.html#sq-poll)





