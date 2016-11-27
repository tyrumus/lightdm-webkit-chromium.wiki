This guide will show you how to install lightdm-webkit-chromium and set it as your login page on an Ubuntu-based system.

1) Install **lightdm** and **lightdm-webkit-greeter**
```
$ sudo apt-get install lightdm lightdm-webkit-greeter git
```
2) Navigate to the `themes` folder
```
$ cd /usr/share/lightdm-webkit/themes/
```
3) Clone this repository there
```
$ sudo git clone https://github.com/legostax/lightdm-webkit-chromium.git
```
4) Point the greeter to this theme.  We'll use `nano`
```
$ sudo nano /etc/lightdm/lightdm-webkit-greeter.conf
```
- Replace the theme name with `lightdm-webkit-chromium`
```
webkit-theme=lightdm-webkit-chromium
```
Save and exit.

You're done!  You can now [customize it to your liking!](https://github.com/legostax/lightdm-webkit-chromium/wiki/Configuration)