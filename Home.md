# Welcome to the MoRaPi wiki!

MoRaPi (***Mo***del***Ra***ilway for ***Pi***) is a set of Python3 scripts to control a model railway. The Readme file in the repository explains how the scripts can be installed, here you will find detailed information on the 3 ways you can use the scripts:

* As a [class](https://github.com/dajomas/MoRaPi/wiki/Railway-Class) from your own Python scripts (railway.py)
* Directly from the [command line](https://github.com/dajomas/MoRaPi/wiki/Command-Line) (model_train.py)
* [Interactively](https://github.com/dajomas/MoRaPi/wiki/Interactive) (model_train.py)

## Background

I started this project when I bought a [Coca-Cola Christmas Train set](https://uk.hornby.com/products/the-coca-cola-christmas-train-set-r1233m) by [Hornby](https://uk.hornby.com/) to run under the Christmas tree. But as I am a bit of a geek, I wanted to automate running the set. So I dove into the Internets and came across [The Penguin Tutor](https://www.penguintutor.com/projects/modelrailwayautomation) and his how-to on automating a Hornby train setup. So I looked at his [code](https://github.com/penguintutor/model-railway/tree/main) and used it as starting point to build a Python3 Class.

### The Class

So, I wrote the class Track. With a single instance, you can manage multiple track segments, multiple sensors (I use reed-switches and optical sensors) and points (using relays and point motors). As of this writing, each instance is connected to a single Raspberry Pi, in a future version, there will be the opportunity to connect each element to a Raspberry Pi. The class is described in detail on the [class](https://github.com/dajomas/MoRaPi/wiki/Railway-Class) page.

### The Command Line

When the class was underway I started building the command line. It got so extensive that I just split off the command line processing to its own file and the command line functionality started to grow. Right now, it looks quite complete. You can program actions, save them into a file and run that file. Head over to the [command line](https://github.com/dajomas/MoRaPi/wiki/Command-Line) page to see examples of how to use it. 

### Interactive usage

During tinkering with the command line options, I discovered the Cmd module and thought: "I need me some of that!" And guess what.... you can now manage the elements interactively. Explanation of all the commands I build in can be found on the [interactive](https://github.com/dajomas/MoRaPi/wiki/Interactive) page.


Head to the [Demo](https://github.com/dajomas/MoRaPi/wiki/Demo) page for an explantion and example of how I run my setup.