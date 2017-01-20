Download overview presentation
-----------
Download [norelite overview 1.5.0.pdf](https://github.com/nidayand/norelite/files/719150/norelite.overview.1.5.0.pdf)

![](https://cloud.githubusercontent.com/assets/2181965/22147688/17a29bba-df0a-11e6-9e7b-fbfba8f499c8.png)

Get started
-----------
Video tutorial

[![YouTube video](https://cloud.githubusercontent.com/assets/2181965/15688601/1521aa30-277b-11e6-8962-41457ba74e42.png)](https://www.youtube.com/watch?v=xm3Jrg72Jwg "Video Title")

The most simple flow that will turn off or on a device based on a rule is shown below:
![enter image description here](https://cloud.githubusercontent.com/assets/2181965/11564088/779f23c2-99d7-11e5-89bd-eecb46a9513b.png)

 1. Setup a set of `nrl-source` nodes that takes some input data
 2. Define a `nrl-eval` node that will evaluate some of the `nrl-source` nodes
 3. Link the `nrl-eval`to an `nrl-rfxcom` node to set the Device code and if it is dimmable
 4. Link the `nrl-rfxcom` to `nrl-limit` node to control the flow to the device node
 5. Link the `nrl-limit` node a [node-red-contrib-rfxcom](https://github.com/maxwellhadley/node-red-contrib-rfxcom) node if you are using an rfxtrx433 transceiver
 6. *Done!*
 
Note: 
- if you are a Tellstick user, use `nrl-tellstick` and the out node from [node-red-contrib-tellstick](https://www.npmjs.com/package/node-red-contrib-tellstick) 
- if you are using Z-Wave, use `nrl-zwave` with the out node from [node-red-contrib-openzwave](https://www.npmjs.com/package/node-red-contrib-openzwave)