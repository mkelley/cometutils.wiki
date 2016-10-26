# cometutils sketch and ideas

`photometry` module
* `afrho2fluxd` - Afρ quantity to flux density.
* `afrho2Q` - approximate Afρ quantity to dust production rate.
* `efrho2fluxd` - εfρ quantity to flux density.
* `fluxd2afrho` - flux density to Afρ quantity.
* `fluxd2efrho` - flux density to εfρ quantity.
* `flux2Q` - total band flux to gas production rate.
* `Q2flux` - gas production rate to total band flux.
* `m2QH2O` - apparent magnitude to water production rate using the Jorda et al. relationship.
* `azphot` - photometry based on azimuthal average/median profile.

`enhance` module
* `radial` - normalize image with a 1/ρ surface brightness profile
* `azimuthal` - normalize image with an azimuthal average
