This week we're going to talk about 3d.

# Class Notes

## History

Unlike most of the other technology we'll discuss in this class, 3d scanning has had strong ties to the entertainment industry. In 1972 Ed Catmull (founder of Pixar) was already digitizing models and [making short films](http://nerdplusart.com/first-3d-rendered-film-from-1972-and-my-visit-to-pixar). 3d scanning has been used for entertainment, surveying, plastic surgery, city planning, and practically anywhere you can imagine needing more information than a 2d camera can provide. It's easier to talk about the individual techniques than to try and theorize a global arc for 3d scanning in general, so I'll just mention the recent history.

In 2008, Radiohead released the music video for [House of Cards](https://www.youtube.com/watch?v=8nTFjVm9sTQ). They even released the [data and a visualizer](http://www.youtube.com/group/houseofcards) and people made a bunch of remixes. They branded it as being made "without lights or cameras", but this was just misleading marketing. Three kinds of scanning technology were involved in the shoot, and one of them, structured light, relies on cameras and projectors.

The release of the Kinect in 2010 marked the introduction of the first 3d scanner to the consumer market. It was [quickly appropriated by hackers](https://www.adafruit.com/blog/2010/11/10/we-have-a-winner-open-kinect-drivers-released-winner-will-use-3k-for-more-hacking-plus-an-additional-2k-goes-to-the-eff/) after adafruit offered a bounty. It's worth noting that before the open source solution was provided, [a separate team](http://nuigroup.com/forums/viewthread/11154/P0/) tried fundraising $10k before releasing their solution. A month later, Primesense released OpenNI, which provided skeleton tracking and a reference implementation for connecting to the Kinect. In mid 2011 Microsoft released their own SDK, and in late 2011 they tried to associate themselves with the hacker movement by launching [The Kinect Effect](http://www.xbox.com/en-US/Kinect/Kinect-Effect) campaign.

## Active Techniques

### Time-of-flight infrared

### LIDAR

### Structured light

#### Kinect

### Coordinate measurement machines

### Optical triangulation (laser scanning)

### MRI + CT Scans

## Passive Techniques

There are so many techniques it's hard to list all of them. Using light field cameras, you can make depth guesses. Or just [defocus](http://www.cs.columbia.edu/CAVE/projects/depth_defocus/).

### Stereo vision and Multiview stereo

Before the Kinect, the [Bubmlebee2](http://www.ptgrey.com/products/bumblebee2/bumblebee2_stereo_camera.asp) from Point Grey was your next best bet at $2k. Golan used this for [Double-Taker/Snout](http://www.flong.com/projects/snout/) and you can see it in his [debug screen](http://www.flong.com/storage/images/projects/snout_8.jpg). The Bumblebee drove a Radiohead-style [music video](http://www.uva.co.uk/work/colder#/0) in 2006, two years before Radiohead, and an [performance](http://www.uva.co.uk/work/echo-3#/0) that same year.

Stereo is interesting because there are [so many different techniques](http://vision.middlebury.edu/stereo/) for decoding the data. I think the state of the art, as of a year ago, is based on using [passive data for the highest resolution details](http://graphics.ethz.ch/publications/papers/paperBee10.php).

If you have more than two cameras, you can start reconstructing more complex geometry, at all different scales: from an [entire city](http://photosynth.net/view.aspx?cid=3a89f9b3-477b-415e-b5af-7e2808aa4e36) to a [single face](http://photosynth.net/view.aspx?cid=19483106-a1af-4e66-9dac-2615ee4427c6). Meshlab now has tools to intercept Photosynth data, which you can then export in any format you like. Photosynth is based on a tool called [Bundler](http://phototour.cs.washington.edu/bundler/) that is also used by a tool called [CMVS](http://grail.cs.washington.edu/software/cmvs/) (formerly [PMVS2](http://grail.cs.washington.edu/software/pmvs/gallery.html)) which gives some [great scans](http://www.youtube.com/watch?v=ofHFOr2nRxU).

### Structure from motion

## Output Techniques

### 3d on 2d screens

Good depth cues are hard to find. [The wiggle](http://www.well.com/%7Ejimg/stereo/stereo_list.html) is one place to look. [Depth of field](http://openendedgroup.com/index.php/artworks/upend/) is another (I've [explored this technique](http://vimeo.com/7859990)). Sometimes giving someone access to a [3d controller](http://www.3dconnexion.com/) helps for understanding the space.

### Laser cutting

Olafur Eliasson's [Housebook](http://www.origamitessellations.com/2007/05/08/laser-cut-art-book-by-olafur-eliasson/)

Jared Tarbell's [slices](http://www.flickr.com/photos/generated/1044124211/in/set-72157601083923263/) and [height maps](http://www.flickr.com/photos/generated/4679391112/).

### CNC Milling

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

If you were working for Microsoft, what would you have done differently when the first hacks started coming out? What would you do differently now?

Find an interesting subject. This could mean:

1. Finding a data set online (there are [LIDAR datasets](http://kos.informatik.uni-osnabrueck.de/3Dscans/), elevation datasets, depth images, 3d models...)
2. Find something interesting to scan, and use a Kinect to scan it.
3. Use your own technique to build a mechanism for capturing 3d information.

Once you have your subject, you should do one of two things with it:

1. Render it as a still image or video, starting with one of the examples from this week, or starting with your own code.
2. Create a tool for exploring the data in an interactive way.

Finally, add a link to your favorite 3d scanning or Kinect project on the wiki.

## Reading

