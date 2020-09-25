<img align="right" width="200" height="200" src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/curaksha%20img.jpeg">

# **Computer Vision**


**Computer vision is a way in which the computer can understand the surrounding in better way using imagery that is image or video. 
Computer vision (CV) or OpenCV which is a package used by computer to understanding the image or video. Etc**

<p align="center">
  <img width="500" height="400" src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/cv.PNG">
</p>

***

# Index
1. [What is Computer Vision?](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Computer-Vision#what-is-computer-vision)
2. [How computer vision work’s?](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Computer-Vision#how-computer-vision-works)
3. [How computer vision work in Business?](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Computer-Vision#how-computer-vision-work-in-business)
4. [One of the concept in this topic is Computer vision and Convolutional neural networks](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Computer-Vision#one-of-the-concept-in-this-topic-is-computer-vision-and-convolutional-neural-networks)
5. [Computer vision with algorithm](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Computer-Vision#computer-vision-with-algorithm)
6. [Computer vision resources](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Computer-Vision#computer-vision-resources)
7. [Project](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Computer-Vision/_edit#project)
8. [References](https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/wiki/Computer-Vision/_edit#references)

***

**A story to learn some new concept between two friend's**

:sunglasses: : Hello !! :nerd_face: How are you?

:nerd_face:  : I'm fine but ....

:sunglasses: : But what?

:nerd_face:  : I'm feeling that i should start learning some new thing but i am not getting what to start?

:sunglasses: : Have u listen about **Computer Vision**?

:nerd_face:  : No, What is that?

:sunglasses: : Before i start explaining you what is computer vision i will like you should ask some question from your self like:
> > * What is ___?
> > * How we can use this?
> > * Where this thing are in use?
> > * What we need to know about this ___?
and so on.

:nerd_face:  : Ok.

:sunglasses: : Let's start. first...

# What is Computer vision?

### Definition: 
Computer vision is the process of using machines to understand and analyze imagery (both photos and videos).

Computer vision is the broad parent name for any computations involving visual content: that means images, videos, icons, and anything else with pixels involved. 

But within this parent idea, there are a few specific tasks that are core building blocks:
* In **object classification**, you train a model on a dataset of specific objects, and the model classifies new objects as belonging to one or more of your training categories.
* For **object identification**, your model will recognize a specific instance of an object: for example, parsing two faces in an image and tagging one as Tom Cruise and one as Katie Holmes.

Example: 

A classical application of computer vision is handwriting recognition for digitizing handwritten content. Outside of just recognition, other methods of analysis include:
> * Video **motion analysis** uses computer vision to estimate the velocity of objects in a video, or the camera itself.
> * In **image segmentation**, algorithms partition images into multiple sets of views.
> * **Scene reconstruction** creates a 3D model of a scene inputted through images or video 
> * In **image restoration**, noise such as blurring is removed from photos using Machine Learning based filters.

Any other application that involves understanding pixels through software can safely be labeled as computer vision.


***

# How computer vision work’s?

* In this field we have some assumes so create question and then we should go in the same way?
* Ask a question that how any algorithm works or how human brain and eye take picture.
* Same is computer vision starting from asking question 
* Since we’re not decided on how the brain and eyes process images, it’s difficult to say how well the algorithms used in production approximate our own internal mental processes.
* Machines interpret images very simply: as a series of pixels, each with their own set of color values. Consider the simplified image below, and how grayscale values are converted into a simple array of numbers:
 
<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/b%26w%20pixel.PNG">
</p>


* Assume for an image as a giant grid of different squares, or pixels (this image is a very simplified version of what looks like either Abraham Lincoln or a DE mentor).
* Each pixel in an image can be represented by a number, usually from 0 – 255. The series of numbers on the right is what software sees when you input an image. For our image, there are 12 columns and 16 rows, which means there are 192 input values for this image.
* Adding color’s make things more complicated. Computers usually read color’s as a series of 3 values [red, green, blue]/ (RGB) on that same 0 – 255 scale.
* Know we have a worst case we have total 192 place from above eg: and every single space has three assumes for color which is 192*3=576 total 
 
<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/rbg%20pixel.PNG">
</p>

* Let’s see how color are selected, consider this tree:
> * Each color value is stored in 8 bits.
> * 8 bits * 3 colors per pixel=24 bits per pixel.
> * A normal sized 1024*768 image *24 bits per pixel=almost 19M bits, or about 2.36 megabytes.
* That’s a lot of memory to require for single image, and a lot of pixels for an algorithm to iterate over.
* In this case the training a model comes in picture with meaningful accuracy: especially when you’re talking about Deep Learning **(what is deep learning?)** you’d usually need tens of thousands of images, and the more the merrier. Even if you were to use Transfer Learning **(what is a transfer learning?))** To use the insights of an already trained model, you’d still need a few thousand images to train yours on.
* With the sheer amount of computing power and storage required just to train deep learning models for computer vision, it’s not hard to understand why advances in those two fields have driven Machine Learning forward to such a degree.

***

# How computer vision work in Business?

**Computer vision is one of the areas in Machine Learning where core concepts are already being integrated into major products that we use every day.**
Google is using maps to leverage their image data and identify street names, businesses, and office buildings and so on. 
Facebook is using computer vision to identify people in photos, and do a number of things with that information. And also sales the information of the user.
### Eg:
  
<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/fb.PNG">
</p>                

Not only this companies but many other companies are using this technology for involving the company to next level. 
**Eg.** Self-driving car, medical field, recognition, and so on. There are N number of application which are using computer vision for different purpose like Facebook 3d face creator and face recognition and many by Facebook. 

Google is one of the big companies which are coming in the field of medical **Eg:** Google has been working with medical research teams to explore how deep learning can help medical workflows, and have made significant progress in terms of accuracy. To paraphrase from their research page:

**“Collaborating closely with doctors and international healthcare systems, we developed a state-of-the-art computer vision system for reading retinal fundus images for diabetic retinopathy and determined our algorithm’s performance is on par with U.S. board-certified ophthalmologists. We’ve recently published some of our research in the Journal of the American Medical Association and summarized the highlights in a blog post.”**

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/eye%20google.PNG">
</p> 
 
Snapchat filter and smart phone for facial recognition as well as in films and so on now a days computer vision is everywhere at every possible vision we can thing.

***

# One of the concept in this topic is **Computer vision and convolutional neural networks**

Much of the progress made in computer vision accuracy over the past few years is due in part to a special type of algorithm. Convolutional Neural Networks are a subset of Deep Learning with a few extra added operations, and they’ve been shown to achieve impressive accuracy on image-associated tasks.

Convolutional Neural Networks (CNNs or ConvNets) utilize the same major concepts of Neural Networks, but add in some steps before the normal architecture. These steps are focused on feature extraction, or finding the best version possible of our input that will yield the greatest level of understanding for our model. Ideally, these features will be less redundant and more informative than the original input.

The CNN uses three sorts of filters for feature extraction. For more detail and interactive diagrams, Ujjwal Karn’s walkthrough post on the topic is excellent.

### *Convolution*

During the convolution process (perhaps why it’s called a CNN) the input image pixels are modified by a filter. This is just a matrix (smaller than the original pixel matrix) that we multiply different pieces of the input image by. The output – often called a Feature Map – will usually be smaller than the original image, and theoretically be more informative.

### *ReLU*

This futuristic sounding acronym stands for Rectified Linear Unit, which is an easy function to introduce non-linearity into the feature map. All negative values are simply changed to zero, removing all black from the image. The formal function is y = max(0, x).

### *Pooling*

In pooling, the image is scanned over by a set width of pixels, and either the max, sum, or average of those pixels is taken as a representation of that portion of the image. This process further reduces the size of the feature map(s) by a factor of whatever size is pooled.

All of these operations – Convolution, ReLu, and Pooling – are often applied twice in a row before concluding the process of feature extraction. The outputs of this whole process are then passed into a neural net for classification. The final architecture looks as follows:

<p align="center">
  <img src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/cnns.PNG">
</p> 


### *If you’ve gotten lost in the details, not to worry. Just remember:*

Convolutional Neural Networks (CNNs) are a special type of Deep Learning that works really well on computer vision tasks
A lot of preprocessing work is done on the input images to make them better optimized for the fully connecgted layers of the neural net

### *And that’s it!*



***

# Computer vision with algorithm

Algorithmia makes it easy to deploy computer vision applications as scalable micro services. Our marketplace has a few algorithms to help get the job done:
* **SalNet** automatically identifies the most important parts of an image
* **Nudity Detection** detects nudity in pictures
* **Emotion Recognition** parses emotions exhibited in images
* **Deep Style** transfers next-level filters onto your image
* **Face Recognition**.
* **Image Memorability** judges how memorable an image is.

A typical workflow for your product might involve passing images from a security camera into Emotion Recognition and raising a flag if any aggressive emotions are exhibited, or using Nudity Detection to block inappropriate profile pictures on your web application.

https://algorithmia.com/blog/advanced-image-manipulation-and-data-extraction

***

# Computer vision resources

## Packages and frameworks

### OpenCV – 
**“OpenCV was designed for computational efficiency and with a strong focus on real-time applications. Adopted all around the world, OpenCV has more than 47 thousand people of user community and estimated number of downloads exceeding 14 million. Usage ranges from interactive art, to mines inspection, stitching maps on the web or through advanced robotics.”**

### SimpleCV – 
**“SimpleCV is an open source framework for building computer vision applications. With it, you get access to several high-powered computer vision libraries such as OpenCV – without having to first learn about bit depths, file formats, color spaces, buffer management, eigenvalues, or matrix versus bitmap storage.”**

### Mahotas – 
**“Mahotas is a computer vision and image processing library for Python. It includes many algorithms implemented in C++ for speed while operating in numpy arrays and with a very clean Python interface. Mahotas currently has over 100 functions for image processing and computer vision and it keeps growing.”**

### Openface –
**”OpenFace is a Python and Torch implementation of face recognition with deep neural networks and is based on the CVPR 2015 paper FaceNet: A Unified Embedding for Face Recognition and Clustering by Florian Schroff, Dmitry Kalenichenko, and James Philbin at Google. Torch allows the network to be executed on a CPU or with CUDA.”**

### Ilastik –
**“Ilastik is a simple, user-friendly tool for interactive image classification, segmentation and analysis. It is built as a modular software framework, which currently has workflows for automated (supervised) pixel- and object-level classification, automated and semi-automated object tracking, semi-automated segmentation and object counting without detection. Using it requires no experience in image processing.”**

***
# Project

:nerd_face: this is good and i understand what u said but what next?

:sunglasses: : Ok, good to know that you understand about computer vision know we are going to start project on the above topic.

:nerd_face: : What type of projects you are going to start?

**Eg:**
* Face detection
* Face recognition
* Object detection 
* Character recognition 
* Etc

Then by using this all we will create a big project.

**Example:**
 
## [One Step to Disabled Person using OpenCV](https://github.com/Aakash-Nigam/OpenCV/tree/master/One%20Step%20to%20Disabled%20Person%20using%20OpenCV)

:nerd_face: : Ok this look good but how to start in computer vision, which programming language to use, …………..

:sunglasses: : Ok wait I can help u with provide some resource 

***

# References 

1. OpenCV tutorial : https://docs.opencv.org/master/d9/df8/tutorial_root.html
2. OpenCV index page : https://docs.opencv.org/master/index.html
3. Modules : https://docs.opencv.org/master/modules.html
4. Example using C++ : https://docs.opencv.org/master/examples.html
5. OpenCV Java doc : https://docs.opencv.org/master/javadoc/index.html
6. OpenCV Python tutorial : https://docs.opencv.org/master/d6/d00/tutorial_py_root.html

***

<p align="right">
  <img width="300" height="100"src="https://github.com/Aakash-Nigam/Akash-Nigam-Knowledge-Base/blob/master/aakash%20nigam%20sign.jpeg">
</p>                
