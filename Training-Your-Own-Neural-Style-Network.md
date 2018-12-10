"How can I style a painting based on my own images?" you ask. That's a great question. With the approach of 
 Johnson's [Perceptual Losses for Real-Time Style Transfer and Super-Resolution](http://cs.stanford.edu/people/jcjohns/eccv16/), you have to train a new network for every painting! 

Let's see how to do that.

![How the Transformation Network is used](https://raw.githubusercontent.com/pukacheen/MagicBrush/master/docs/network.png)

Before we begin:
* make sure you can ssh into your Google Cloud VM, as shown [here]. This just pre-installs Tensorflow (and GPU drivers) for you, so it's easier!

1. first, we need to clone the repository (if you haven't already)
```
git clone git@github.com:pukacheen/MagicBrush.git
cd training
```

2. Install the requirements 

Requirements:
- TensorFlow (already installed for you if you used Google Cloud VM)
- Python 2.7.9, Pillow 3.4.2, scipy 0.18.1, numpy 1.11.2 ()
```
pip install -r requirements.txt
```
- ffmpeg
I can install `ffmpeg` by running the following in the Python shell.
```
import imageio
imageio.plugins.ffmpeg.download()
```

3. Download MSCOCO dataset, and also the VGG net: Run `./setup.sh`.
* This takes an hour! MSCOCO is really big.

4. Training: If you have one GPU, and your image is called `examples/style/wave.jpg`, you can train a network by calling the `run_train.sh` script:
```
GPUS=0 IMG=wave ./run_train.sh
```

## Implementation Details
Our implementation uses TensorFlow to train a fast style transfer network. We use roughly the same transformation network as described in Johnson, except that batch normalization is replaced with Ulyanov's instance normalization, and the scaling/offset of the output `tanh` layer is slightly different. We use a loss function close to the one described in Gatys, using VGG19 instead of VGG16 and typically using "shallower" layers than in Johnson's implementation (e.g. we use `relu1_1` rather than `relu1_2`). Empirically, this results in larger scale style features in transformations.

## Acknowledgments
This info is modified from https://github.com/lengstrom/fast-style-transfer/. For more details, go to the README in the training folder!

This implementation is based off of a combination of Gatys' [A Neural Algorithm of Artistic Style](https://arxiv.org/abs/1508.06576), Johnson's [Perceptual Losses for Real-Time Style Transfer and Super-Resolution](http://cs.stanford.edu/people/jcjohns/eccv16/), and Ulyanov's [Instance Normalization](https://arxiv.org/abs/1607.08022).
