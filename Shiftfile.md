'''Shiftfiles''' are files of the [[EM (file format)| *.em format]]. A shiftfile contains the additional alignment shifts as determined by [[EmSARTRefine]] for each particle in the particle list used and projection in the tiltseries.

==Specification==

Shiftfiles are M x N x 2 matrices of type double for N projections and M fiducials. For each particle, the X and Y shift are stored for each projection in the last dimension as [x Y].