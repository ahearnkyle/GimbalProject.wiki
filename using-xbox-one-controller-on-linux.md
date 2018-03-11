Driver for xbox controllers https://github.com/paroj/xpad. 

After installing the driver there are a couple other things that must be done. 
1. Load the kernel module with <code>sudo modprobe xpad</code>   
     a. You can also run <code>sudo echo xpad > /etc/modules-load.d/xpad.conf</code>. This is for if you are running systemd if not change the file to <code>/etc/modules</code>. This will make it so the module is loaded on boot.   
2. As super user run <code>echo 1 > /sys/module/bluetooth/parameters/disable_ertm</code>    
     a. This disables highspeed bluetooth. The pi does not use highspeed bluetooth so its not worth the time to figure out how to configure this on startup.
3. After this you can connect the controller with bluetooth just like anything else.