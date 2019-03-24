
So you have decided to calculate the visibility of an element of an arbitrary van der Waals heterostructure.
First and foremost, you are going to need the refractive indices of all the layers in your sample, at least in the visible range. Some of them may be anisotropic in nature and you are going to need both the in-plane and out-of-plane polarisation refractive indices.

Usually, in references, they have refractive indices given in the form of a graph between the refractive index and wavelength. But in the programs that I have given here, I don't take graphs as inputs, I take tables.

Now how do you convert the given graphical information into a tabular form?

The software [WebPlotDigitiser](https://automeris.io/WebPlotDigitizer/) was of tremendous use to me here. You can read about how to use it on their website.

I have provided the Matlab codes which I used to calculate the visibility of graphene. This should give you an idea of how to go about performing these calculations. The examples I have provided is for the three-layer heterostructure Graphene-BN-SiO2 and four-layer graphene-BN-MoS2-SiO2. The ones with the suffix 'substrate' in the filename don't include graphene. According to the equation for visibility, you need the reflected intensity from the entire heterostructure as well as from the substrate. If the graphene is on top (which is true in my case), then the intensity for the substrate can be obtained by using the program for the case with graphene and simply replace the refractive index of graphene with that of air.

I have included the codes of just these two as the code for the other heterostructures in the paper are very similar to the ones I have given here. In fact, similar codes will work for an arbitrary heterostructure. What you will probably have to change are the refractive indices and the reflection formula (if the number of layers in your stack is different from the ones I have used). Reflection formula can be obtained in a recursive manner as I have explained in the paper.

Pro-tip: Don't use recursion each time you want to calculate visibility. That will make it very slow. Use recursion to derive the formula once and then put the formula in its entirety in the code directly.