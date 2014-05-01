This is a link collection to photutils-related documents, discussions, codes, papers, ... we'll use it to plan the photutils work for summer 2014.

# Plan

We will have a Google Hangout soon: http://doodle.com/9csaybixk5g6vb58i48cv3hk

These are some of the points we should discuss / decide:

* What's the timeline, requirements for `photutils` to become `astropy.photometry`?
  Should there be `photutils` releases (see [milestones](https://github.com/astropy/photutils/issues/milestones)) so that we can get
  more people to try it out?
* Who takes lead on updating the photutils API document?
  Do we need to look at generalised WCS and ccdproc or are those independent?
* What's the timeline for including `findobj`?
  (see [here](https://github.com/astropy/photutils/issues/38))
* Should we use scikit-image as a dependency for photutils?
  E.g. `findobj.moments` is basically a copy of scikit-image code (see [here](https://github.com/larrybradley/findobj/blob/master/findobj/utils/moments.pyx#L6)) and many image analysis and measurement methods are available in scikit-image, e.g. [blob detection](https://github.com/vighneshbirodkar/scikit-image/blob/blob_example/doc/examples/plot_blob.py).
  It would be great to have wrappers for those in photutils that work with world coordinates.

# Documents

* Astropy Photometry API proposal:
  [photometry.py](https://github.com/astrofrog/astropy-api/blob/photometry-api/photometry.py)
  and associated [discussion](https://github.com/astropy/astropy-api/pull/5).
  There's more discussion [here](https://github.com/astrofrog/astropy-api/pull/2)
  and [here](https://github.com/astrofrog/astropy-api/pull/2).
  
  This is mostly from 2012 and since then Astropy has come a long way (e.g. quantities, coordinates)
  and several new parts are in progress (e.g. generalised WCS, ccdproc)
  We probably should re-discuss the `astropy.photometry` API and have an updated API proposal
  before Brigitta starts her GSoC.
* Brigitta Sipőcz - Accepted GSoC 2014
  [proposal](http://www.google-melange.com/gsoc/proposal/review/org/google/gsoc2014/bsipocz/5629499534213120), [blog](http://astrogsoc14.blogspot.co.uk/)
  "Astropy: Enhancing the photutils package functionality"
* Axel Donath - GSoC 2013
  [blog](http://adonath.github.io/), [proposal](http://adonath.github.io/work-plan/)
* Generalized WCS API [proposal](https://github.com/astropy/astropy-api/pull/10), [code](https://github.com/nden/code-experiments/tree/master/generalized_wcs_api) by Nadia Dencheva (@nden).

# Relevant codes

The following codes are relevant for photutils (the future `astropy.photometry`).

* `findobj`: [code](https://github.com/larrybradley/findobj/), [docs](http://findobj.readthedocs.org/en/latest/findobj/index.html) : Larry Bradley (@larrybradley)

  A package to identify stars and estimate source morphological parameters in an astronomical image.

  Planned to be integrated into photutils ... discussion [here](https://github.com/astropy/photutils/issues/38).
* `astropy.ccdproc` [code](https://github.com/astropy/ccdproc), [docs](http://ccdproc.readthedocs.org/en/latest/ccdproc/index.html), API proposal (not merged) [ccdproc_api.py](https://github.com/crawfordsm/astropy-api/blob/ccdproc/ccdproc_api.py) and [discussion](https://github.com/astropy/astropy-api/pull/8).

* Scikit-image [webpage](http://scikit-image.org/), [code](https://github.com/scikit-image/scikit-image), [docs](http://scikit-image.org/docs/dev/)

  Image processing in Python.

# Less relevant codes

The following codes contain related functionality, but are not directly relevant for photutils API or implementation.

* `montage-wrapper` : Tom Robitaille (@astrofrog)
  [webpage](http://www.astropy.org/montage-wrapper/)
  [docs](http://montage-wrapper.readthedocs.org/en/latest/)
  [code](https://github.com/astropy/montage-wrapper)

  Python wrapper for the Montage mosaicking toolkit
* `python-reprojection` : Tom Robitaille (@astrofrog)
  [code](https://github.com/astrofrog/python-reprojection)

  Python-based Astronomical image reprojection
* https://github.com/radio-astro-tools/spectral-cube

  "This package aims to facilitate the reading, writing, manipulation, and analysis of spectral data cubes."
  Is photometry for spectral data cubes in scope or out of scope for photutils?
* https://github.com/durga2112/imagecube

  An independent Astropy affiliated package? maintained?
* C library for Source Extraction and Photometry [code and docs](https://github.com/kbarbary/sep) : Kyle Barbary (@kbarbary)

  A re-implementation of SExtractor background estimation and detection.
  [GPL3 license](https://github.com/kbarbary/sep#license), so can't be used by Astropy / photutils.

* Adam Ginsburg is implementing some [FITS_tools](https://github.com/keflavich/FITS_tools) and [image_registration](https://github.com/keflavich/image_registration) methods.
* There's some image handling functions in [gammapy.image](https://gammapy.readthedocs.org/en/latest/image/index.html) that should either go into Astropy or Photutils ... e.g. [block_reduce_hdu](https://gammapy.readthedocs.org/en/latest/api/gammapy.image.block_reduce_hdu.html).
* Eric Sheldon (@esheldon) has written C code with Python wrapper to interpolate and reconstruct PSFEx images [here](https://github.com/esheldon/psfex) (no license mentioned).
* Dustin Lang (@dstndstn) and David Hogg are working on a GPL-licensed [tractor](https://github.com/dstndstn/tractor).