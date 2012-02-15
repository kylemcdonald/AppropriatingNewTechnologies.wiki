This week we're going to talk about 3d.

# Class Notes

## History

Unlike most of the other technology we'll discuss in this class, 3d scanning has had strong ties to the entertainment industry. In 1972 Ed Catmull (founder of Pixar) was already digitizing models and [making short films](http://nerdplusart.com/first-3d-rendered-film-from-1972-and-my-visit-to-pixar). 3d scanning has been used for entertainment, surveying, plastic surgery, city planning, and practically anywhere you can imagine needing more information than a 2d camera can provide. It's easier to talk about the individual techniques than to try and theorize a global arc for 3d scanning in general, so I'll just mention the recent history.

In 2008, Radiohead released the music video for [House of Cards](https://www.youtube.com/watch?v=8nTFjVm9sTQ). They even released the [data and a visualizer](http://code.google.com/creative/radiohead/) and people made a bunch of remixes. They branded it as being made "without lights or cameras", but this was just misleading marketing. Three kinds of scanning technology were involved in the shoot, and one of them, structured light, relies on cameras and projectors.

The release of the Kinect in 2010 marked the introduction of the first 3d scanner to the consumer market. It was [quickly appropriated by hackers](https://www.adafruit.com/blog/2010/11/10/we-have-a-winner-open-kinect-drivers-released-winner-will-use-3k-for-more-hacking-plus-an-additional-2k-goes-to-the-eff/) after adafruit offered a bounty. It's worth noting that before the open source solution was provided, [a separate team](http://nuigroup.com/forums/viewthread/11154/P0/) tried fundraising $10k before releasing their solution. A month later, Primesense released OpenNI, which provided skeleton tracking and a reference implementation for connecting to the Kinect. In mid 2011 Microsoft released their own SDK, and in late 2011 they tried to associate themselves with the hacker movement by launching [The Kinect Effect](http://www.xbox.com/en-US/Kinect/Kinect-Effect) campaign.

Greg has some thoughts on the relationship between Primesense and the military.

## Active Techniques

### Coordinate measurement machines

This is what Ed Catmull was using in the video above. Pixar still uses [very expensive machines](http://www.brownandsharpe.com/) for this, but you can always [build your own out of legos](http://dansdata.blogsome.com/2009/03/21/next-project-electron-microscope/).

### Optical triangulation (laser scanning)

Laser line scanning will almost always be the highest resolution data for any scenario. You can get started with the free version of [DAVID Laserscanner](http://www.david-laserscanner.com/).

Using a turntable with a laser line scanner is super popular. [Here](http://www.brucerayne.com/scanz.html) [are](http://www.volunteerlabrat.com/default.html?goto=scanner.html) [four](http://www.splinescan.co.uk/gallery.php) [examples](http://www.muellerr.ch/engineering/laserscanner/tutorial/the_tutorial.html).

If you need a line, you can always make one with a [wine glass stem](http://www.instructables.com/id/3-D-Laser-Scanner/). Or you can use a [shadow](http://www.vision.caltech.edu/bouguetj/ICCV98/) like they did at SIGGRAPH [a few years ago](http://mesh.brown.edu/byo3d/notes.html). You don't have to use a turntable, [you can move yourself](http://www.flickr.com/photos/worldreceiver/4354501479/in/photostream/).

Or you can work with [submersion](http://milkscanner.moviesandbox.net/) instead of projection. It can be [quite theatrical](http://www.vimeo.com/1190405).

### LIDAR

[flying over netherlands in a plane](http://vimeo.com/3198257) and rendering the [massive point cloud](http://graphics.tudelft.nl/%7Egerwin/media/3dtopo/Screenshot_pointcloud.png)

newer (last few years) lidar can run at high speeds, e.g., [SICK](https://www.mysick.com/eCat.aspx?go=DataSheet&Cat=Gus&At=Fa&Cult=English&ProductID=33755) scanners or the [velodyne](http://www.velodyne.com/lidar/hdlproducts/hdl64e.aspx) scanners

velodyne was used for radiohead video (outdoor scenes and party scene)
doing a lidar scan looks [something like this](http://www.visionlab.uncc.edu/images/stories/scanner_image.jpg)

can you make your own lidar scanner? maybe starting with a [laser rangefinder](http://www.amazon.com/Bosch-DLR165K-Distance-Measuring-Device/dp/B000T7LISM)?

lidar is similar to sonar + radar (light detection and ranging, sound navigation and ranging, radio detection and ranging). lidar uses pulses of light, radar uses pulses of radio-frequency light, sonar uses pulses of sounds.

### Time-of-flight infrared

[wikipedia](https://secure.wikimedia.org/wikipedia/en/wiki/Time-of-flight_camera) has a good overview

[example video](http://muonics.net/cvMovies/3D-002-openBackground.mov) is 320x240, poor fps. compare to kinect at 640x480 and 30 fps. this video comes from the [baumer tzg01](http://ftp.elvitec.fr/Baumer/MANUELS/UsersGuide_TZG.pdf)

### Structured light

some of my work: started out with [gray code subdivision](http://www.openprocessing.org/visuals/?visualID=1014), moved on to [three phase scanning](http://www.openprocessing.org/visuals/?visualID=1995). started getting [realtime results](http://vimeo.com/5605266) from the scanner. the process of scanning [looks like this](http://vimeo.com/6787055). a year before the kinect it started running [around 60](http://vimeo.com/8392566). i shot and visualized 3d data for a [broken social scene video](http://vimeo.com/13491298). i collaborated with three other artists on [the janus machine](http://vimeo.com/16197436)

the highest resolution structured light comes from debevec, regularly used in hollywood. see '[the digital emily project](http://gl.ict.usc.edu/Research/DigitalEmily/)'

maybe the lowest resolution structured light comes from [this iphone app](http://www.youtube.com/watch?v=IEZtiDrxh-E) which is actually more similar to 'shape from shading' assuming it calculates surface normals and propagates them.

you can detect edges with [multiple flashes](http://web.media.mit.edu/%7Eraskar/NprCamera/) (there is a quick explanation in this [generally mindblowing](http://videolectures.net/etvc08_raskar_cpetci/) lecture from ramesh raskar).

if you don't put any light in the scene, you might still be able to use the known lighting somehow ([shape from shading](http://www.youtube.com/watch?v=C9BBUAhxw7s)).

[At the airport](http://www.youtube.com/watch?v=1a8_YqPLVpU)

#### Kinect

The Kinect is just a structured light system, using an [infrared projector](http://www.youtube.com/watch?v=r7nRKU0nFxA).

The video that [explained what the Kinect is](http://www.youtube.com/watch?v=7QrnwoO1-8A).

Skeletonization is historically [incredibly difficult](http://www-personal.umich.edu/%7Ehamms/portfolio/motioncapture/images/compo_01.jpg). Kinect makes it [almost trivial](https://vimeo.com/17966780).

### MRI + CT Scans

These are the only ways to get genuine volumetric data. They're both expensive, and CT scans are somewhat dangerous. Maybe it's similar to what a [shark sees](https://secure.wikimedia.org/wikipedia/en/wiki/Ampullae_of_Lorenzini)? Can we [recreate that](http://vimeo.com/17459171%20kinect)?

If you extrude the human form, captured by physical separation rather than MRI/CT, through space, you get [12:31](http://www.project1231.com/).

## Passive Techniques

There are so many techniques it's hard to list all of them. Using light field cameras, you can make depth guesses. Or just [defocus](http://www.cs.columbia.edu/CAVE/projects/depth_defocus/).

### Stereo vision and Multiview stereo

Before the Kinect, the [Bubmlebee2](http://www.ptgrey.com/products/bumblebee2/bumblebee2_stereo_camera.asp) from Point Grey was your next best bet at $2k. Golan used this for [Double-Taker/Snout](http://www.flong.com/projects/snout/) and you can see it in his [debug screen](http://www.flong.com/storage/images/projects/snout_8.jpg). The Bumblebee drove a Radiohead-style [music video](http://www.uva.co.uk/work/colder#/0) in 2006, two years before Radiohead, and an [performance](http://www.uva.co.uk/work/echo-3#/0) that same year.

Stereo is interesting because there are [so many different techniques](http://vision.middlebury.edu/stereo/) for decoding the data. I think the state of the art, as of a year ago, is based on using [passive data for the highest resolution details](http://graphics.ethz.ch/publications/papers/paperBee10.php).

If you have more than two cameras, you can start reconstructing more complex geometry, at all different scales: from an [entire city](http://photosynth.net/view.aspx?cid=3a89f9b3-477b-415e-b5af-7e2808aa4e36) to a [single face](http://photosynth.net/view.aspx?cid=19483106-a1af-4e66-9dac-2615ee4427c6). Meshlab now has tools to intercept Photosynth data, which you can then export in any format you like. Photosynth is based on a tool called [Bundler](http://phototour.cs.washington.edu/bundler/) that is also used by a tool called [CMVS](http://grail.cs.washington.edu/software/cmvs/) (formerly [PMVS2](http://grail.cs.washington.edu/software/pmvs/gallery.html)) which gives some [great scans](http://www.youtube.com/watch?v=ofHFOr2nRxU).

### Structure from motion

SfM is very similar in theory to multiview stereo, but it is used in a different market: matchmoving for special effects in movies. You can run SfM in realtime with toolkits like [PTAM](http://www.youtube.com/watch?v=Y9HMn6bd-v8). [Nonrealtime SfM software](https://secure.wikimedia.org/wikipedia/en/wiki/Camera_tracking#External_links) ranges in price from [free](http://www.digilab.uni-hannover.de/docs/manual.html) to [$10k](http://www.vicon.com/boujou/).

## Output Techniques

### 3d on 2d screens

Good depth cues are hard to find. [The wiggle](http://www.well.com/%7Ejimg/stereo/stereo_list.html) is one place to look. [Depth of field](http://openendedgroup.com/index.php/artworks/upend/) is another (I've [explored this technique](http://vimeo.com/7859990)). Sometimes giving someone access to a [3d controller](http://www.3dconnexion.com/) helps for understanding the space.

### Laser cutting

Olafur Eliasson's [Housebook](http://www.origamitessellations.com/2007/05/08/laser-cut-art-book-by-olafur-eliasson/)

Jared Tarbell's [slices](http://www.flickr.com/photos/generated/1044124211/in/set-72157601083923263/) and [height maps](http://www.flickr.com/photos/generated/4679391112/).

### CNC Milling

If you want to make something really big, CNC milling large pieces of foam and stacking them is the easiest way to go.

### 3d printing and laser etching

For commercial printers, see [Shapeways](http://www.shapeways.com/), [Ponoko](http://www.ponoko.com/) and [Crystal Fox](http://www.crystal-fox.com/index.cfm/Laser_3D_Images_Crystal.htm). [Sophie Kahn](http://www.sophiekahn.net/category/sculpture) is a great reference for 3d printed work.

# Reading Code Together

There are a ton of examples for this week that demonstrate a number of different ways of visualizing 3d data. We'll walk through the examples in order. First the basics:

* CloudExample: visualize a depth image as a point cloud
* MeshExample: visualize a depth image as a mesh
* SlicesExample: visualize MRI slices as texture planes
* VoxelsExample: visualize MRI points in a voxel grid

Then the more advanced:

* CloudDOFExample: apply a depth of field effect to the point cloud
* FilmicExample: apply a number of film artifacts to the point cloud
* LightingExample: how to generate normals and add lights
* LineArtExample: more advanced toon rendering techniques

And two tools:

* KinectExportExample: export an RGB+D PNG from a Kinect
* ModelLoaderExample: load any kind of 3d file using the Assimp library

# Assignment

## Visualization

Find an interesting subject. This could mean:

1. Finding a data set online (there are [LIDAR datasets](http://kos.informatik.uni-osnabrueck.de/3Dscans/), elevation datasets, depth images, 3d models...)
2. Find something interesting to scan, and use a Kinect to scan it.
3. Use your own technique to build a mechanism for capturing 3d information.

Once you have your subject, you should do one of two things with it:

1. Render it as a still image or video, starting with one of the examples from this week, or starting with your own code.
2. Create a tool for exploring the data in an interactive way.

I'll also offer some alternatives to doing the above (talk to me first):

1. Build a DIY LIDAR scanner.
2. Get really good looking SSAO+DOF working in OF 007 with Kinect. [Akira](http://forum.openframeworks.cc/index.php?topic=5802.0) has a start.
3. Write an intuitive 3d optical flow implementation.

## Discussion and Link

I will be sending an email with a prompt, and I would like you to respond with your thoughts in a short email (less than 300 words). I would prefer you respond to the list, but you may respond directly to me if you like.

Finally, add a link to your favorite 3d scanning or Kinect project on the wiki.

## Reading

I recommend [Hands Up](http://www.flong.com/texts/essays/essay_pose/) by Golan Levin for thinking about what has been called "the cactus" or "psi" (or, as Primesense says internally, "stick em up").
