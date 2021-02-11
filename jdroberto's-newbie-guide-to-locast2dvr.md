For those not super familiar with getting apps/scripts up and running on your server, I thought I’d put together a step-by-step guide. I’m a linux novice and this guide is written for people like me with big ideas and small skills sets.

I'm doing all this on Ubuntu 20 from the command line. Anything preceded by a `$` is a command you can cut and paste into your command line interface. If at any point you get a 'permission denied' error, just add `sudo` to the beginning of the command.

### Update your system
Best practices are to have your system totally up to date. This step is optional but here's how you do it:
```
$ sudo apt update && sudo apt upgrade
```

### Make sure you have python >= 3.6, PIP3, and venv
You have to be running at least python 3.6 to make locast2dvr work 
```
$ python3 --version
```
You also need to have a thing called "pip" installed. Pip is a python package management system that simplifies installs. It is not installed by default on Ubuntu 20.
```
$ sudo apt install python3-pip
```
You can confirm the success of this install thus:
```
$ pip3 --version
```
And we’re also going to need something called `venv` which will allow us to create virtual environments for python (don’t worry, you don’t need to know what I’m talking about, just cut and paste the following)
```
$ sudo apt-get install python3-venv 
```
### Install
Next, use your new, fancy pip3 to go retrieve locast2dvr from the internet and install it on your server.
```
$ pip3 install locast2dvr
```
When I first installed locast2dvr, this was where I got lost. Turns out, the installer creates an INVISIBLE folder with a bunch of other folders inside of it. It's a bit of a challenge to find your install and make use of it. What I eventually figured out is that you’re not supposed to find it – whaaaaa?
What you’re supposed to do is teach your system to look for the script on it’s own so that you can run it from any directory. You do that by adding the install folder to your PATH file. I had never done this before and was sure it was going to be a huge hassle – turns out, not so much.
```
$ export PATH="$HOME/.local/bin:$PATH"
```
What this command does is tell your system “Hey, if I type in a command and you’re not sure what it is, go and check in my home directory and inside of `.local/bin` and see if something by that name lives there.” (spoiler alert: somewhere nested in that directory is your locast2dvr file)
Now when you type locast2dvr in, the system goes and looks for it in the `~/.local/bin` directory (and finds it – woohooo!). We can’t start locast2dvr just yet, we have a little more work to do.

### Create a configuration file
Next, we need to create a configuration file that locast2dvr can use to login to Locast and spin up the tuner/channels you want.  First, let's create a home for that configuration file. 
```
$ mkdir -p ~/.config/locast2dvr/
```
This command makes a new, hidden directory within your home directory called `.config` (the `.` makes it invisible) and, within that config directory, it creates an additional directory called `locast2dvr`.  Don’t worry, if either or both of those directories exist, nothing will be overwritten.
Now we’ll use one of Linux’s built in editors to create our configuration file. I use one called `nano` which is installed by default on Ubuntu, but there are others (like `vim`). 
```
$ sudo nano ~/.config/locast2dvr/locast2dvr.config
```
This command will open a text editor document. Put the following in the document but (obviously) replace the info that's specific to you:
```
username="PUT YOUR LOCAST USER NAME HERE"
password="PUT YOUR LOCAST PASSWORD HERE"
verbose="1"  
```
Save this file.
There are loads of other things you can do with your config file, they are well documented on github so I'm not going into them here.

### Test launch locast2dvr
We’re ready to see how we did typing all this stuff in. Remember when I told you to remember the name and location of your configuration file? Here’s where you need it:
```
$ locast2dvr --config ~/.config/locast2dvr/locast2dvr.config
```
If all is  well in the world, you should see locast2dvr spin up and you should see a bunch of text fill your screen. The goal is to see ‘INFO’ a lot and not see ‘WARNING’. If you do see a warning there’s a problem with your internet connection, or your FFMPEG install. Those things are beyond the scope of this guide (sorry!).
Assuming success, at the bottom of the scroll of text you’ll see that locast2dvr is up and working on http://127.0.0.1:6077.

### Create a service to auto-launch locast2dvr on startup
Locast2dvr has to run all the time so that it can tune channels and stream to your media center (it’s made for Plex and Emby but works great with Jellyfin and – I’m assuming – any media player that supports M3U or HDHomerun tuners) 
Right now, we need to stop locast2dvr and re-run it in the background. Hit `CTRL-C` to stop the application.
We want to make sure that Locast2DVR runs in the background without us having to manually start it. To do that, we need to create a system service. A system service launches at startup and it’s a great way to make sure your essential applications run even if you reboot, upgrade, crash, etc.   
For Locast2DVR, there are two parts to the process (don’t worry, it’s a lot of cut/paste).
During the rest of the guide, you need to know the path to your user directory inside your home directory.  If you are unsure of this, you can do the following:
```
$ cd /home
$ ls
```
This should show you a directory that’s the same as your user name.  For this guide, when you see `USERNAME` in all caps, you need to replace that with your username. 

First, we’ll create an executable file (we’ll refer to it as a "wrapper script") that we can tell the system to run on startup. To make your life easy, this file can be downloaded like so:
```
$ wget -O ~/.local/bin/locast2dvr_wrapper.sh https://raw.githubusercontent.com/wouterdebie/locast2dvr/main/tools/locast2dvr_wrapper.sh
```
Once it’s downloaded, make  it ‘executable’ like this:
```
$ chmod +x  ~/.local/bin/locast2dvr_wrapper.sh
```
When executed, this file (our wrapper script) will do the background work of getting your Locast2DVR up and running.
Now we need to tell the computer that anytime it starts up, it should execute this wrapper script.  First let’s download the template for this service:
```
$ wget -O ~/.config/systemd/locast2dvr.service https://raw.githubusercontent.com/wouterdebie/locast2dvr/main/tools/locast2dvr.service
```
Now we need to edit this template to reflect the location(s) of our wrapper and configuration files.
```
$ nano ~/.config/systemd/locast2dvr.service
```
If you followed this guide exactly, you should be able to cut and paste this line:
Replace:
```
ExecStart=/path/to/locast2dvr_wrapper.sh -c /path/to/locast2dvr/config
```
With:
```
ExecStart=/home/USERNAME/.local/bin/locast2dvr_wrapper.sh -c /home/USERNAME/.config/locast2dvr/locast2dvr.config
```
Save the file and exit the editor. 
IMPORTANT: This service file contains the locations and names of your wrapper and configuration file. If you followed this guide exactly, this file will be correct. Remember you need to have replaced USERNAME with your username throughout. If, for any reason, you chose different directories or file names - you need to change this service file to reflect your specific choices.
Now we do some system service housekeeping:
```
$ systemctl --user enable locast2dvr
$ systemctl --user daemon-reload
$ systemctl --user start locast2dvr
$ systemctl --user status locast2dvr
```
If we typed everything correctly, you will now have a working (and currently running) locast2dvr application on your server.  This service will restart anytime the computer is rebooted or starts up.

### How to use locast2dvr
Locast2DVR can be used as a vHDHR (a virtual hardware tuner) or as an M3U (playlist tuner). 
To access the vHDHR, use the address `http://127.0.0.1:6077`
For the M3U tuner, use address `http://127.0.0.1:6077/lineup.m3u`
For an XML formatted programming guide, use IP 127.0.0.1:6077/epg.xml.
There are loads of ways to customize and configure Locast2DVR. Please feel free to read more about the various options on github.
