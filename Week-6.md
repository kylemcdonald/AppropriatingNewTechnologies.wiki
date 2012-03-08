This week's topic was decided by a poll, so we're going to talk about sound and language.

# Class Notes

## Stuff we're not talking about

These things were voted down, but had at least one person who was "superduper interested" so I'll mention them briefly.

#### Optical Character Recognition (OCR)

It works for printed material. If you want high accuracy, you need to train on the font you're detecting. Handwriting recognition is a whole different topic. Get started with OCR using [ofxTesseract](https://github.com/kylemcdonald/ofxTesseract).

#### Gesture recognition

One of the more popular gesture recognition algorithms is the [$1 Unistroke Recognizer](http://depts.washington.edu/aimgroup/proj/dollar/) or just "Dollar Recognizer". roxlu has [an addon](https://github.com/roxlu/ofxOneDollar) implementing this technique. Around 2006/2007 after the Nintendo Wii was released and around the release of the first iPhone, there was a huge renaissance of people playing with gesture recognition, and it was eventually incorporated into most of our devices.

#### Shape analysis and matching

OpenCV has a huge slew of tools for this. Most of the techniques are based on calculating "descriptors", or invariant features (normally rotation and scale invariant) and then matching those features. See `cv::matchShapes()` and `cv::moments()`. Another algorithm is called [Shape Contexts](http://www.eecs.berkeley.edu/Research/Projects/CS/vision/shape/sc_digits.html) and creates a point-by-point mapping between two point distributions using local "signatures".

#### Working with public computers

I wanted to talk about some things related to hiding data, automating data retrieval, and minimizing the fallout from pushing boundaries.

#### Computer Security

There are some great sites out there that let you practice classic intrusion techniques in a legal way. I would really like to see these ideas used for non-malicious artistic use, but haven't seen any good examples yet. A short note about [Bender from the Future](https://github.com/rails/rails/issues/5239).

#### Bar codes, QR codes, Steganography, Transcoding

There is a huge genre of work that is just about transcoding, though the motivations of the artists are usually placed elsewhere. See Campbell's [Formula for Computer Art](http://www.jimcampbell.tv/portfolio/miscellaneous_references/) (2001). Steganography is the act of hiding data while you're doing this kind of transcoding. Bar codes and QR codes are related in that they are a sort of hidden message simply because they are not human-readable.

#### Multitouch

Multitouch has a long history, but it rose to prominence with [Jeff Han's demos](http://cs.nyu.edu/~jhan/ftirtouch/) in 2006, with the demo video that inspired a million demo videos. Now it's built into our trackpads, and on OSX you can access the data with sub-millimeter precision at 125Hz starting with [MTDeviceCreateDefault](http://www.steike.com/code/multitouch/). If you want to work with this in openFrameworks, talk to me. 

## Stuff we are talking about

### Simple Sound Analysis

#### Pitch

Zero crossings, spectral centroid.

#### Noiseiness

Instead of spectral centroid, spectral deviation.

#### Phase

#### Amplitude

### Fourier Analysis

#### Chords

### Vowels and Phonetic Analysis

### Speech to text

Siri is pretty good at this, and the protocol has been opened and [appropriated](http://www.wired.com/gadgetlab/2011/11/siri-thermostat-hack/).

# Reading Code Together

## Messa di Voce

# Assignment

Make something awesome with one of these tools.