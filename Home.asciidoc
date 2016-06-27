Welcome to the NeuralNetworks wiki!

Notes about various parts of the code:

##1. Layers

##2. Fully connected layers
###a. Kernels
     These are simply volumes, that also hold a few other info (Stride, padding, bias). Padding is always done with 0's of size = KernelSize.[xy] / 2. This comes about from the fact that "DotAt" convolution alignes the center of kernel with (0,0) of the base image, causing (widthwise-)half of the kernel to hang outside the base image at (0,0).

##3. Convolution Layers

##4. Average Pooling Layers

##5. Max Pooling Layers

##6. Drop Connect Layer

##7. Attenuation Layers
This layer was for my curiosity when I noticed that the images that fail classification consistently contain a grainy speckled character to images. So what if we can train the network on grainy images to start with? More type of Noises need to be supported, currently only has Gaussian noise.

