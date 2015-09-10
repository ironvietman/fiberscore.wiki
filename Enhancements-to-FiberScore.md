## Directional Enhancement
* Uses the directional rank-max opening filter
* Enhances linear regions of an image before FS by:
    * Filtering with a small λ and again with a large λ at every defined angle
    * The images are combined with a Union

## Variable Local Standard Deviation Enhancement
*Uses local standard deviation calculations to adjust correlation coefficients
    * Uses the angle of FS θ and θ┴ to calculate standard deviation
    * Standard deviations are calculated at different template lengths