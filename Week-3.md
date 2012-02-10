This week we're going to talk about 3d.

# Class Notes

## History

Unlike most of the other technology we'll discuss in this class, 3d scanning has had strong ties to the entertainment industry. In 1972 Ed Catmull (founder of Pixar) was already digitizing models and [making short films](http://nerdplusart.com/first-3d-rendered-film-from-1972-and-my-visit-to-pixar).

3d scanning has been used for entertainment, surveying, plastic surgery, city planning, and practically anywhere you can imagine needing more information than a 2d camera can provide.

The release of the Kinect in 2010 marked the introduction of the first 3d scanner to the consumer market. It was [quickly appropriated by hackers](https://www.adafruit.com/blog/2010/11/10/we-have-a-winner-open-kinect-drivers-released-winner-will-use-3k-for-more-hacking-plus-an-additional-2k-goes-to-the-eff/) after adafruit offered a bounty. It's worth noting that before the open source solution was provided, [a separate team](http://nuigroup.com/forums/viewthread/11154/P0/) tried fundraising $10k before releasing their solution. A month later, Primesense released OpenNI, which provided skeleton tracking and a reference implementation for connecting to the Kinect. In mid 2011 Microsoft released their own SDK, and in late 2011 they tried to associate themselves with the hacker movement by launching [The Kinect Effect](http://www.xbox.com/en-US/Kinect/Kinect-Effect) campaign.

## Techniques

## Tools

Clouds, meshes, voxels, and shaders.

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
2. Create a tool for exploring the data in an interactive way .

## Reading

