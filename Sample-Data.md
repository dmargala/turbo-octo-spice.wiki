### Gaussian Random Fields

name | pts per axis | total points | grid spacing (Mpc) | side length (Mpc)
-----|--------------|--------------|------------|------
delta-nanoer.dat|2|8|5|5
delta-nano.dat|4|64|5|15
delta-micro.dat|16|4096|5|75
delta-tinier.dat|32|32768|5|155
delta-tiny.dat|64|262144|5|315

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
