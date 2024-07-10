
# Introduction
The GvrsReadPerformance program implements a set of tests to evaluate the performance of different aspects
of the GVRS C API read operation. The text below shows timing results for the Row-Major test which was run on
a number of different platforms.  The Row-Major test loops over the cells in a raster grid on a row-by-row basis
performing a data read operation for each cell.

For this test, we used the ETOPO1 data set. ETOPO1 is a global-scale grid of elevation and ocean-depth
values that contains over 233 cells. For Windows, the test was run on a medium-size laptop computer
with a solid-state drive (SSD). Because a dedicated Linux machine was not available for testing,
we used virtual computer instances running on Amazon cloud-based services (Amazon EC2 instances).
To do so, we took advantage of Amazon's free tier. Under the free tier, Amazon offers one of their lower-end
virtual computer configurations, the _t2.micro_.  In addition to the Intel architectures (x86_64), we
also tested using an Amazon _t4g.nano_ instance.  The t4g.nano runs on a Amazon Graviton 2 processor,
which is based on the ARM architecture.

    Data source:   ETOPO1_v1.0.4.gvrs   (uncompressed)
    Raster size:   10800 x 21600 for 233280000 grid cells
    Tile size:     120 x 180 for 10800 tiles
    File size:     455.9 MiB
    Data type:     2 byte integers

| Operating System | Processor           | Memory  | Time (sec) | Operations (Million/sec) |
| ---------------- | ------------------- | ------- | ---------- | ------------------------ |
| Windows          | x86_64 2.2 GHz      | 16 GiB  | 2.012      | 116.06                   |
| Amazon Linux     | x86_64 t2.micro     | 1.0 GiB | 4.847      |  48.13                   |
| Debian Linux     | x86_64 t2.micro     | 1.0 GiB | 4.714      |  49.49                   |
| Amazon Linux     | ARM 64-bit t4g.nano | 0.5 GiB | 6.124      |  38.09                   |

The processing throughput for the Linux-based tests is substantially less than that
of the Windows test.  This difference is due to the fact that the cloud-resident Linux
instances ran in a virtual mode and only received a fraction of the processing capacity
of the underlying hardware.  So the time required to run the tests was proportionately
longer than it would have been with a dedicated processor.  On the other hand, running on
the cloud did show that the GVRS C API functions correctly across different variations
of Linux and on different hardware.

# Conclusion
The timing results indicate that the GVRS C API can perform read operations at acceptable rates
across a vaiety of platforms.  In future work, we hope to conduct testing on dedicated Linux
processors and also on single-board computer configurations such as the Raspberry Pi.
Our expectation is that processing rates will match or exceed those shown above.
    