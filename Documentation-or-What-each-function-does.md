### beam_profile_integrate(intensity,Numerical aperture, precision (optional)) 
Assumes a Gaussian beam profile and integrates the intensity over all the angles from 0 to inverse sine of numerical aperture. This way we account for oblique incidence of incident light. Returns the results of this integration. We haven't put in the pre-factors that usually accompany a gaussian as these would be cancelled (from the numerator and denominator) anyway when the intensities are substituted in the visibility formula. Read [here](https://github.com/qubit-ensemble/upgraded-broccoli/wiki/Beam-Profile) for more details.

### getkgra(wavelength)
Returns the imaginary part of the refractive index of graphene when the polarisation is parallel to the graphene plane. Real part is assumed to be constant (and equal to 2.7) as far as this analysis is concerned. wavelength is in nm.

### getnkmos2_para_pol(wavelength)
returns two outputs- first is the real part of the refractive index of MoS2 when the polarisation is parallel to its plane and the second output is the corresponding imaginary part. wavelength is in nm.

### getnmos2_perp_pol(wavelength)
Returns the refractive index of MoS2 when polarisation is perpendicular to the plane. This time, the refractive index is purely real. Again, the wavelength is in nm.

### getnsi(wavelength)
Returns two outputs-real and imaginary part of the refractive index of Si. wavelength is in nm.

int_BN_MoS2_SiO2_substrate_p