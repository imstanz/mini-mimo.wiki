**mini-i2p-mimo_3.0 ~  
_translation: "Minimal + peer2peer = Made-It-My-Own"._**

mini-i2p-mimo, is built with your privacy and anonymity considered, by way of installing  software that helps us accomplish that, as much as possible - while surfing the web.  
The pre-installed i2p router, is that kind of software.

### Quote from the ‘geti2p.net’ website:
> “What does I2P do for you?  
> The I2P network provides strong privacy protections for communication over the Internet.  
> Many activities that would risk your privacy on the public Internet can be conducted anonymously inside I2P.“  
> Please visit: “http://geti2p.net/en/about/intro”, to learn more about i2p and using the installed packages!

**Installed mini-i2p-mimo Packages of interest:**  
Slim: A "desktop-independent graphical login manager" for X11.  
Openbox: A stand-alone window manager.  
Dynamic Right-click Menu (with or without icons)  
tint2: Lightweight taskbar.  
Spacefm: file manager.  
Geany: A fast and lightweight IDE.  
Yad: A tool for creating graphical dialogs from shell scripts.  

Palemoon: Web browser.  
Tor and Tor Web browser: Anonymizing overlay network for TCP  
OnionShare: Share files over Tor Hidden Services, anonymously and securely.  
i2p-router: Invisible Internet Project ( I2P ) - anonymous network.  
i2p-router _pre-installed plugins_: jIRCii ~ MuWire ~ orchid.  
Refractainstaller-gui: A tool to install a running live-CD to hard drive.  
Refractasnapshot-base: A tool to create a live-CD from the running system.  
Gparted, Bleachbit, qterminal, and a few "Standard System Utilities".

### Upgrade OnionShare version from: 1.3.2-1, to 2.2-1

In order to use OnionShare's new features, an upgrade is necessary.  
I have built the `onionshare_2.2-1_all.deb` package, on my mini-mimo, which  
has successfully upgraded all my other releases.  
* Grab the `onionshare_2.2-1_all.deb` package, from one of my download locations.  

I use terminal commands requiring "sudo", privileges.  
`sudo apt install python3-stdeb python3-stem python3-sha3 --no-install-recommends`  
_That brings in approximately 140-ish MB's._  

* Now install the 2.2-1 deb package:  
`sudo apt install ./onionshare_2.2-1_all.deb`

* To confirm that all packages needed, are installed, with up-to-date versions, run:  
`sudo apt install python3-pyqt5 python3-all dh-python python3-flask python3-crypto python3-socks python3-flask-httpauth python3-distutils`  

The right-click menu launcher should now be updated opening this new 2.2-1 version!  
Post any issues here, or send a email.  

**Download locations:**  
*  miyoisomix.i2p (accessible only thru the i2p network)
*  Using [OnionShare:](https://github.com/micahflee/onionshare/wiki) To share the iso, from my published:  
[".onion' web-page"](http://we3o2t4kusvbvjbhrkx6e54j3o3vi7clcunw6vdc5hm2y2mqhfz3kuid.onion/),
using your [Tor Browser](https://www.torproject.org/)!
*  pcloud: [Link to both the iso & shasum](https://my.pcloud.com/publink/show?code=kZz8v5kZytadEcShXBbN4v5bpYtoOJJamngX)