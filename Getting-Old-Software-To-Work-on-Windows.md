I read and manually did what the install.bat file did

1. Go to "GimbalControllerInstall" folder
2. Run "install.bat"  ("$GCDIR" should be created in the same location you're currently in)
3. Copy "joystick" folder into "$GCDIR"
4. Copy "dist/lib" folder into "$GCDIR"
5. Copy "dist/GimbalController.jar" into "$GCDIR"
6. Copy "dist/quickset.png" into "$GCDIR"
7. Copy "GimbalControllerTesting/quickset.ico" into "$GCDIR"
8. Run "jre-6u17-windows-i586-s.exe" to install a 32-bit version of java so it can run the software right.
9. add the path: "GimbalControllerInstall\joystick\lib\\" (the folder that contains the jjstick.dll) to your environment 
   variables.
10. Copy "gconfig.gbin" into "$GCDIR"
11. Copy "jconfig.jbin" into "$GCDIR"
12. Connect Ethernet to laptop
13. Set your IP Address (last section 192.168.0.xx) to one number below the ipaddress printed **ON THE GIMBAL**.
    e.g gimball address is 192.168.0.36, i set my ipv4 ipaddress to 192.168.0.35 to prevent collision.
14. connect controller to computer (via wireless adapter to connect to controller) while controller on.
15. click "GimbalController.jar" that's in the "$GCDIR" folder.
16. go to "file" in upper left corner
17. add gimbal and type in the ipaddress of the gimbal. port number should be the same
18. click add, and then click test connection to ensure its connected.
19. close the "add gimbal popup" and go from there.
