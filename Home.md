> If you have any suggestions, feel free to contact me or create an [issue](https://github.com/Alphamineron/mlinitiative/issues) and share your thoughts

![Image saying Introduction to Machine Learning](https://community-cdn-digitalocean-com.global.ssl.fastly.net/assets/tutorials/images/large/introduction-to-machine-learning_social.png?1510178550)

## Machine Learning Maths!
[How to learn Maths fast...](https://www.youtube.com/watch?v=YzfdL58virc)
* ### Linear Algebra:
    * [**Visual**: Essence of Linear Algebra (3Blue1Brown)](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
        * Good for getting a visual understanding of Linear Algebra but doesn't contain the usual maths that you'd expect.
* ### Calculus:
    * [**Visual**: Essence of Calculus (3Blue1Brown)](https://www.youtube.com/watch?v=WUvTyaaNkzM&list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)
        * Good for getting a visual understanding of Calculus, and just like above, it doesn't give any usual stuff you'd expect.

## Modelling Intelligence in Computers
* [Short Introduction to the Field (Recommended Read)](https://skymind.ai/wiki/ai-vs-machine-learning-vs-deep-learning)
* [Digital Ocean's Introduction of Machine Learning](https://www.digitalocean.com/community/tutorials/an-introduction-to-machine-learning)
* [Get Familiar with Machine Learning Concepts](https://skymind.ai/wiki/neural-network)
* [Reference for some ML/DL Tuning Concepts](https://skymind.ai/wiki/neural-network-tuning)
* [**Visual**: How Machines Learn (CGP Grey)](https://www.youtube.com/watch?v=R9OHn5ZF4Uo)
* [**Visual**: How Machines *Really* Learn (CGP Grey)](https://www.youtube.com/watch?v=wvWpdrfoEv0)

---

## Setup Your System
### Terminal
* [UNIX Tutorial for Beginners](http://www.ee.surrey.ac.uk/Teaching/Unix/)

### Text-Editor / IDE / JupyterNotebooks
IDEs and Texteditors are quite different products and I'd personally recommend using a text-editor like Atom, or VSCode for working on your system or even JupyterNotebooks if you prefer working through the browser itself.
Explore these things and chose whatever you feel most comfortable with but don't waste more than 2-3hrs on deciding which one to use and don't waste a lot more of time setting up all the extensions and themes to customize the editor to your choice just yet, unless you are stupid like me. **Get started right now, do all that along the way.**

### Anaconda
It is an environment manager tool for python. What do I mean by that? <br>
Well, you'll do many projects with python. Each project has its own requirements, a specific set of libraries to be used in that project. Conda helps us create a separate environment for each project. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **For eg** - one of your projects needs python 3.7 but other one needs version 3.6, so if you make separate virtual conda environments for each of your projects you can choose exactly which libraries and versions to install and they will be installed only for that particular environment. <br>
Download the Python3.x version from [Anaconda's Official Website](https://www.anaconda.com/distribution/)...
* Refer to this [cheat sheet](https://docs.conda.io/projects/conda/en/4.6.0/_downloads/52a95608c49671267e40c689e0bc00ca/conda-cheatsheet.pdf) if you're looking for a conda command. Otherwise, do a thorough google search, that always works out.

`$ conda create -n first_project` - Create a new environment named first_project

`$ conda activate first_project` - Activate the environment

> Now, any python program you run through the terminal will use the libraries installed in the environment (first_project) and any modules you install from the web will also be installed in that environment and not in your Operating System's Python Installment, which as you might guess, you should avoid messing with.

---

## Python 3.x

The best way I found to learn python was to simply try to build something, It can very well be a simple bookmark storing application. This is helpful if you're already aware of basic programming concepts such as OOP, functions, loops, DataStructures, etc...
* [A Byte of Python](https://python.swaroopch.com/) (Recommended)
<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; An amazing **free** online book for getting started with Python or to brush up your skills if you're already good with Python.
* [Quick Python + Numpy Intro - Stanford CS231n](http://cs231n.github.io/python-numpy-tutorial/) (Recommended)
* [Comprehensive Resource for Python](https://lectures.quantecon.org/py/) (Recommended)
<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Brilliant **free** resource for getting started with Python in regards to Data Science and Economics!
* [The Hitchhiker’s Guide to Python!](https://docs.python-guide.org/) (Recommended)
<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Another amazing **free** online book (available in physical copy) for both novice and expert Python developers, unlike other resources, this focuses mostly on **practical knowledge** which is important for serious Python Programmers to know!
* [DataQuest: Numpy tutorial](https://www.dataquest.io/blog/numpy-tutorial-python/)
* [RealPython.com - Detailed Articles, mostly free](https://realpython.com/)
* [YT Channel: Python Programmer](https://www.youtube.com/user/consumerchampion) (Recommended)
* [YT Channel: Corey Schafer](https://www.youtube.com/user/schafer5)
* [YT: 10 Python Tips and Tricks For Writing Better Code](https://youtu.be/C-gEQdGVXbk)
<br>

* [How To Code in Python3 - TUTORIAL SERIES](https://www.digitalocean.com/community/tutorial_series/how-to-code-in-python-3)
<br> [**<sup>[pdf]</sup>**](https://assets.digitalocean.com/books/python/how-to-code-in-python.pdf) 
* [Machine Learning Projects: Python — A DigitalOcean eBook](https://www.digitalocean.com/community/tutorials/machine-learning-projects-python-a-digitalocean-ebook)
<br> [**<sup>[pdf]</sup>**](https://assets.digitalocean.com/books/python/how-to-code-in-python.pdf)
[**<sup>[epub]</sup>**](https://do.co/py-ml-book-epub)
[**<sup>[mobi]</sup>**](https://do.co/py-ml-book-mobi)


## Machine Learning
* [Stanford's CS231n Course](http://cs231n.github.io/)
    * It provides quite an in-depth introduction to some common ML concepts that serve as a good gradual learning path for reaching Neural Networks and CNNs, although I'd recommend that you follow whichever topic that interests you right now rather than following the conventional route, it's a bit frustrating and harder than usual but it's worth it, I'd say.<br> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **Note:** This resource works well when you don't worship it as the only thing that you'd use to learn ML - Combine it with other stuff and Don't hesitate to search from medium articles or other sources for possible alternative explanations of the mentioned concepts.
<br> [**<sup>[Video Lectures Available]</sup>**](https://www.youtube.com/watch?v=vT1JzLTH4G4&list=PLC1qU-LWwrF64f4QKQT-Vg5Wr4qEE1Zxk)
* [Andrew Ng's ML Course (Do at least till Week3)](https://www.coursera.org/learn/machine-learning)
<br> [**<sup>Python Implementation for Aid</sup>**](https://github.com/kaleko/CourseraML)
<br><sup>(Only use as a last resort! Solve problems yourself, ask for help don't directly jump to the solutions...)</sup>


## Neural Networks
* [**In-Depth**: Neural Networks](http://neuralnetworksanddeeplearning.com/chap1.html)
    * Recommended for a good understanding of the underlying origin & working of Neural Networks
* [**Visual**: Neural Networks (3Blue1Brown)](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)

* ### Back-Propagation
    * [Brief Introduction](https://skymind.ai/wiki/backpropagation)
        * Good for getting a grasp of the concept behind backpropagation in brief.
    * [**In-Depth**: How the backpropagation algorithm works](http://neuralnetworksanddeeplearning.com/chap2.html)
        * For getting an in-depth understanding of BackPropagation Algorithm and Implementing your own in Python.

## Convolutional Neural Networks
* [**Visual**: Introduction To CNNs](https://www.youtube.com/watch?v=FmpDIaiMIeA)
* [Coding a CNN in 5mins](https://towardsdatascience.com/build-your-own-convolution-neural-network-in-5-mins-4217c2cf964f)
    * Useful to get an initial idea of a simple implementation of CNN. You can use it to get an idea, but don't expect to understand everything in the code, you'll get familiar with Keras & Tensorflow over time.
* ### **Visual**: Working of CNNs
    * [Visualization #1](https://www.youtube.com/watch?v=f0t-OCG79-U)
* [Cool Tool to Visualize Your own Neural Network Model](https://github.com/lutzroeder/Netron)


## Autonomous Cars
* [Short Wiki for the science behind Autonomous Cars](https://skymind.ai/wiki/autonomous-vehicle)

<sup>|</sup> <sub><sup>*The Content is strictly for educational purposes. This GitHub repository is not meant to indicate/imply/claim any right on any of the content accessible by any of the links. Any content promoted by this repository does not belong to or is owned by me, Ankur Singh.
If you own any resource/media used and wish for it to be taken down, create an issue - I'll remove it.*</sup></sub>