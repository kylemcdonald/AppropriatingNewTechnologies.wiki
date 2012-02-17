This week we're going to talk about glitch.

# Guest [Kyle Machulis](http://www.nonpolynomial.com/about/) (Skype@11am)

Kyle is an engineer and hacker known for his pioneering [teledildonics](http://www.slashdong.org/) work, significant contributions to Second Life and other virtual environments, and for reverse engineering/liberating consumer hardware like Kinect (as [OpenKinect](https://groups.google.com/group/openkinect/)), fitbit (as [OpenYou](http://www.openyou.org/)), the Novint Falcon, and many others. He even got the electric slide [released under Creative Commons](http://www.nonpolynomial.com/projects/electric-slide-lawsuit/). He's basically as close as you can get to a modern-day Superman without the spandex. Well, maybe there's a little spandex.

# Class Notes

## Recovering

### More 3d stuff

* VBOs and GPU accelerated rendering
* Show Justin's CT software
* mapamok preview
* I forgot to show some of the best [laser cutting for 3d printing](https://secure.flickr.com/photos/junearch/5459727806/sizes/l/in/photostream/)!

### General tools

* How to use the XCode debugger
* How to use the OpenGL Shader Builder
* Informal openFrameworks vs Processing reference and architecture overview (single file example)

### Upcoming

* Comparison of aamlib and FaceTracker
* Preview of eye tracking application
* If you're interested in learning Rhino (unrelated to this class, but related to 3d from last class) check out [these tutorials](https://www.youtube.com/user/RhinoTutorial?feature=watch) and [this workshop](http://piratepad.net/rhinodorkshop).

## History

### Noise and Minimalism

[I am Sitting in a Room](http://www.ubu.com/sound/lucier.html) by Alvin Lucier (1969) allows the shape of the room to emerge from a feedback system.

[Wounded Man'Yo](http://www.medienkunstnetz.de/works/wounded-many-o-2-2000/) by Yasunao Tone (2001) and Solo for Wounded CD (1997).

### Databending

Databending is based on an important revelation: all digital data is a collection of bits (really, bytes). There is an equality between data in this sense: you can always "pretend" one type of data is another type, assuming that the format is sufficiently compressed (looks like noise) or completely uncompressed (can take any value). The name comes from circuit bending, pioneered by [Reed Ghazala](http://www.anti-theory.com/) in the 60s.	

[Nihil 01](https://secure.flickr.com/photos/null66913/2525281449/)

"Databending" is most strongly associated in my mind with the Yahoo [Databenders](http://launch.groups.yahoo.com/group/databenders/) Group, which was most active in 2001-2003.

A good hex editor (e.g., [Hex Fiend](http://ridiculousfish.com/hexfiend/)) is a almost a prerequisite for exploring this kind of glitch.

Phil Stearns has been working with circuit bent cameras and databent files for his [Year of the Glitch](http://yearoftheglitch.tumblr.com/).

### Datamoshing and Glitch Pop

[Flickr Glitch Pool](https://secure.flickr.com/groups/glitches/)

[Boyz by MIA](https://vimeo.com/1751193) by Weirdcore (2007)

[Pixel Bleed](http://rhizome.org/editorial/2009/feb/25/pixel-bleed/) overview from Rhizome (2009)

[Kanye West gets scooped](http://www.mtv.com/news/articles/1605281/kanye-west-rushes-new-video-onto-his-web-site.jhtml) covered by MTV (2009)

## Guess the Technique

[Tête](https://secure.flickr.com/photos/neewok/4938063430/)

[+oo79](https://secure.flickr.com/photos/24549154@N08/3672417934/)

[_from ######..._](https://secure.flickr.com/photos/22914155@N07/3957478896/)

[pano_glitch](https://secure.flickr.com/photos/jazamarripae/1973395449/)

[piclens distortion](https://secure.flickr.com/photos/timpaul/2693059920/)

[uglitch](http://www.uglitch.com/)

[leafy](https://secure.flickr.com/photos/stallio/5000311626/)

[20091128-103454-02526](https://secure.flickr.com/photos/fjen/4139832905/)

[forcing errors in Poser + Bryce](https://secure.flickr.com/photos/kristahoefle/5412299654/)

# Reading Code Together

## Glitch

The most puritanical glitch theorist might say that engineering a glitch is impossible, as "pure glitch" is always "unpremeditated". These examples are given as demonstrations of common causes of pure glitches. I [keep track](https://secure.flickr.com/search/?w=28622838@N00&q=glitch) of these whenever I see them.

### MemoryExample

Cory Arcangel uses this technique for [Data Diaries](http://www.turbulence.org/Works/arcangel/) (2002).

To understand what's happening here, we need to talk about memory: variables, references, and pointers.

Memory on your computer can be imagined as a sequence of bytes: `[byte 0, byte 1, byte 2... byte n]`. Each of these bytes has an address (or position) from `0` to `n`. Here are a bunch of things you can do with your memory:

`char myChar;`

1. Your operating system will allocate 1 byte of space, because a `char` takes a single byte of space. It could be anywhere in memory.
2. This byte gets "tagged" with the name `myChar`.

`int myInt;`

1. Your operating system will allocate 4 bytes of space, because an `int` takes a four bytes of space (32 bits).
2. The first byte gets tagged with the name `myInt`.

`int myIntCopy = myInt;`

1. Like above, your OS allocates 4 bytes for the `int`.
2. These 4 bytes get tagged with the name `myIntCopy`.
3. The chunk of memory that is tagged `myInt` is copied to the chunk of memory tagged `myIntCopy`.

Hopefully you should see that variables are not the memory themselves. Variables are just nicknames for the memory. A single chunk of memory can have multiple nicknames.

`int& myIntReference = myInt;`

1. This takes the chunk of memory tagged as "myInt", and adds a new tag called "myIntReference".
2. This does not allocate any new memory.

`char* myCharPointer;`

1. Your operating system allocates 4 bytes of space. This is because the memory being is going to store a pointer, and a pointer needs to be able to describe every possible address in memory. For a 32-bit system, it takes 32 bits (4 bytes) to describe every address. If we were on a 64-bit system it would take 64 bits (8 bytes) to describe every address, and our pointer would have 8 bytes allocated instead.
2. The 4 bytes are tagged with the name `myCharPointer`.

`char* myCharPointer = &myChar;`

1. For the left hand side, the same things happen as above: memory allocation, memory tagging.
2. On the right hand side, the `&` symbol is called the "reference operator". This is a way of asking `myChar`, "what is the address of the chunk of memory you're tagging?"
3. The `=` operator saves the address of `myChar` in the newly allocated pointer.

The reality is more complicated due to things like CPU emulation in virtual machines, and data execution prevention ([DEP](https://en.wikipedia.org/wiki/Data_execution_prevention)). For a computer scientist's explanation of pointers, still excluding these exceptions, see "[Pointers explained](http://nuclear.mutantstargoat.com/articles/pointers_explained.pdf)".

### UnclearedTextureExample

This is one of the most common pure glitches. To get this one running, you should try filling up your graphics card first with textures from a visually heavy application. I like testing with [Nokia WebGL Maps](http://maps3d.svc.nokia.com/webgl/) or Google Earth.

### imageCompressionExample

This example ships with openFrameworks. It's based on a discussion with the creator of [this image](https://secure.flickr.com/photos/37634994@N05/3471426989/) (who is also responsible for [this image](https://secure.flickr.com/photos/37634994@N05/3472236406/) in the same style). The takeaway message is that re-compression isn't enough, you need to escape the block structure of JPEG encoding.

This example also demonstrates shot-noise/databend-style glitch via ofBuffer.

## Glitch-alike

Glitch-alike is what happens when you pursue glitches intentionally; especially if you're interested in glitch aesthetic, but have not necessarily glitch as a process.

### RandomExample

Randomness is often featured in glitch-alike work, drawing on the older history of noise. Here is an example of generating randomness without a built in `random()` function.

### BytebeatExample

Bytebeat is a new subgenre within the demoscene that has emerged from one guy named [Viznut](http://countercomplex.blogspot.com/2011/10/algorithmic-symphonies-from-one-line-of.html) who is on a personal mission to create what he calls [computationally minimal art](http://computermusicblog.com/blog/?p=1282). It falls somewhere on the border between glitch, lo-fi, and demoscene. This example shows how to use a shader to livecode bytebeat. You don't need to understand how it works completely, but you're welcome to experiment with it.

### GenerativeCodeExample

This example is the most advanced of the bunch. It automatically generates bytebeat using the OneLiner class. Again, you don't need to understand how it works completely.

## Other

### ofxGifEncoder

Jesus Gollonet has posted an addon for exporting animated GIFs from openFrameworks called [ofxGifEncoder](https://github.com/jesusgollonet/ofxGifEncoder)

# Assignment

Pick one or more of the following:

* Find a glitch online, and stare at it until you understand it. Recreate it. The Flickr pool is a good place to look. The easiest technique to reverse would probably be Kim Asendorf's [pixel sorting](http://kimasendorf.com/sorted-aerial/) aesthetic.
* Try to remember a glitch you once saw in your own code, and recreate it. Turn it into something you prefer over what you were originally trying to create.
* Take code that works, but that you don't understand, and introduce interesting mistakes into it. See the [breakout workshop](http://www.trsp.net/teaching/gamemod/).
* How many different formats can you transcode (databend) your data between?
* Do all the reading (skimming through Moradi's thesis or Glitch Moment(um) as necessary), and write a one page blog post that contributes some new thoughts on glitch studies. Either by critiquing or synthesizing the perspectives you've soaked up from the reading, or by adding a new perspective from first principles, or incorporating other texts, or based on cultural observation.
* Take advantage of [WebGL texture leaks](http://www.contextis.com/research/blog/webgl2/) for artistic purposes.
* Write a wrapper for any format (video, image, sound, etc.) that allows you to manipulate the data on its "own terms", so instead of mindlessly moving bits around, you only tweak things in highly controlled ways. Tame the glitch.
* Create a new file format that degrades in pleasant ways. See [extrafile](http://extrafile.org/) by Kim Asendorf.
* Connect your glitches to the physical or virtual environment. Can you make data degradation part of a natural, expected process? See [temporary.cc](http://www.stfj.net/data2010/temporary.html) by Zach Gage. Can you send your data into the real world, and bring it back? See [Future Fragments](https://secure.flickr.com/photos/kylemcdonald/sets/72157608915887288/)
* Do anything with PDF. See Ben Fry's [Frankenfont](http://fathom.info/frankenfont/)

I'm not going to exclude any techniques, but if you want to use something as generic as datamoshing your work better be incredible.

## Project Link

Finally, add a link to your favorite glitch project on the wiki.

## Reading

[The Art of Noises](www.artype.de/Sammlung/pdf/russolo_noise.pdf) by the Futurist composer Luigi Russolo (1913) and the summary on [Wikipedia](https://en.wikipedia.org/wiki/The_Art_of_Noises)

[Noise](http://helios.hampshire.edu/~hacu123/papers/reynolds.html) by Simon Reynolds (1987)

[Glitch Aesthetics](http://www.oculasm.org/glitch/download/Glitch_dissertation_print_with_pics.pdf) by Iman Moradi (2004) as an undergraduate

[Vernacular of File Formats](http://www.slideshare.net/r00s/lofi-rosa-menkman-a-vernacular-of-file-formats?from=embed) by Rosa Menkman (2010)

[Glitch Studies Manifesto 2](http://dl.dropbox.com/u/17713740/Glitch%20Studies%20Manifesto%20rewrite%20for%20Video%20Vortex%202%20reader.pdf) by Rosa Menkman (2011), originally from 2010.

[The Glitch Moment(um)](http://networkcultures.org/wpmu/portal/publications/network-notebooks/no-04-the-glitch-momentum/) by Rosa Menkman (2011)