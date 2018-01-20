To manage dependencies we are going to be using pipenv. Here is the page on how to use it https://robots.thoughtbot.com/how-to-manage-your-python-projects-with-pipenv. Note when installing it my shell didn't recognize it so i had to add it to my path. 

To do this on linux run<br> <code>python -m site --user-base</code> <br>this will give you an output like<br> <code>~/.local</code><br> or <br><code>/home/USER/.local</code>.<br>All you have to do is add <br><code>/bin</code><br> to the end of that and then add it to your path. So <br> <code>export PATH=$PATH:/home/USER/.local/bin</code> <br>and then source your profile or shell rc. For me this was <br><code>source .zshrc</code>

I don't know how to do this on windows, but i found this blurb here http://docs.python-guide.org/en/latest/dev/virtualenvs/:

On Windows you can find the user base binary directory by running py -m site --user-site and replacing site-packages with Scripts. For example, this could return C:\Users\Username\AppData\Roaming\Python36\site-packages so you would need to set your PATH to include C:\Users\Username\AppData\Roaming\Python36\Scripts. You can set your user PATH permanently in the Control Panel. You may need to log out for the PATH changes to take effect.

