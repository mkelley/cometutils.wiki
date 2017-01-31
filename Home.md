# cometutils sketch and ideas

## `photometry`
* `afrho2fluxd` - Afρ quantity to flux density.
* `afrho2Q` - Approximate Afρ quantity to dust production rate.
* `efrho2fluxd` - εfρ quantity to flux density.
* `fluxd2afrho` - Flux density to Afρ quantity.
* `fluxd2efrho` - Flux density to εfρ quantity.
* `flux2Q` - Total band flux to gas production rate.
* `m11` - Correct apparent magnitude to r_h=1 au, Δ=1 au.
* `m110` - Correct apparent magnitude to r_h=1 au, Δ=1 au, phase=0°.
* `m2QH2O` - Apparent magnitude to water production rate using the Jorda et al. (2008) relationship.
* `phaseH` - Halley dust phase function, derived by Schleicher et al. (1998).
* `phaseHM` - Halley-Marcus dust phase function, compiled by D. Schleicher.
* `Q2flux` - Gas production rate to total band flux.
* `redden_func` - Function decorator that reddens another spectral function.
* `redden_spec` - Redden the given spectrum with a constant reflectivity gradient.
* `specgrad` - Compute spectral reflectivity gradient.
* `hb` - Submodule for working with Hale-Bopp filter photometry.
  * `cal_oh` - Compute OH calibration coefficients.
  * `continuum_color` - Compute continuum color `Rm`.
  * `ext_aerosol_bc` - Aerosol extinction for BC filter.
  * `ext_aerosol_oh` - Aerosol extinction for OH filter
  * `ext_total_oh` - Total extinction for OH filter.
  * `ext_ozone_oh` - Ozone extnction for OH filter.
  * `ext_rayleigh_oh` - Rayleigh extinction for OH filter.
  * `flux_gas` - Convert gas filter magnitude to total band flux.
  * `flux_oh` - Convert OH magnitude to total band flux.
  * `fluxd_continuum` - Extrapolate BC continuum to another filter.
  * `Rm2specgrad` - Convert continuum color `Rm` to spectral reflectivity gradient `S`.


## `image` - Spatial analysis and image enhancement
* `comet_centroid` - Centroid on an active comet, predicting the nucleus location at the zero aperture limit.
* `azimuthal_profile` - Surface brightness distribution versus azimuth.
* `radial_profile` - Surface brightness distribution versus distance.
* `azimuthal_norm` - Normalize image with an azimuthal average or median.
* `larson_sekanina_filter` - Edge detection with a rotational gradient filter.
* `radial_norm` - Normalize image with a 1/ρ surface brightness profile.
* `rotational_filter` - Subtract or normalize with a rotated copy of the image.
* `rvsf` - Radially variable spatial filter.
* `unsharp_mask` - Edge detection with an unsharp mask.
* `rect2polar` - Transform an image from rectangular to polar coordinates.
* `polar2rect` - Transform an image from polar to rectangular coordinates.


## `dynamics` - Gas and dust in space
* `haser` - Gas coma radial profile based on the Haser (1957) model.
* `syndynes` - Generate syndynes (lines of constant β).
* `synchrones` - Generate synchrones (lines of constant ejection date).
* `vectorial` - Gas coma radial profile based on the vectorial model of Festou (1981).

## `geometry` - Observing geometry.
* `projected_vector` - Position angle of a vector, given an observation's coordinates.

## `recipes` - Examples for common tasks without dedicated functions
* `azphot` - Photometry based on azimuthal median profile.


## Unsorted
* `jet???` - plot (half) great circles given a position angle and sky coordinates.
* `sublimation` - Cowan and A'Hearn (1979) sublimation model (including all updates since).
* `parse_comet` - Parse a string and return a comet designation.
* `parse_asteroid` - Parse a string and return an asteroid designation.

## Other useful things
* More general utilities that are/should go elsewhere:
  * Aperture photometry: use photutils, https://github.com/astropy/photutils .
  * Solar flux: solar flux density at 1 au, generally useful throughout the Solar System.
  * Near-Earth Asteroid Thermal Model: best in an asteroid package.
  * Periodograms and periodicity finding.
    * [Lomb-Scargle](http://docs.astropy.org/en/stable/stats/lombscargle.html) analysis is in Astropy.
  * Ephemerides: low precision OK for observation planning.
  * Observation planning utilities that easily handle moving targets.
  * Co-moving WCS: create a WCS centered in a moving target's rest frame, potentially based on an existing WCS.

* Develop a quick analysis tool for comet images with Ginga.