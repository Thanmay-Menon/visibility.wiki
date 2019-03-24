Incorporating these aspects makes your results more accurate and fine-tuned to your apparatus. And it's pretty easy to do too. As I have explained in the paper, for this, you first need to find the spectrum of the source and the spectral sensitivity of the camera.

Commonly, incandescent Tungsten-Halogen lamps are used whose spectrum can be approximated by a black-body at 3100K temperature.

The camera you use to photograph the samples has an image sensor with its own associated spectral sensitivity (it doesn't vary much from sensor to sensor; see this [paper](https://ieeexplore.ieee.org/document/6475015) for more details) that is probably given in its datasheet. To find the datasheet, look for the manufacturer and model number of the camera, figure out what is the sensor type and search for its datasheet online.

For example, our lab owned an Olympus UC30 camera for which I found the sensor type to be Sony ICX 252 AQ from [here](https://unicam.hu/files/olympus-xc10/XC10_prospektus.pdf) (on page 16) and I found its datasheet [here](http://pdf.datasheetcatalog.com/datasheet/sony/a6803031.pdf). This is what the spectral sensitivity graph of my camera looks like:

![spectral sensitivity](https://github.com/qubit-ensemble/upgraded-broccoli/blob/master/For%20Wiki/spectral%20sensitivity%20of%20UC30.png)
You can clearly see that the R,G,B channels have their maximums on approximately their respective wavelengths. This also means for each wavelength and thickness of different layers, you will have three values of intensity-one corresponding to each channel.

To help you get started, I have included the function spectral_chacteristics_integrate() which accepts an intensity vector and one optional argument which is the precision of wavelength used during the trapezoidal numerical integration. Default precision is 1 nm. To adapt it to your setup, you would have to replace red_spec.mat, green_spec.mat and blue_spec.mat with your camera's spectral sensitivity curves. If you have a different source than a tungsten-halogen bulb, you would probably have to change the source function too (I have used the Planck function at 3100K).




