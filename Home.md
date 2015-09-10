# FiberScore  
Template match algorithm  
* Calculates the probability of a pixel belonging to a fiber and its angle by:
    * Using a Gaussian template to find the correlation against a pixel neighborhood (defined by a Bresenham line)
    * Finding the standard deviation within a pixel neighborhood

## FiberScore Parameters
* L – Template length (λ-1)
* K – Angular resolution of θ and
* θ┴ (δθ = π/(2K))
* TC – Minimum for accepted correlation coefficients
* M – Minimum for normalized standard deviation
* N – Minimum value for ratio of normalized standard deviations
* T –Minimum for image intensity values along the perpendicular template