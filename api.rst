Proposed photutils API
======================

Source detection
----------------

Aperture photometry
-------------------

Given a 2-d Numpy array, find the flux around a few positions with an 
aperture of 3 pixels::

    flux = photutils.aperture_circular(data, xc, yc, 3.)

PSF photometry
--------------
