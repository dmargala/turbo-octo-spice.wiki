## Domain Model Glossary

 * Power Function: A function that encapsulates the desired set of correlations for a survey realization
 * Density Field: A 3-d field representing the density of neutral hydrogen
 * Quasar Survey: A collection of hundreds of thousands quasar spectra
 * Quasar Spectrum: A 1-d array of transmitted flux values from a quasar
 * Quasar Continuum: The intrinsic flux of the quasar (no absoption along the line of sight, no atmosphere, telescope, etc..)
 * Noise Model: Blanket term to encapsulate all atmospheric, telescope, and ccd effects
 * Position: The 3-d position of a quasar

## Domain Model Graph

![](https://raw.github.com/uci-physics-231/turbo-octo-spice/master/images/DomainModelGraph.jpg)

## Use Cases

### Density Field Realizations Along Lines Of Sight

 * User specifies a file containing list of *quasar positions* and optionally a set of *quasar continuum*
 * User specifies a *power function*
 * Program calculates correlated *density field* along lines of sight to specified *quasar positions*
 * Program calculates transmitted flux fraction of the *quasar continuum* through the *density field*
 * Program saves a set of *quasar spectrum* with no noise effects added

### Survey Effects
 * User specifies a set of "clean" *quasar spectrum* (see above use case)
 * User specifies set of parameters that specify a *noise model* features (TBD)
 * Program applies the *noise model* to the "clean" *quasar spectra*
 * Program saves the noisy data as a *quasar survey*