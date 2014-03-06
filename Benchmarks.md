# Benchmarks

Categories of sample data (more details [here](Sample-Data)):
 * Gaussian random field data on a grid: (x,y,z,d,w)
 * Quasar positions from BOSS DR10: (ra,dec,redshift,1,1) -> (x,y,z,1,1)
 * "Mock" quasar sight-lines: (ra,dec,redshift_lambda,1,1) -> (x,y,z,1,1)

## Algorithm Feature Summary

Algorithms|input-format|binning|cross|auto|notes|
----------|------------|-------|-----|----|-----|
cosmoxi|delta field (xyzdw)|flexible|no|yes|"brute force" method|
gpuxi|delta field (xyzdw)|fixed|no|yes|"brute force" method adapted to GPU using CUDA|
bucketxi|delta field (xyzdw)|flexible|no|yes|Sort pixels into cubic "buckets" and search for pairs in neighboring buckets|
bucketsky|quasar pos. (ra,dec,z)|none|no|yes|Sort quasars into triangular mesh covering sky|
healtest|quasar pos. (ra,dec,z)|flexible|no|yes|Sort quasars into equal area regions using HEALPIX, compare pixels from quasar sight-lines in neighboring regions, creates "mock" sight-lines for each quasar|
templatexi|delta field (xyzdw)|flexible|yes|yes|separates pair search and xi binning, supports "brute force" and "bucket" methods so far, can also turn off binning|

## Verify correctness on XYZ data

```
$ time -p cosmoxi -i sample-data/delta-tinier.dat --verbose --axis2 [-1:2]*1 --rmu
Read 32768 rows from sample-data/delta-tinier.dat
used **533426740** of 536854528 pairs.
real 114.03
user 114.04
sys 0.02
```
```
$ time -p build/gpuxi -i sample-data/delta-tinier.dat --verbose
Read 32768 rows from sample-data/delta-tinier.dat
nchunks: 8
chunksize: 4096
sizeof data: 0.625 MB
warp size: 32
threadsPerBlock (used/max): 256/1024
Shared memory per block (used/max): 2048/49152
Active thread blocks per MP: 8
Num blocks: 16
Total shared memory (used/max): 32768/49152
Time to generate (0):  96.3 ms
Time to generate (1):  171.9 ms
Time to generate (2):  138.3 ms
Time to generate (3):  180.2 ms
Time to generate (4):  218.0 ms
Time to generate (5):  270.2 ms
Time to generate (6):  303.4 ms
Time to generate (7):  335.7 ms
Total elapsed time: 1714.05 ms
used 533426740 of 536854528 pairs.
real 2.17
user 2.05
sys 0.12
```
```
$ time -p build/bucketxi -i sample-data/delta-tinier.dat --verbose --axis2 [-1:2]*1 --rmu --buckets [0:1000]*5
We have 1 buckets
used 533426740 of 536854528 pairs.
Number of distinct pairs 536854528
real 104.86
user 104.87
sys 0.03
```

### Verify Correctness on Quasar Position data

For simple test, ignore quasar sight lines and force all quasars to z=2.1

```
$ time -p bin/bucketxi -i sample-data/qso-pos-2.1-xyz-dummy.dat --verbose --axis2 [-1:2]*1 --rmu --buckets [-6200:6200]*62
Read 166583 rows from sample-data/qso-pos-2.1-xyz-dummy.dat
We have 1365 buckets
used 55036139 of 169345563 pairs.
Number of distinct pairs 13874864653
real 14.25
user 14.23
sys 0.01
```

```
$ time bin/healtest -i sample-data/qso-pos-2.1-dummy.dat --order 1 --disk 1
Transverse comoving scale at z = 2.1: 3820.43
Approx BAO scale at z = 2.1 in rad: 0.0523502
Number of pixels: 48
Max ang dist (in rad) between any pixel center and its corners: 
	0.48146
We have 27 buckets w/ data
used 55036139 of 2817310055 pairs.
Number of distinct pairs 13874864653

real	0m19.331s
user	0m19.314s
sys	0m0.022s
```

## Benchmarks

![](https://raw.github.com/uci-physics-231/turbo-octo-spice/master/images/xiperfplot.png "Xi Performance Comparison")

### Healtest bucketsize performance scaling

For simple test, ignore quasar sight lines and force all quasars to z=2.1

"Good" pair fraction: 55036139/13874864653 (0.0040)

name | order | bucket size (Mpc/h)| num filled buckets | total buckets | considered frac | time |
-----|-------|--------------------|--------------------|---------------|-------------------|------|
bucketxi|n/a|200|1365|238328|0.0122|14.25|
healtest|1|1839|27|48|0.2031|19.331|
healtest|2|972|68|192|0.0898|9.359|
healtest|3|498|204|768|0.0387|5.158|
healtest|4|252|685|3072|0.0180|3.648|
healtest|5|128|2396|12288|0.0100|3.413|
healtest|6|64|8831|49152|0.0067|4.132|
healtest|7|32|33111|196608|0.0052|6.974|


### Quasar sight-lines performance scaling

```
$ time bin/healtest --verbose -i sample-data/qso-pos.dat --order 5 --combine 10
Read 166583 rows from sample-data/qso-pos.dat
Transverse comoving scale at z = 2.1: 3820.43
Maximum distance at z = 2.1 (rad): 0.0523502
Number of pixels: 12288
Max ang dist between any pixel center and its corners: 
	0.0332067 rad (126.864 Mpc/h)
Average forest size: 47.2492 pixels
We have 2386 buckets w/ data
Number of distinct los pairs 6694922755
considered 66483355 of distinct los pairs. (0.00993041)
used 26347426 of los pairs considered. (0.396301)
Number of distinct pixel pairs 14946425473330
considered 58925453049 of distinct pixel pairs. (0.00394244)
used 16486730410 of pixel pairs considered. (0.27979)

real	2m30.582s
user	2m30.564s
sys	0m0.079s
```

ncombine | avg. forest size | consider frac | used frac | time |
---------|------------------|---------------|-----------|------|
50|9.85157|0.00394227|0.27886|8.352|
25|19.4522|0.00394283|0.275728|27.627|
20|23.7479|0.00394214|0.280943|39.096|
10|47.2492|0.00394244|0.27979|150.582|
4|117.752|0.00394258|0.279092|898.453|

~15 minutes to estimate BOSS LyAlpha correlation function!