Here we collect some test datasets for photutils development.

We still have to discuss where / how to store and use them for unit and high-level tests and for documentation.

* Hubble: https://github.com/scikit-image/scikit-image/pull/986
* Fermi LAT: https://github.com/gammapy/gammapy/tree/master/gammapy/datasets/fermi
* Simulated in findobj : https://github.com/larrybradley/findobj/blob/master/findobj/tests/test_findstars.py#L136
* Use Astrometric tools to simulate some example datasets?
* Use Astroquery to download various test datasets and mark tests `@remote_data`?
* Infrared images from IRSA. I (@stargaser) have some Python code to retrieve WISE or 2MASS images. More interesting would be to download a Spitzer image from one of the large programs. I'd like the examples to include use of photutils on a calibrated image in MJy/sr or Jy/pixel units and show how to get proper units out.