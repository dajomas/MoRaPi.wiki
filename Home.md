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

## My setup

### The Parts
#### Set
* [Coca-Cola Christmas Train set](https://uk.hornby.com/products/the-coca-cola-christmas-train-set-r1233m)
#### Rolling stock
* [Coca-Cola, 0-4-0T Steam Engine](https://uk.hornby.com/products/coca-cola-0-4-0t-steam-engine-r3955)
* [Lowmac with Coca-Cola Bottle](https://uk.hornby.com/products/lowmac-coca-cola-bottle-r60170)
* [Tank Wagon, Coca-Cola®](https://uk.hornby.com/products/tank-wagon-coca-cola-r6933)
* [Christmas Tree Carrier](https://uk.hornby.com/products/christmas-tree-carrier-r60083)
#### Tracks and accessoiries
* 2x [Extension Pack E](https://uk.hornby.com/products/extension-pack-e-r8225)
* 2x [R600 Straight Track x 4 BLISTER PK](https://uk.hornby.com/products/r600-straight-track-x-4-blister-pk-ht8300)
* 1x [Left Hand Point](https://uk.hornby.com/products/left-hand-point-r8072)
* 2x [Surface Mounted Point Motor](https://uk.hornby.com/products/surface-mounted-point-motor-r8243)
* 2x [Power Connecting Clip](https://uk.hornby.com/products/power-connecting-clip-r602)
* [Insulated Fishplates (Pack 12)](https://uk.hornby.com/products/insulated-fishplates-pack-12-r920)
#### Automation
* Raspberry Pi 4
* [Motorshield for Raspberry Pi](https://shop.sb-components.co.uk/products/motorshield-for-raspberry-pi)
* [4-Channel 5V Relay module](https://www.kiwi-electronics.com/nl/4-kanaals-5v-relais-module-1330)
* T-Breakout for Raspberry Pi
* 400-point Breadboard
* 2x 2.1mm DC barrel jack
* 2x reed-switch (Had to tack a magnet to the bottom of the locomotives for reed-switches to work)
* 2x IR sensor (just for testing, reed-switches work just as well)
### 3D printed parts
* track shoe to hold the reed
* track shoe to guide cables
* base for RPi and Breadboard

### The layout
The base track running around the Christmas tree is the loop from the set powered by the first driver from the MotorShield, expanded with some straight track pieces. One of the straight track pieces is replaced with the (Right Hand) point from Expansion Pack E with the rest of Expansion Pack E added to the secondary track, insulated, so that this piece is managed by the second driver from the MotorShield. Another straight is replaced by the Left Hand Point and everything, except the point, from the second Expansion Pack E is attached to this Left Hand Point. Also insulated and connected to the third driver on the MotorShield.

Both points are operated via the Point Motors, connected to the Relay module. (each connected separately of course).

I also added a couple of sensors to know where on the track the trains are, in order to switch points, switch track segments and accelerate/decelerate trains.

Head to the Demo page for an explantion and example of how I run my setup.