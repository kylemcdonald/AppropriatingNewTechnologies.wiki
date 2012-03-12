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

There is a huge genre of work that is just about transcoding, though the motivations of the artists are usually placed elsewhere. See Campbell's [Formula for Computer Art](http://www.jimcampbell.tv/portfolio/miscellaneous_references/) (2001). Steganography is the act of hiding data while you're doing this kind of transcoding. Bar codes and QR codes are related in that they are a sort of hidden message simply because they are not human-readable. ([Pictures of People Scanning QR Codes](http://picturesofpeoplescanningqrcodes.tumblr.com/), [WTFQRCODES](http://wtfqrcodes.com/))

#### Multitouch

Multitouch has a long history, but it rose to prominence with [Jeff Han's demos](http://cs.nyu.edu/~jhan/ftirtouch/) in 2006, with the demo video that inspired a million demo videos (especially around [nuigroup](http://nuigroup.com/)). Now it's built into our trackpads, and on OSX you can access the data with sub-millimeter precision at 125Hz starting with [MTDeviceCreateDefault](http://www.steike.com/code/multitouch/). If you want to work with this in openFrameworks, talk to me. 

## Stuff we are talking about

### Simple Sound Analysis

Here we'll consider analysis of a sound that is primarily sinusoidal (like a whistle, or a soft flute).

#### Intro

Sound is a buffer of samples, just like pixels in an image.

* Instead of RGB, we have LR (or more, or less).
* Instead of 8 bit values from 0 to 255, we have floats from -1 to +1 (though they're often 16-bit integers on the sound card).
* Instead of a 2D space we have a 1D space (though even images are stored in a 1D array).

#### Pitch Detection

A simple technique for detecting pitch is based on counting zero crossings of the signal. You can do a lot with this, here's [Zach playing Mario](https://vimeo.com/11956359). You can take it a step further by looking at the distance between the zero crossings.

#### Phase

Phase can be determined by looking at the offset in time of the zero crossings while doing pitch detection. Phase offsets are one of the first clues for detecting the movement in space of a source emitting a constant signal. This is related to (but not quite the same as) the way [gunfire locator systems](https://en.wikipedia.org/wiki/Gunfire_locator#Acoustic), like [Ears](https://www.youtube.com/watch?v=AD3i_oBxmmM), work.

#### Amplitude

Amplitude (or volume) can be determined by looking at the [distance between peaks](https://en.wikipedia.org/wiki/Amplitude#Peak-to-peak_amplitude) in the signal. Another common metric for amplitude is called [root mean square](https://en.wikipedia.org/wiki/Root_mean_square) (RMS) amplitude, which is calculated by squaring all the samples in a signal, averaging these, and taking the square root. Neither of these techniques correspond exactly to [perceived loudness](https://en.wikipedia.org/wiki/Loudness), which is a little more complicated due to psychoacoustics.

### Fourier Analysis

Fourier analysis is about taking a chunk of time from a signal and looking at it in frequency space. This is a really important idea: that signals can be converted to and from frequency space.

* [Metastasis](https://www.youtube.com/watch?v=SZazYFchLRI) and [Mycenae Alpha](https://www.youtube.com/watch?v=yztoaNakKok) by Xenakis
* [Equation](https://www.youtube.com/watch?v=M9xMuPWAZW8) by Aphex Twin
* [MetaSynth](http://www.uisoftware.com/MetaSynth/index.php) is one of the most popular tools for working with sound this way.
* [SonART](https://ccrma.stanford.edu/~woony/software/sonart/)
* [AudioPaint](http://www.nicolasfournel.com/audiopaint.htm)
* [Ohm Pie](http://www.ohmpie.com/imageencode/) using [Sonic Visualizer](http://www.sonicvisualiser.org/)
* [The Voice](http://www.seeingwithsound.com/adfailure2.shtml) seeing system
* [Speaking Piano](https://www.youtube.com/watch?v=muCPjK4nGY4) by Peter Ablinger

An important thing to note about all these examples: we hear sounds as evenly spaced in logarithmic frequency space, but Fourier analysis happens in linear frequency space. This means you get less apparent frequency resolution at the lower end, and more at the upper end. There are other techniques that attempts to reconcile this, but you're always making a tradeoff between time resolution and frequency resolution.

#### Advanced Pitch Detection

Looking for the pitch of a sound corresponds (usually) to finding the dominant peak in the frequency domain. Detecting chords is a matter of accounting for multiple peaks (but also ignoring overtones). We can also take a weighted average of all the frequencies to get the spectral centroid.

#### Noiseiness

Instead of the centroid, you can compute the spectral deviation. This will give you an idea of how "pitch-like" a sound is versus how "noisy" it is.

### Beat detection

#### Peak timing

If you can detect the percussive sounds from a signal, and then figure out how much time is between them, you can create a basic beat detector. This works in some exceptional cases.

#### Autocorrelation

Autocorrelation is a little more robust. It's based on multiplying a time-shifted version of a signal against itself, and summing the result. If the value is large, then the signal is "in time" with itself at that offset. If the value is small, the signal is "out of time" with itself. You can do this at multiple time offsets and look for the largest value to find the peak. Sometimes it makes more sense to try autocorrelation on the amplitude rather than the signal directly.

#### FFT based techniques

See [ofxBeatTracking](https://github.com/zenwerk/ofxBeatTracking) and [BeatDetectionAlgorithms.pdf](http://www.flipcode.com/misc/BeatDetectionAlgorithms.pdf) for more advanced techniques.

### Vowels and Phonetic Analysis

#### Vowels

Vowels can be detected continuously based on tracking [formant](https://en.wikipedia.org/wiki/Formant) peaks. Formants are the resonances that make vowels identifiable. Most vowels can be distinguished by tracking two formants (_f1_ and _f2_). Because the formants are based on resonance, the formant frequency is the same regardless of the pitch of the voice (_f0_).

### Speech recognition

Speech to text/speech recognition is very difficult. The details are way beyond the kind of explanation I give above, because it has a lot to do with prediction and building models about what sounds and words follow other sounds and words. If you've ever listened to someone in a noisy room for 5 seconds, not understanding what they're saying, and then the last word of the sentence brings everything together, you understand why speech to text is a difficult and interconnected problem.

Some of the best services are currently maintained privately and only accessible via web services. The [Google Speech API](http://mikepultz.com/2011/03/accessing-google-speech-api-chrome-11/) is a good example, and it's been wrapped for openFrameworks by [ofxGSTT](https://github.com/fx-lange/ofxGSTT) (Linux only). OSX has some built in speech recognition at the OS level, and that's been wrapped into [ofxSpeech](https://github.com/latrokles/ofxSpeech). It needs a little love to get it running again. The idea with OSX speech recognition is that it's much easier to detect what someone is saying when there are only a few options, so you initialize it with a database of words.

There is some work getting [Sphinx](http://cmusphinx.sourceforge.net/wiki/download/) from CMU to [work with openFrameworks](http://forum.openframeworks.cc/index.php/topic,488.0.html), including the addon [ofxAsr](http://forum.openframeworks.cc/index.php/topic,4202.0.html).

Siri is pretty good at recognition, and the protocol has been opened and [appropriated](http://www.wired.com/gadgetlab/2011/11/siri-thermostat-hack/). Speaking of Siri and the voice, it's [worth mentioning](http://www.guardian.co.uk/lifeandstyle/the-womens-blog-with-jane-martinson/2011/oct/21/siri-apple-prejudice-behind-digital-voices) that UK Siri uses a male voice while the US Siri uses a female one.

Speech recognition has recently been a very [military-funded](https://en.wikipedia.org/wiki/Speech_recognition#Military) technology.

### A few more things

What is going on with [ofxOnlineTimeWarp](https://github.com/Venetian/ofxOnlineTimeWarp)?

# Reading Code Together

## ofxFft examples

We're going to dig through the examples inside ofxFft and figure out what's going on.

## Messa di Voce

Messa di Voce is an early 2000s piece by Zach Lieberman and Golan Levin (tmema). I got a copy of the source from Golan, and we're going to dig into the sound processing and look around a little bit.

In Messa, Golan put together a hacky formant detector based on an audio stream at 22050Hz samplerate, with a 256 sample buffer size. This was followed by an FFT, which yields 128 bins at 86Hz bandwidth each up to 11kHz. Bins 4 through 124 are considered for formant detection (344Hz - 10kHz). The FFT data is averaged over time by lerping with an amount of .5 from frame to frame. The averaged data is smoothed with three passes of a 5-element gaussian kernel and peaks are detected from the positive zero crossings of the derivative. Some very open vowels like "aw" and "ah" have formats that are as similar as 100 Hz, which is below the ability of this filter to detect. A final step involved testing for the "stability" of the peaks over time, and rejecting unstable peaks.

# Closing Assignment

This week there is no assignment specific to what we've discussed in class. The goal between now and the last class is to finish a single project that you're excited to share with the entire class. This could be something new, or it could be an improvement of a previous assignment for this class.

To clarify: you do not necessarily need to make something completely new for your final project, you could simply take a previous assignment further. You should be ready to talk about your project for 5-10 minutes.

If you would like to develop something with the ideas I've discussed in class, but are having trouble getting started, let's talk and work out some examples.