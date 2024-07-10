
**Work in Progress, more text to follow**

The GvrsReadPerformance program implements a set of tests to evaluate the performance of different aspects
of the GVRS C API read operation. The text below shows timing results for the Row-Major test which was run on
a number of different platforms.  The Row-Major test loops over the cells in a raster grid on a row-by-row basis
performing a data read operation for each cell.

For this test, we used the ETOPO1 data set. ETOPO1 is a global-scale grid of elevation and ocean-depth
values that contains over 233 cells. For Windows, the test was run on a medium-size laptop computer
with a solid-state drive (SSD). Because a dedicated Linux machine was not available for testing,
we used virtual computer instances running on Amazon cloud-based services (Amazon EC2 instances).
And because we were restricted to Amazon's free tier, we used Amazon's lower-end configurations (t2.micro and t4g.micro).
Although the CPU clock speeds for these cloud-based instances are similar to those of the Windows laptop,
they run with a fractional processing capacity. So the time required
to run the tests was proportionately longer than it would have been with a dedicated processor.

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

The timing results indicate that the GVRS C API can perform read operations at rates of at least
40 million read operations per second even on low-end processors.  We were able to build
and compile the code on each of the machines listed, including both Intel and ARM architectures
(the t4g.nano is Amazon's Graviton 2 architecture, which is based on the ARM specification). 
    