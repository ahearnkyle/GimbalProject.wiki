Refer to the [Integrated Controller Protocol Manual](https://github.com/ahearnkyle/GimbalProject) for more in depth information. Also refer to the GimbalConnection.java for which this WIKI will be referring to.

The purpose of the GimbalConnection.java is mainly 3 things: Establishing a connection with a Gimbal, constructing commands to send to the Gimbal, and maintaining a back and forth communication with the Gimbal. Connecting to a Gimbal is standard socket connections with an input and output stream on the socket. Back and forth communication is done via various commands sent and received between the Gimbal and the host using the standard connection. The main focus of this class is constructing byte-arrays that consist of the appropriate hex command understood by the Gimbal and the relevant data based on that command. 

There are various methods in the class that correspond to a particular command. In the method, there is usually a hex value that corresponds to one of the valid commands to the Gimbal and some form of data that is relevant to the command.


