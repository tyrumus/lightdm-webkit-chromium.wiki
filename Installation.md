This guide will show you how to install lightdm-webkit-chromium and set it as your login page on an Ubuntu-based system.

1) Install **lightdm** and **lightdm-webkit-greeter**
```
$ sudo apt-get install lightdm lightdm-webkit-greeter git
```
2) Point **lightdm** to the webkit-greeter
```
$ sudo nano /etc/lightdm/lightdm.conf
```
Change `greeter-session` to be:
```
greeter-session=lightdm-webkit-greeter
```
If the file doesn't exist, create it at the same directory (`/etc/lightdm/lightdm.conf`), and ensure it looks like this:
```
[SeatDefaults]
greeter-session=lightdm-webkit-greeter
```
3) Tell the system to use **lightdm**
```
$ sudo dpkg-reconfigure lightdm
```
4) Navigate to the `themes` folder
```
$ cd /usr/share/lightdm-webkit/themes/
```
5) Clone this repository there
```
$ sudo git clone https://github.com/legostax/lightdm-webkit-chromium.git
```
6) Point the greeter to this theme.  We'll use `nano`
```
$ sudo nano /etc/lightdm/lightdm-webkit-greeter.conf
```
- Replace the theme name with `lightdm-webkit-chromium`
```
webkit-theme=lightdm-webkit-chromium
```
Save and exit.

You're done!  You can now [customize it to your liking!](https://github.com/legostax/lightdm-webkit-chromium/wiki/Configuration)