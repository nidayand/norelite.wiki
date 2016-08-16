* [Using node-red-contrib-tellstick (snippet)](#Using_node-red-contrib-tellstick)
* [Use a mix of PT2262 and ARC (e.g. Nexa) devices (snippet)](#UseamixofPT2262andARCdevices)
* [Delayed turn-off](#delayedturnoff)


***
<a name="Using_node-red-contrib-tellstick"/>Using node-red-contrib-tellstick (snippet)
----
* Simply have an "empty" tellstick-out node. I.e. don't select a device in the configuration
* Add the nrl-tellstick node and select the node to be used and wire them together with an nrl-limit node in between
![](https://cloud.githubusercontent.com/assets/2181965/17678738/b6bd6110-6338-11e6-83a0-261f290358b6.png)

The nrl-tellstick node with make the instruction for tellstick-out node and nrl-limit will make sure that you are not bursting the tellstick-out node. Nrl-limit will also, continously, check the buffer or received messages and if there is a new instruction later in the queue it will discard the first instruction.

    [{"id":"bdb1f293.5bdf7","type":"tellstick-out","z":"1f5735b2.ba0cfa","name":"","device":"","devicefriendlyname":"","method":"dim","dimlevel":0,"x":972,"y":581,"wires":[]},{"id":"e0bf45aa.adc6f8","type":"nrl-tellstick-out","z":"1f5735b2.ba0cfa","name":"kjelle","code":"4","dimmable":false,"x":559,"y":530,"wires":[["a6d53694.62e5c8"]]},{"id":"1d08d7ca.eb6868","type":"nrl-tellstick-out","z":"1f5735b2.ba0cfa","name":"test","code":"2","dimmable":false,"x":564,"y":588,"wires":[["a6d53694.62e5c8"]]},{"id":"75a09b6e.e34524","type":"nrl-tellstick-out","z":"1f5735b2.ba0cfa","name":"test2","code":"3","dimmable":true,"x":562,"y":636,"wires":[["a6d53694.62e5c8"]]},{"id":"a6d53694.62e5c8","type":"nrl-limit","z":"1f5735b2.ba0cfa","name":"","rate":"30","rateUnits":"minute","x":777,"y":584,"wires":[["bdb1f293.5bdf7"]]}]

<a name="UseamixofPT2262andARCdevices"/>Use a mix of PT2262 and ARC (e.g. Nexa) devices (snippet)
----
I ran into a scenario where I want to control both Lightning4 based devices (PT2262 encryption) and ARC based such as Nexa devices and I've found a way to do that. See the following flow as an example.
It is using node-red-contrib-rfxcom. In the example below is "Livingroom windows" simulating an PT2262 switch and "Hallway" a Nexa (arc protocol) device.

![](https://cloud.githubusercontent.com/assets/2181965/17678954/9ff7b4d4-6339-11e6-979f-72c46bf4cf7d.png)

    [{"id":"367962c2.6e339e","type":"nrl-rfxcom-out","z":"1f5735b2.ba0cfa","name":"Livingroom windows","code":"PT2262/livingroom/windows","dimmable":false,"x":1073.5,"y":295,"wires":[["a906a758.678cf"]]},{"id":"419c8733.11e29","type":"nrl-rfxcom-out","z":"1f5735b2.ba0cfa","name":"Hallway","code":"AC/0x00000001/5","dimmable":false,"x":1056,"y":365,"wires":[["a906a758.678cf"]]},{"id":"a906a758.678cf","type":"nrl-limit","z":"1f5735b2.ba0cfa","name":"","rate":"30","rateUnits":"minute","x":1293.5,"y":328,"wires":[["7360ae67.c2307"]]},{"id":"7360ae67.c2307","type":"switch","z":"1f5735b2.ba0cfa","name":"Move PT2262 messages","property":"topic","propertyType":"msg","rules":[{"t":"cont","v":"PT2262","vt":"str"},{"t":"else"}],"checkall":"true","outputs":2,"x":1515.5,"y":326,"wires":[["d4cf3a65.edd208","61154a1e.e3a254"],["291db75b.8b8688","1a50f596.dc62ba"]]},{"id":"d4cf3a65.edd208","type":"rfx-PT2262-out","z":"1f5735b2.ba0cfa","name":"","port":"799f5dde.66c374","deviceList":"79687435.15a73c","topicSource":"msg","topic":"","x":1742,"y":284,"wires":[]},{"id":"291db75b.8b8688","type":"rfx-lights-out","z":"1f5735b2.ba0cfa","name":"","port":"8ceddf15.3ec728","topicSource":"msg","topic":"","x":1739,"y":344,"wires":[]},{"id":"61154a1e.e3a254","type":"debug","z":"1f5735b2.ba0cfa","name":"","active":true,"console":"false","complete":"true","x":1698,"y":176,"wires":[]},{"id":"1a50f596.dc62ba","type":"debug","z":"1f5735b2.ba0cfa","name":"","active":true,"console":"false","complete":"true","x":1687,"y":409,"wires":[]},{"id":"799f5dde.66c374","type":"rfxtrx-port","z":"","port":"/dev/ttyUSB0"},{"id":"79687435.15a73c","type":"PT2262-device-list","z":"1f5735b2.ba0cfa","name":"config","devices":[{"device":["PT2262","livingroom","windows"],"payload":"Off","rawData":"0x14454","pulseWidth":350},{"device":["PT2262","livingroom","windows"],"payload":"On","rawData":"0x14455","pulseWidth":350}]},{"id":"8ceddf15.3ec728","type":"rfxtrx-port","z":"1f5735b2.ba0cfa","port":"/dev/ttyUSB0"}]

<a name="#delayedturnoff"/>Delayed turn off
----
To achieve an delayed turn-off statement simply use the nrl-hold node. Configure if you want to keep "On" or "Off" for a certain amount of time.
Example: When the TV is turned off I want to keep the lights on for additional 15 mins.