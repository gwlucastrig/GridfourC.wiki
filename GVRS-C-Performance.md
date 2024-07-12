
# Introduction
The GvrsReadPerformance program implements a set of tests to evaluate the performance of different aspects
of the GVRS C API read operation. The text below shows timing results for the Row-Major test which was run on
a number of different platforms.  The Row-Major test loops over the cells in a raster grid on a row-by-row basis
performing a data read operation for each cell. Row-Major is a particularly demanding test that exercises the
full suite of functions for a GVRS read operation. As such, it provides a good benchmark for evaluating performance.

For this test, we used the ETOPO1 data set. ETOPO1 is a global-scale grid of elevation and ocean-depth
values that contains over 233 million data cells. For Windows, the test was run on a medium-size laptop computer
with a solid-state drive (SSD). For testing under Linux, we used virtual computer instances
running on Amazon cloud-based services (Amazon EC2 instances). Amazon offers a free tier which
supports one of their lower-end virtual computer configurations, the _t2.micro_.  We also tested
using some of their fee-based virtual computer configurations.

    Data source:   ETOPO1_v1.0.4.gvrs   (uncompressed)
    Raster size:   10800 x 21600 for 233280000 grid cells
    Tile size:     120 x 180 for 10800 tiles
    File size:     455.9 MiB
    Data type:     2 byte integers

| Operating System | Processor           | Memory  | Time (sec) | Operations (Million/sec) |
| ---------------- | ------------------- | ------- | ---------- | ------------------------ |
| Windows          | x86_64 2.2 GHz      | 16 GiB  | 2.012      | 116.06                   |
| Amazon Linux     | x86_64 m6i.large    |  8 GiB  | 2.371      |  93.38                   |
| Amazon Linux     | AMD EPYC c6a.large  |  4 GiB  | 2.185      | 108.60                   |
| Amazon Linux     | ARM m6g.large       |  8 GiB  | 5.202      |  44.84                   |
| Amazon Linux     | x86_64 t2.micro     | 1.0 GiB | 4.847      |  48.13                   |
| Debian Linux     | x86_64 t2.micro     | 1.0 GiB | 4.714      |  49.49                   |
| Amazon Linux     | ARM 64-bit t4g.nano | 0.5 GiB | 6.124      |  38.09                   |

The processing throughput for some of the Linux-based tests is substantially less than that
of the Windows test.  This difference is due to the fact that the cloud-resident Linux
instances ran in a virtual mode and only received a fraction of the processing capacity
of the underlying hardware.  So the time required to run the tests was proportionately
longer than it would have been with a dedicated processor.  On the other hand, running on
the cloud did show that the GVRS C API functions correctly across different variations
of Linux and on different hardware.

## Memory use
The amount of memory used by the GVRS C API is configurable. It is usually selected based
on the needs of the application and the pattern-of-access for the data.  The largest contributor
is the management of _tiles_, which are pieces of the virtual raster that are swapped in and
out of memory on an as-needed basis. Tiles are managed using a _tile cache_ which is discussed
in detail at our [Gridfour Project Notes](https://gwlucastrig.github.io/GridfourDocs/notes/VirtualRaster.html) page.
The Row-Major test requires a tile cache configured for its "large" size.  The maximum memory use
(including the cache and other components) for the Row-Major test was about 5 megabytes.

# Conclusion
One of the goals of the GVRS C software project is to provide an API that is frugal in its
use of computer resources. To that end, we seek an efficient design and implementation.
The fact that the code supports good throughput even on lower-end platforms, suggests that the
software does not consume excessive resources and meets its design goals.

In future work, we hope to conduct testing on dedicated Linux
processors and also on single-board computer configurations such as the Raspberry Pi.
    