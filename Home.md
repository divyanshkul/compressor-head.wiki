# Introduction

We all haven through situations when we want to compress an image to a certain specific size before downloading it (without loosing quality of course!) but often feel lazy to go through the hassle of first downloading software, installing it and then compress images through it, still being unsure of whether the compressed image without come out to be good or not, and most often then not, the compressed images comes out to be like this:

![Not what compressor head does.jpg :P](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSzyQW42Un6W8EKmGm3WEXKKOLU4EI8T_nntYRGJ37HxLH57L30)

of course, we **DON'T** want that. So, for us that was a loss of internet data, machine resources and most importantly, **our precious time.** 

Therefore, to solve this problem, we the **Jboss Community** have made  **COMPRESSOR HEAD** as an aim to make it your owny destination for compressing images, according to your desires. ;)

# What is Compressor Head?

So, by now, we hope that you would have been interested as to why to get into and use our compression platform. So now, let's talk about 

### What exactly is compressor head?

Compressor head is a web based application that you can use for compressing or scaling an image before downloading it. It is built on Python and is hosted on the Google App Engine. (This is the secret recipe what makes the compression almost instantaneous) 


### Why compressor head? Why not so many other compression platforms available online?


Compressor head is desirable for most users because: 

* **Speed**: Running on the Google App Engine, the image conversion is nearly instantaneous. The usage of the memcache library also speeds up the conversion process if the same image has been retrieved previously.

* **Methodology**: Compressor Head compresses images to the desired resolution before passing these images back to the user to download. This saves data as well as storage resources.

* **Easy of Use**: Just input the desired image url, along with the height and width on to our standard url and you are done. Refer [Usage](https://github.com/divyanshkul/compressor-head#usage) for detailed instructions of the same. 

_________________________________________________________________________________________________________________________
