
```python
import pyfits
import numpy

hdulist = pyfits.open('/Users/daniel/Cosmo/LyAlpha/data/spAll-v5_5_10.fits')
ra = hdulist[1].data['RA']
dec = hdulist[1].data['DEC']
z = hdulist[1].data['Z']

radecz = numpy.array([ra,dec,z]).T

with open('qso-pos.dat','w') as fout:
    for qsopos in radecz:
        fout.write('%f %f %f\n' % (qsopos[0], qsopos[1], qsopos[2]))
```

