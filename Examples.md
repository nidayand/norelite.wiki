* [Using node-red-contrib-tellstick](#Using_node-red-contrib-tellstick)


***
<a name="Using_node-red-contrib-tellstick"/>Using node-red-contrib-tellstick
----
* Simply have an "empty" tellstick-out node. I.e. don't select a device in the configuration
* Add the nrl-tellstick node and select the node to be used and wire them together with an nrl-limit node in between
![](https://cloud.githubusercontent.com/assets/2181965/17678738/b6bd6110-6338-11e6-83a0-261f290358b6.png)

The nrl-tellstick node with make the instruction for tellstick-out node and nrl-limit will make sure that you are not bursting the tellstick-out node. Nrl-limit will also, continously, check the buffer or received messages and if there is a new instruction later in the queue it will discard the first instruction.