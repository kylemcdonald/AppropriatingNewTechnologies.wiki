This week we're going to talk about faces. This page serves both as the course notes for a class in the "[Appropriating New Technologies](https://github.com/kylemcdonald/AppropriatingNewTechnologies)"  half-semester class, and the independent "Face as Interface" workshop.

# Class Notes

## Introduction

![Face on Mars](https://upload.wikimedia.org/wikipedia/commons/3/38/Martian_face_viking.jpg)

One of the most salient objects in our day-to-day life is the human face. Faces are so important that the impairment of our face-processing ability is seen as a disorder, called [prosopagnosia](https://en.wikipedia.org/wiki/Prosopagnosia) while unconsciously seeing faces where there are none is an almost universal kind of [pareidolia](https://en.wikipedia.org/wiki/Pareidolia).

![Rods and Cones](https://upload.wikimedia.org/wikipedia/commons/thumb/1/1e/Cones_SMJ2_E.svg/287px-Cones_SMJ2_E.svg.png)

Without any effort, we maintain a massively multidimensional model that can recognize minor variations in shape and color. One theory says that [color vision evolved in apes to help us empathize](http://www.sciencedaily.com/releases/2006/03/060320221839.htm).

![Chernoff Faces](https://upload.wikimedia.org/wikipedia/commons/thumb/1/17/Chernoff_faces_for_evaluations_of_US_judges.svg/500px-Chernoff_faces_for_evaluations_of_US_judges.svg.png)

Structurally, [Chernoff faces](https://en.wikipedia.org/wiki/Chernoff_faces) use [18 dimensions](http://eagereyes.org/criticism/chernoff-faces).

![FACS](http://www.ecse.rpi.edu/~cvrl/tongy/aurecognition_files/image006.jpg)

The Facial Action Coding System (FACS) uses [46 dimensions](https://en.wikipedia.org/wiki/Facial_Action_Coding_System).

When talking about computers vision and faces, there are three major modifiers on the word "face": detection, recognition, and tracking. Each of these has a specific meaning, though they are sometimes used loosely:

![Face Detection](https://upload.wikimedia.org/wikipedia/commons/e/ef/Face_detection.jpg)

* _Detection_ is a binary classification task. That means it's only about deciding whether something is a face or not. _Detection_ means knowing the difference between a face and a non-face.

![Eigen Faces](https://upload.wikimedia.org/wikipedia/commons/6/67/Eigenfaces.png)

* _Recognition_ is about association, or naming. _Recognition_ means knowing the difference between my face and your face.

![Face tracking with ASM](https://farm3.staticflickr.com/2423/3865447501_4aef3b9ccd_o.jpg)

* _Tracking_ is about detection, and possibly recognition, over time. _Tracking_ means knowing that the face in this frame of video is the same as the face in the last frame of video.

When you start talking about properties of the face itself, you will also hear:

![Pose estimation](http://upload.wikimedia.org/wikipedia/commons/thumb/f/fa/6DOF_en.jpg/330px-6DOF_en.jpg)

* _Pose_ describes the position and orientation of the face.

![Expression estimation](http://www.eecs.qmul.ac.uk/~ioannisp/HumanMotionAnalysis/expressions.jpg)

* _Expression_ describes the gesture the face is making.

## History

> Despite the fact that other methods of identification (such as fingerprints, or iris scans) can be more accurate, face recognition has always remains a major focus of research because of its non-invasive nature and because it is people's primary method of person identification. ([Tanzeem Choudhury](http://vismod.media.mit.edu/tech-reports/TR-516/node7.html))

As early as the 1960s, computers were aiding humans with face identification. [Woodrow Bledsoe](https://www.utexas.edu/faculty/council/1998-1999/memorials/Bledsoe/bledsoe.html) was one of the original researchers. In 1959 he worked on letter recognition using photocell mosaics at Sandia Corporation. In 1964/65 he worked with Helen Chan and Charles Bisson on the first face recognition algorithms at Panoramic Research, Inc. The algorithms were based on matching image that were manually marked up, so it worked but didn't scale well. Not very much of this work was published, "because the funding was provided by an unnamed intelligence agency that did not allow much publicity". This organization is [now known to be the CIA](https://archive.org/details/firstfacialrecognitionresearch), operating through the "King-Hurley Research group" front.

In 1988/89 researchers developed techniques for automatically recognizing faces if the face was already aligned and normalized. They used techniques like principal components analysis, and neural networks for classification. In 1991 this technique was extended to face detection.

![FERET Excerpt](http://vismod.media.mit.edu/vismod/demos/facerec/Images/feret_photobook.gif)

One of the first databases to offer a baseline for comparing different algorithms was called [The Facial Recognition Technology (FERET) Database](http://www.itl.nist.gov/iad/humanid/feret/feret_master.html). It was developed from 1993-1997 and is still in use today. 

> The goal of the FERET program was to develop automatic face recognition capabilities that could be employed to assist security, intelligence, and law enforcement personnel in the performance of their duties. ... Total funding for the program was in excess of $6.5 million. ([NIST](http://www.nist.gov/itl/iad/ig/feret.cfm))

To get a better idea of what these faces look like, watch [this video](https://www.youtube.com/watch?v=xUiAOWAmIls) that shows the result of some code run on the database.

Face recognition became especially controversial in 2001:

> The technology first captured the public’s attention from the media reaction to a trial implementation at the January 2001 Super Bowl, which captured surveillance images and compared them to a database of digital mugshots. ([US Government Subcommittee on Biometrics](www.biometrics.gov/Documents/facerec.pdf))

![Face Finder from Visage](http://www.policemag.com/_Images/articles/PO1002facial-5-2.jpg)

![Visionics Face DB](http://www.policemag.com/_Images/articles/PO1002facial-6-2.jpg)

Wired has a [good article](http://www.wired.com/politics/law/news/2001/02/41571) with some thoughts on whether it was constitutional, and relating some of the fears at the time.

> "We do not believe that the public understands or accepts that they will be subjected to a computerized police lineup as a condition of admission." (American Civil Liberties Union)

One of the developers of the system downplayed the privacy issues:

> It's not automatically adding people to the database. It's simply matching faces in field-of-view against known criminals, or in the case of access control, employees who have access. So no one's privacy is at stake, except for the privacy of criminals and intruders. ([Frances Zelazney](http://articles.cnn.com/2001-07-17/tech/face.time.idg_1_facial-recognition-biometrics-market-physical-access-control/2?_s=PM:TECH))

A more complete technical overview of the system used at the Super Bowl is available from [Security Solutions](http://securitysolutions.com/mag/security_looking_faces_super/). Due to complaints and false positives, the system was not used in 2002. Instead, the Super Bowl was designated a [National Special Security Event](https://en.wikipedia.org/wiki/National_Security_Special_Event), for which the Secret Service provides security, frequently employing snipers and other unusual force.

The city of Tampa, where the 2001 Super Bowl was held, [spent $8 million in federal grants](http://www.tampabay.com/news/publicsafety/crime/article1019492.ece) to improve the system and now has officers regularly using it at traffic stops. While there were no arrests at the Super Bowl, the system has since aided in more than 500 arrests. In late 2001 the ACLU released an amazing anti-surveillance opinion piece called [Your Face Is Not a Bar Code: Arguments Against Automatic Face Recognition in Public Places](http://polaris.gseis.ucla.edu/pagre/bar-code.html), but in 2008, they changed their opinion:

> If it has a high success rate, then maybe it is an effective tool. (Bruce Howie, chair of the legal panel for the Pinellas chapter of the American Civil Liberties Union)

Since 2006, using the right kind of data, some algorithms have been able to [uniquely identify identical twins](http://forensicpsych.umwblogs.org/research/criminal-justice/face-recognition-software/).

Today, the combination of face detection with publicly available social network information can [correctly predict your Facebook profile and the first five digits of your SSN](http://www.heinz.cmu.edu/~acquisti/face-recognition-study-FAQ/#Q1.4) for a third of the public, in under three seconds:

> Our study is less about face recognition and more about privacy concerns raised by the convergence of various technologies. There is no obvious answer and solution to the privacy concerns raised by widely available face recognition and identified (or identifiable) facial images. Google's Eric Schmidt observed that, in the future, young individuals may be entitled to change their names to disown youthful improprieties. It is much harder, however, to change someone's face.

Reading [more of this research](https://www.blackhat.com/docs/webcast/acquisti-face-BH-Webinar-2012-out.pdf) there's a Catch-22: the reason they can do this kind of matching is because there's a ton of data online, but in the future it will take more time to match people because there will be too much data online. As an aside, it's worth noting that that this research is partially funded by the U.S. Army Research Office.

As of early 2014, the FBI has been assembling a [database of faces totaling 52 million photos](https://www.eff.org/deeplinks/2014/04/fbi-plans-have-52-million-photos-its-ngi-face-recognition-database-next-year). 1 million of those photos come from unidentified sources. While the NSA intercepts "millions of images per day" and at least 55,000 of those are suitable for facial recognition according to [documents leaked by Snowden](http://www.nytimes.com/2014/06/01/us/nsa-collecting-millions-of-faces-from-web-images.html?_r=0), which would put the NSA's independent collection in a similar order of magnitude to the FBI's.

This kind of research started dispersing into pop culture around 2012 with games like [Watch Dogs](https://www.youtube.com/watch?v=xU7WGAJPRRw).

## Science of the Face

In the early 1960s, Paul Ekman set out to discover whether facial expressions for communicating emotions are universal or cultural. He travelled the world with photographs of distinct faces, even traveling to remote locations, and found that they were interpreted consistently.

In the late 1960s, he continued his research with Wallace Friesen, and they spent a huge amount of time making faces at each other, unpacking the different muscles and labeling their combinations. This system is called the Facial Action Coding System (FACS). They discovered an interesting side effect:

> "What we discovered is that that expression alone is sufficient to create marked changes in the autonomic nervous system. When this first occurred, we were stunned. We weren't expecting this at all. And it happened to both of us. We felt terrible . What we were generating was sadness, anguish. And when I lower my brows, which is four, and raise the upper eyelid, which is five, and narrow the eyelids, which is seven, and press the lips together, which is twenty-four, I' m generating anger. My heartbeat will go up ten to twelve beats. My hands will get hot. As I do it, I can't disconnect from the system. It's very unpleasant, very unpleasant." (Paul Ekman in[The Naked Face](http://www.gladwell.com/2002/2002_08_05_a_face.htm))

Some of the expressions described by FACS occur for very short bursts of time like 1/15th or 1/25th of a second. These are called [microexpressions](https://en.wikipedia.org/wiki/Microexpression). There are apocryphal stories, and some scientific studies, about "[truth wizards](https://en.wikipedia.org/wiki/Wizards_Project)"; a 1 in 1000 trait that allows people to identify these microexpressions and make insightful judgements about whether someone is lying.

Ken Perlin has a [great example](http://mrl.nyu.edu/~perlin/facedemo/) of a randomized FACS system. I've done some experiments with [randomized, unshaded FACS systems](http://www.openprocessing.org/visuals/?visualID=2062) and using [FFT bins to determine the action unit weights](http://www.openprocessing.org/visuals/?visualID=2067).

If an expression changes very slowly, we have difficulty keeping track of the change. This is called [change blindness to gradual face changes](http://srsc.ulb.ac.be/axcwww/papers/pdf/06-PB.pdf).

If we maintain an expression for too long because our environment requires it, we can start to have emotional trauma. This is a documented problem in the service industry in Japan and Korea where employees are expected to constantly maintain smiles, creating a disorder called [smile mask syndrome](http://en.wikipedia.org/wiki/Smile_mask_syndrome).

![Daito](http://www.blogcdn.com/japanese.engadget.com/media/2008/10/smile.jpg)

Daito Manabe is obsessed with the idea of expression transfer, and has spent a lot of time sensing and actuating expressions. He is best know for his work [Electric Stimulus to Face -test3](https://www.youtube.com/watch?v=YxdlYFCp5Ic). He has also created multiple videos where he controls multiple faces in unison, either through video editing ([electric stimulus to face -test4](https://www.youtube.com/watch?v=pLAma-lrJRM&t=73s)) or with simultaneous control ([copy my facial expression into my friends' -test 0](https://www.youtube.com/watch?v=VtRVvBSbonk)).

![Artifacial](http://www.artifacial.org/assets/images/freedom_of_facial_expression_now_300.jpg)

The [Artifacial](http://artifacial.org) project by Dutch artist Arthur Elsenaar started in the 90s (performed as early as [1995](https://vimeo.com/27551354)) is an extensive artistic research into the externally controlled human face as a site for artistic expression. Some of Elsenaar's work draws on traditional formal structure such as [phasing](https://vimeo.com/28058103). For more insight, see [Electric Body Manipulation as Performance Art: A Historical Perspective](http://artifacial.org/electric_performance_art).

Consider expression transfer in the context of our natural [empathic response to pain](http://www.livescience.com/1628-study-people-literally-feel-pain.html).

In April 2014 researchers at UCSD demonstrated a system that was [85% accurate at discerning "genuine pain" from "fake pain"](http://well.blogs.nytimes.com/2014/04/28/reading-pain-in-a-human-face/) in facial expressions. Humans can only guess [slightly above chance](http://www.cell.com/current-biology/abstract/S0960-9822(14)00147-X?cc=y?cc=y).

## Averaging, Normalization, and Comparison of Faces

![Jason Salavon](http://salavon.com/site_media/cache/58/f7/58f7e16d397231c46adfcdb10220208e.jpg)

Though artists like [Jason Salavon](http://salavon.com/work/Class/grid/4/) have made entire careers out of averaging images, there is still plenty to explore. [The face of tomorrow](http://www.faceoftomorrow.com/) approaches face averaging with international perspective. Luke DuBois normalizes multiple faces over time: with [Britney](https://www.youtube.com/watch?v=6QbN8bn3Vno) he only uses images of the pop icon, in [Play](https://www.youtube.com/watch?v=VzFA11pQIIo) only the faces of Playboy centerfold models, and in [A more perfect union](https://www.youtube.com/watch?v=FWq4lk9JYBM&t=1m15s) he uses online dating profiles. All of Luke's faces are manually aligned using custom software where he defines the eye positions. Picasa's [Face movies](https://www.youtube.com/watch?v=fLQtssJDMMc) create a similar effect automatically.

![Mark and Emily](http://farm8.staticflickr.com/7028/6423583109_418cc0176b.jpg)

If you have just two eye positions, you can normalize or do a basic average of multiple faces. If you have an entire mesh you can explore more advanced topics like [face substitution](http://vimeo.com/29348533), [face morphing, and caricatures](http://gmeyer3.projects.cs.illinois.edu/cs498dwh/proj4/). Keith Lafuente has an excellent face substitution project called [Mark and Emily](http://cargocollective.com/KeithLafuente/Mark-Emily) that deals with sexual identity and cultural norms, and the relationship between identity and technology.

And keep in mind, you don't have to warp peoples faces using a computer. You can always [ask them to pose](http://face2faceproject.com/).

## Smiling

[The Machine Perception Toolbox (MPT)](http://mplab.ucsd.edu/grants/project1/free-software/mptwebsite/introduction.html) is a computer vision toolkit from UCSD. One of the unofficial releases supported smile detection, but there was no documentation. Theo Watson studied the structure of MPT and got an example compiling, eventually creating two wrappers (ofxSmile and ofxBlink) that used the undocumented features. From this wrapper came [Autosmiley](http://fffff.at/auto-smiley/), then I collaborated with Theo on [Happy Things](http://kylemcdonald.net/happythings/?mode=each).

![Cheese](http://www.jmcolberg.com/weblog/archives/ChristianMoeller.jpg)

In 2003, the researchers behind MPT worked with Christian Moeller on "[Cheese](http://www.christian-moeller.com/display.php?project_id=36)", one of the best commentaries on computational face analysis yet.

Computationally distinguishing a [genuine smile](https://en.wikipedia.org/wiki/Duchenne_smile) from a fake one is not trivial. But there is a [new technique](https://www.youtube.com/watch?feature=player_embedded&v=MYmgCQjgXQU) that uses video instead of images to figure it out.

## Haar Detection (or Viola-Jones Detection)

Haar object detection is the de facto standard for realtime face detection. The technique was developed in 2001 by Paul Viola and Michael Jones, so it is most properly called "[Viola-Jones Detection](https://en.wikipedia.org/wiki/Viola%E2%80%93Jones_object_detection_framework)", but because it uses "Haar-like features" it is often just called "Haar detection". Indeed, the OpenCV implementation is named `cvHaarDetectObjects()` or `CascadeClassifier::detectMultiScale()`. Haar detection is relevant because it takes advantage of two techniques. One is called [integral images](https://en.wikipedia.org/wiki/Integral_image), which speed up the feature evaluation. The other is called [AdaBoost](https://en.wikipedia.org/wiki/Adaboost), which reduces the number of features that need to be tested.

![Viola Jones](http://farm8.staticflickr.com/7205/6884354620_49503b7c3a_z.jpg)

One of the best demonstrations of how Haar detection works comes from a former ITP student, Adam Harvey: [OpenCV Face Detection: Visualized](http://vimeo.com/12774628). The video demonstrates how a decision tree containing thresholded classifiers can be evaluated at different scales on an image to detect an object. There's an [interview with Adam](http://makematics.com/research/viola-jones/) where he describes how it works. Adam made this for a great project called [CV Dazzle](http://cvdazzle.com/) that explores techniques for fooling this algorithm with makeup. You can also avoid face recognition by [keeping your head tilted](https://vimeo.com/41861212).

The object that is detected depends solely on the decision tree, and this decision tree is generated by training against a collection of positive and negative examples. This means that Haar detection can be used for any two dimensional object in a scale and translation invariant way. Haar detection cannot handle significant rotation in any axis, or skew, or significant color variations. The video [HP computers are racist](https://www.youtube.com/watch?v=t4DT3tQqgRM) popularized the fact that Haar detection is not robust against significant color variation. Sometimes [setting thresholds](http://s3-ec.buzzfed.com/static/imagebuzz/terminal01/2011/1/13/14/camera-face-recognition-for-asians-2247-1294947505-31.jpg) properly is important too.

The process of generating a decision tree from examples is based on first creating a list of features, then evaluating those features on the different images. A feature might be something like "an image where the left is more white, and the right is more black". When you check this feature on the image, you get a single value that tells you how well the feature matches the image. You do this for all the negative examples (non-faces), and let's say you get a bunch of low numbers. Then you do it for all the positive (faces) examples and you get a bunch of high numbers. That means that when this feature returns a higher value, it's more likely to be a face.

You repeat this process for all the different features (there are thousands of them, at different sizes and positions) and you build a bunch of thresholds that help you decide whether something is a face or non-face based just on the feature values. Then, instead of evaluating all of the features whenever you want to search an image, you evaluate them in a tree-like fashion: first testing the features that are the best indicators of whether something is a face, then the ones that are less discriminatory but still give you a hint.

## Active Appearance Models

Haar detection will only tell you if and where a face is present, and how large it is. It doesn't know anything about orientation, the outline, or the expression.

![ASM](http://www.maths.lth.se/matematiklth/personal/calle/figs/shape_model_data_example.png)

[Active Shape Models](https://en.wikipedia.org/wiki/Active_shape_model) (ASM) are an advanced detection technique that tries to fit a shape to an object. It uses external information (like Haar detection) to make an initial guess, and then iteratively refines the guess. The iterative process involves two steps:

1. A "[procrustes alignment](https://en.wikipedia.org/wiki/Procrustes_analysis)" step where each point is moved slightly to a better location in image space. This might be based on looking for strong edges or other features.
2. A model adjustment step, where the new positions of all the points are used to make a better guess about the global properties of the shape like scale, position, and orientation.

![AAM](https://www.cs.cmu.edu/~ftorre/Fernando%20De%20la%20Torre_files/research_files/image025.gif)

ASM is extended by [Active Appearance Models](https://en.wikipedia.org/wiki/Active_appearance_model) (AAM), which uses all the features of ASM but also takes into account the texture within the shape (the "appearance"). During the iterative refinement step, AAM will check the current texture against the trained texture, and use that to refine its guess.

With ASM and AAM, it is possible to recover not just the position and scale of a face, but the entire pose and expression.

The original ASM implementation was written in 1995 for [Matlab](http://www.mathworks.com/matlabcentral/fileexchange/26706-active-shape-model-asm-and-active-appearance-model-aam), and AAM was [introduced by the same authors in 1998](http://www.cs.cmu.edu/~efros/courses/AP06/Papers/cootes-eccv-98.pdf).  The authors have also posted [explanations of the techniques](http://www.isbe.man.ac.uk/~bim//Models/index.html) as well as [software](http://www.isbe.man.ac.uk/~bim/software/am_tools_doc/index.html) for "research/non-commercial" use.

A number of different ASM and AAM implementations exist. Two significant open source contributions are [aamlib](https://code.google.com/p/aamlib-opencv/) (poor accuracy) and [Stasm](http://www.milbo.users.sonic.net/stasm/index.html) (not quite realtime). A leading commercial implementation is FaceAPI by [Seeing Machines](http://www.seeingmachines.com/), which for some time offered a free non-commercial version, presumably to compete with the other available open source software.

But in my opinion, the current de facto standard in the arts for advanced face tracking is Jason Saragih's [FaceTracker](http://web.mac.com/jsaragih/FaceTracker/FaceTracker.html) library, which is a beautiful implementation of ASM using OpenCV 2.0, trained on the CMU [MultiPIE](http://www.multipie.org/) database. The best reference for understanding how it works in detail is his most recent article on face tracking, [Deformable Model Fitting by Regularized Landmark Mean-Shift](http://www.springerlink.com/content/n6vn3r6178181260/). Jason wrote FaceTracker to fill a gap in available ASM implementations:

> ...those directly working on face alignment and tracking often find implementing an algorithm from published work to be a daunting task, not least because baseline code against which performance claims can be assessed does not exist. As such, the goal of FaceTracker is to provide source code and pre-trained models that can be used out-of-the-box... ([Jason Saragih](http://web.mac.com/jsaragih/FaceTracker/FaceTracker.html))

![Pareidolia](http://farm8.staticflickr.com/7024/6691020489_c3cebbe9fe.jpg)
![The Holy Toaster](https://farm1.static.flickr.com/250/456124655_30491edce5.jpg)

Both Haar detection and AAM can be "fooled" by non-faces in similar ways to humans. Greg Borenstein has a good study of FaceTracker-based [pareidolia](http://urbanhonking.com/ideasfordozens/2012/01/14/machine-pareidolia-hello-little-fella-meets-facetracker/) (satirized by Dan Paluska with [The Holy Toaster](http://plainfront.com/theholytoaster/)), while [Ghosts in the Machine](http://people.ucalgary.ca/~einbrain/new/text/ghosts_in_the_machine.html) explores the concept with Haar cascades searching through noise for faces.

# Updates (2017)

Since originally preparing this document in 2012, there have been some big changes in face analysis.

In 2014 Facebook introduced [DeepFace](https://research.fb.com/publications/deepface-closing-the-gap-to-human-level-performance-in-face-verification/) which they described as "Closing the Gap to Human-Level Performance in Face Verification". DeepFace was trained on [Labeled Faces in the Wild](http://vis-www.cs.umass.edu/lfw/) (LFW), a 2007 collection of 13,000 images of 1,680 people, used for face recognition and verification. Verification is slightly different than recognition: while recognition is about identifying who is in a photo, verification is about asking whether two photos are the same person or not. DeepFace is one of the first in a new generation of recognition techniques based primarily on deep learning (neural networks). DeepFace achieves 97% accuracy on the LFW benchmark.

Also in 2014, Davis King released a realtime [open source face landmark detector](http://blog.dlib.net/2014/08/real-time-face-pose-estimation.html) as part of [dlib](http://dlib.net/). Unlike Jason Saragih's FaceTracker, dlib's landmark detector works on a frame-by-frame basis meaning that there can be some jitter or inconsistency over time when tracking faces in video.

In 2015 a new large-scale face recognition dataset was released called [CelebA](http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html) containing 10k identities across 200k images, with a variety of binary annotations (glasses, hat, blond, facial hair, etc.) This has been used by researchers for training generative models of faces using a variational autoencoders (VAEs) or generative adversarial networks (GANs), including the work of Tom White with "[facegrid](http://projects.drib.net/facegrid)".

In 2016 a number of companies started offering face recognition and analysis APIs.

* [Face++ Cognitive Services](https://www.faceplusplus.com/)
* [Kairos Face Recognition](https://www.kairos.com/face-recognition-api)
* [Microsoft Face API](https://azure.microsoft.com/en-us/services/cognitive-services/face/)
* [Sighthound Cloud](https://www.sighthound.com/products/cloud)
* [IBM Watson Visual Recognition](https://visual-recognition-demo.mybluemix.net/)

In 2017 Davis King released [code and a trained model for face recognition and verification](http://blog.dlib.net/2017/02/high-quality-face-recognition-with-deep.html) that is competitive with Facebook's DeepFace as part of [dlib](http://dlib.net/). dlib achieves 99% accuracy on the LFW benchmark. With dlib it's possible to do face detection, landmark detection, and recognition in one package, making a variety of applications incredibly straightforward. Here is an example of [finding the person who looks most or least like the others in a photo](https://github.com/kylemcdonald/ml-examples/blob/master/workshop/faces/Face%20Detection%2C%20Tracking%2C%20and%20Recognition.ipynb).

# Reading Code Together

If you're following along as part of a "Face as Interface" workshop, we're going to use [FaceOSC](https://github.com/kylemcdonald/ofxFaceTracker/downloads) and use the [FaceOSC Processing sketches](https://github.com/kylemcdonald/FaceOSC-Templates) to get us started.

Otherwise, if you're following as part of "[Appropriating New Technologies](https://github.com/kylemcdonald/AppropriatingNewTechnologies)" we're going to focus on openFrameworks apps: the best place to get started with face detection in OF is the `opencvHaarFinderExample` that ships with the OF release. We'll take a quick look at this and talk about how it's set up.

FaceTracker is released with a command-line tool, as is commonly done with research-grade computer vision apps. We'll look at this and spend some time talking about how it turned into ofxFaceTracker.

Once we understand Haar detection and FaceTracker, we can look at FaceSubstitution and image cloning.

# Assignment

First, pick your technique. From least to most difficult:

* ofxCvHaarFinder
* [FaceOSC](https://github.com/kylemcdonald/ofxFaceTracker/downloads) and the [FaceOSC-Receiver](https://github.com/danomatika/FaceOSC-Templates/tree/master/openframeworks/FaceOSCReceiver) from Dan Wilcox.
* [ofxFaceTracker](https://github.com/kylemcdonald/ofxFaceTracker): if you want to work with ofxFaceTracker, you need to contact Jason Saragih immediately for the FaceTracker source, and download [ofxCv](https://github.com/kylemcdonald/ofxCv) as well.
* [Eigenfaces](https://en.wikipedia.org/wiki/Eigenfaces) have been used since the 80s, but are still important for recognition. No wrapper is currently available for openFrameworks, but there is a lot of example code available for [OpenCv](http://opencv.willowgarage.com/wiki/FaceRecognition).

Second pick one or more of the following:

* Create a system that amplifies facial gestures. What gesture do you think is most interesting, or most ignored?
* Create an [inverse surveillance](https://en.wikipedia.org/wiki/Sousveillance#Inverse_surveillance) or [personal surveillance](https://en.wikipedia.org/wiki/Sousveillance#Personal_sousveillance) system.
* Use facial information to create a single image or video that represents a group of people. It can't be an average face or a Picasa-style "face movie".
* Create a "mirror" that gives people a novel understanding of their own face, or challenges their sense of identity. You may create this in an installation format, or for your own personal reflection.

Third:

* Post the source code for your project in your branch on GitHub.
* Post a documentation (description, video, image, etc.) wherever you like.
* Post a link to the source and documentation under [[Week-2-assignment-documentation]]

Finally, you should find your favorite example of a face-based media art piece (interactive or not) and add it to the list on [the wiki](https://github.com/kylemcdonald/AppropriatingNewTechnologies/wiki/Faces-in-Media-Art).

## Reading

[Computer Vision for Artists and Designers: Pedagogic Tools and Techniques for Novice Programmers](http://www.flong.com/texts/essays/essay_cvad/) is a slightly dated but excellent essay from Golan Levin. It's a quick read, and to understand face tracking in context you need to understand computer vision.

Pages Section 14.1 up to and including 14.2 (approximately 28 pages) of Szeliski's "[Computer Vision: Algorithms and Applications](http://szeliski.org/Book/)". This is a brief summary of the things we discussed in class. It's incredibly dense and scientific/mathematical. Don't worry about understanding everything, just get a feeling for how scientists talk about these topics.