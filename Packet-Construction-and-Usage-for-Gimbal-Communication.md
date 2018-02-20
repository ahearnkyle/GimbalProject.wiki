Refer to the [Integrated Controller Protocol Manual](https://github.com/ahearnkyle/GimbalProject) for more in depth information. Also refer to the GimbalConnection.java for which this WIKI will be referring to.

The purpose of the GimbalConnection.java is mainly 3 things: Establishing a connection with a Gimbal, constructing commands to send to the Gimbal, and maintaining a back and forth communication with the Gimbal. Connecting to a Gimbal is standard socket connections with an input and output stream on the socket. Back and forth communication is done via various commands sent and received between the Gimbal and the host using the standard connection. The main focus of this class is constructing byte-arrays that consist of the appropriate hex command understood by the Gimbal and the relevant data based on that command. 

There are various methods in the class that correspond to a particular command. In the method, there is usually a hex value that corresponds to one of the valid commands to the Gimbal and some form of data that is relevant to the command.

# Example
## Remote to PTR "Move To Preset Command"
### Packet that Remote Sends
|Data|Format|Bytes|Comment|
|----|------|-----|-------|
|STX|0x02|1|Start of packet|
|Command|0x32|1|This is the command number|
|Preset|0xYY|1|Preset number to move to 0-31|
|LRC|0xYY|1|LRC checksum in this case same as preset number|
|EXT|0x03|1|End of packet|

To send this packet to the gimbal it should be made into a list of data. The easiest way to do this is to make a list    
```Python
packetArray = []
```   
  
Then call append to add everything     
```Python
packetArray.append(STX)
packetArray.append(command)
packetArray.append(self.calculateLRC(packetArray[1:2])) 
'''
gets the second item in list. Must use a slice so that it returns a list itself since 
calculateLRC expexts a list
'''
packetArray.append(ETX)
```  

This is special in the way that the only thing the LRC is calculated with is the command byte hence the slice.

When ready to send this all you have to do is call    
```Python
self.send(packetArray)
```

Then the PTR will send a packet back.    
This we will need to look into more for the bitsets

Commands of interest that should be looked into are:
0x31 - Get Status/Jog
0x40 -
0x80 - 
