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
The base track running around the Christmas tree is the loop from the set powered by the first driver from the MotorShield, expanded with some straight track pieces. One of the straight track pieces is replaced with the (Right Hand) point from Expansion Pack E with the rest of Expansion Pack E added to the secondary track, insulated, so that this piece is managed by the second driver from the MotorShield. Another straight is replaced by the Left Hand Point and everything from the second Expansion Pack E, except the point, is attached to this Left Hand Point. Also insulated and connected to the third driver on the MotorShield.

Both points are operated via the Point Motors, connected to the Relay module. (each connected separately of course).

I also added a couple of sensors to know where on the track the trains are, in order to switch points, switch track segments and accelerate/decelerate trains.
