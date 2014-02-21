### Gaussian Random Fields

name | pts per axis | total points | grid spacing (Mpc) | side length (Mpc)
-----|--------------|--------------|------------|------
nanoer|2|8|5|5
nano|4|64|5|15
micro|16|4096|5|75
tinier|32|32768|5|155
tiny|64|262144|5|315

Fields were generated using `cosmogrf`:

```
cosmogrf --spacing 5 --load-power ../../baofit/models/DR9LyaMocks_matterpower.dat --nx 64 --output sample-data/delta-tinier.dat
```


### Quasar positions from BOSS data

Using bosslya package:

```
bossfilter --verbose -i /data/boss/spAll-dr10q.root[spAll] --annotate "RA:DEC:Z" --save sample-data/qso-pos.dat
cut -d" " -f 2,3,4 sample-data/qso-pos.dat > sample-data/qso-pos-trimmed.dat
mv sample-data/qso-pos-trimmed.dat sample-data/qso-pos.dat
```

From spAll in python:

```python
import pyfits
import numpy

hdulist = pyfits.open('/Users/daniel/Cosmo/LyAlpha/data/spAll-v5_5_10.fits')
ra = hdulist[1].data['RA']
dec = hdulist[1].data['DEC']
z = hdulist[1].data['Z']

radecz = numpy.array([ra,dec,z]).T

with open('sample-data/qso-pos.dat','w') as fout:
    for qsopos in radecz:
        fout.write('%f %f %f\n' % (qsopos[0], qsopos[1], qsopos[2]))
```

Convert to x,y,z :

```
$ cosmo3d --verbose -i sample-data/qso-pos.dat -o sample-data/qso-pos-xyz.dat --bounds
.
.
.
.
Bounding box [-6070.92,6160.02] x [-5638.7,5059.65] x [-874.743,4997.14]
Converted 166583 lines.
```

There were 44 bad redshifts in the list (z<=0) and we can see how many by looking at the number of lines in the input file and comparing that number to the number reported at the end of the output from cosmo3d.

```
wc -l sample-data/qso-pos-xyz.dat
  166539 sample-data/qso-pos-xyz.dat
```

Add dummy field values and weights:

```
awk '{print $0, 1, 1}' sample-data/qso-pos-xyz.dat > sample-data/qso-pos-xyz-dummy.dat
```


#### Add quasar sight lines

```
./addLOS.py -i sample-data/qso-pos.dat -o sample-data/qso-los.dat
```

Convert to xyz: (`addLOS` removed the badshifts)

```
time -p cosmo3d --verbose -i sample-data/qso-los.dat -o sample-data/qso-los-xyz.dat --bounds
Bounding box [-6045.01,6134.45] x [-5614.61,5038.37] x [-870.941,4976.26]
Converted 19422698 lines.
real 150.54
user 116.53
sys 33.93
```

And then add the dummy field values and weights:

```
awk '{print $0, 1, 1}' sample-data/qso-los-xyz.dat > sample-data/qso-los-xyz-dummy.dat
```


### Bucket algorithms

#### Compare using quasar positions on a sphere at z=2.1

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

correct number of pairs to use: `55036139`

total number of pairs to use: `13874864653`

name | order | bucket size (Mpc/h)| num filled buckets | total buckets | npairs considered | time |
-----|-------|--------------------|--------------------|---------------|-------------------|------|
bucketxi|n/a|200|1365|238328|169345563|14.25|
healtest|1|1839|27|48|2817310055|19.331|
healtest|2|972|68|192|1246084068|9.359|
healtest|3|498|204|768|537455771|5.158|
healtest|4|252|685|3072|250161397|3.648|
healtest|5|128|2396|12288|138355316|3.413|
healtest|6|64|8831|49152|92707091|4.132|
healtest|7|32|33111|196608|72811134|6.974|


#### Compare number of pixels to combine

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

~15 minutes to bin BOSS LyAlpha correlation function!
