Preparing a raspberry with dietpi as roon endpoint with hifiberry-digi soundcard including roon extension manager with local extension repository (and Chromium webbrowser for [Roon's web display](https://kb.roonlabs.com/Displays#Web_Display)).

## Dietpi 
1. [Installation](https://dietpi.com/phpbb/viewtopic.php?f=8&t=9#p9)
1.  DietPi-Config
    1.  Display Options
        1. Change Resolution
            1. c4-fkms-v3d : OpenGL | 1920 x 1080
        1.  GPU/RAM Memory Split
            1. Gaming : 256 MB GPU | 768 MB RAM 
        1.  Overscan : [On]
        1.  Overscan Compensation [L:-25] [R:-25] [T:-40] [B:-40]
    1.  Audio Options
        1.  Soundcard
            1.  hifiberry-digi
        1.  [PSU noise reduction](https://dietpi.com/phpbb/viewtopic.php?t=1337) : [Enabled]
    1.  Perfomance Options
        1.  Change CPU Governor : powersave
    1.  Language/Regional Options
        1.  Locale
            1.  de_DE.UTF-8
        1.  Timezone
            1.  Europe
              1. 1.  Berlin
    1.  Security Options
        1.  Change Root Password
        1.  Change Host Name
1.  Reboot
1.  DietPi-Software
      1.  Software Optimized
          1.  Media Systems
              1.  Roon Bridge
                  1.  Enable Device in Roon-Settings
              1.  Roon Extension Manager
    1.  SSH-Server
        1.  Dropbear → OpenSSH

### Local Repos

Since v0.7.0 of [roon-extension-manager](https://github.com/TheAppgineer/roon-extension-manager) it’s possible to create local repositories for extensions which are not in the official repository.

Here is an example:

1. Login as root
    1.  `mkdir ~/.RoonExtensions/lib/repos`
    1.  `cd ~/.RoonExtensions/lib/repos`
    1.  `touch package.json`
    1.  `touch repository.json`
    1.  `nano package.json`


```javascript
{
    "name": "local-roon-extension-repository",
    "version": "0.1.0",
    "description": "Local Repository of Roon Extensions not provided by the roon-extension-repository",
    "author": "FloriB",
    "repository": {
        "url": ""
    }
}
```
    1.  `nano repository.json`


```javascript
[{
    "display_name": "Web / Connectivity",
    "extensions": [{
        "author": "marcelveldt",
        "display_name": "Api Proxy",
        "description": "Restfull api proxy to Roon JS API",
        "repository": {
            "type": "git",
            "url": "https://github.com/marcelveldt/roon-extension-api-proxy.git"
        }
    }],
    "repository": { "url": "" }
},
{
    "display_name": "Device Control",
    "extensions": [{
        "author": "Benjamin Bellamy",
        "display_name": "CEC Controller",
        "description": "Roon CEC Controller Extension",
        "repository": {
            "type": "git",
            "url": "https://github.com/benjaminbellamy/roon-cec-controller-extension.git"
        }
    }],
    "repository": { "url": "" }
}]
```
## Installing CEC-Controller
As you can see above, I have already added the [roon-cec-controller-extension](https://github.com/benjaminbellamy/roon-cec-controller-extension) to the repo of the roon-extension-manager. With this extension, I am able to control roon via the remote control of my TV, but only when the TV is on. If the extension is enabled I can no longer control my TV.

`sudo apt-get install cec-utils`

I just had to install the extension via roon-extension-manager and it worked.

## Further adjustments
`nano /DietPi/config.txt`

```python
# Do not switch to HDMI on boot
hdmi_ignore_cec_init=1
```

## Installing chromium
1.  DietPi-Software
      1.  Software Optimized
          1.  Chromium

A lot of packages will be installed.

1.  Dietpi-Config
      1. AutoStart Options
          1. Browser Kiosk
              1. Chromium - Dedicated use, without desktop
                  1. Please enter a homepage URL to start with Chromium
                      1. http://ip_of_your_raspberry:9100/display/

In `/var/lib/dietpi/dietpi-software/installed/chromium-autostart.sh` you can add or edit serveral options for chromium.

```bash
#!/bin/bash
#Autostart run script for Kiosk mode, based on @AYapejian https://github.com/Fourdee/DietPi/issues/1737#issue-318697621
# - Please see /root/.chromium-browser.init (and /etc/chromium.d/custom_flags) for additional egl/gl init options

# Command line switches https://peter.sh/experiments/chromium-command-line-switches/
#       --test-type gets rid of some of the chromium warnings that you may or may not care about in kiosk on a LAN
#   --pull-to-refresh=1
#   --ash-host-window-bounds="400,300"

# - Resolution to use for kiosk mode, should ideally match current system resolution
RES_X=$(grep -m1 '^[[:blank:]]*SOFTWARE_CHROMIUM_RES_X=' /DietPi/dietpi.txt | sed 's/^[^=]*=//')
RES_Y=$(grep -m1 '^[[:blank:]]*SOFTWARE_CHROMIUM_RES_Y=' /DietPi/dietpi.txt | sed 's/^[^=]*=//')

CHROMIUM_OPTS="--kiosk --test-type --window-size=$RES_X,$RES_Y --start-fullscreen --start-maximized --window-position=0,0"
# - If you want tablet mode, uncomment the next line.
#CHROMIUM_OPTS+=' --force-tablet-mode --tablet-ui'

# - Add URL for first run:
URL=$(grep -m1 '^[[:blank:]]*SOFTWARE_CHROMIUM_AUTOSTART_URL=' /DietPi/dietpi.txt | sed 's/^[^=]*=//')
#CHROMIUM_OPTS+=" --homepage $URL"

# Prevent showing "restore pages"
CHROMIUM_OPTS+=" --homepage --app=$URL"

#Find absolute filepath location of Chromium binary.
FP_CHROMIUM=$(which chromium)
if [[ ! $FP_CHROMIUM ]]; then

        # - Assume RPi
        FP_CHROMIUM="$(which chromium-browser)"

fi

xinit $FP_CHROMIUM $CHROMIUM_OPTS
```

## Links
* [Installation of roon-extension-manager on DietPi](https://github.com/TheAppgineer/roon-extension-manager/wiki/Installation)
* [Diet Pi Installation](https://github.com/pluggemi/roon-web-controller/wiki/Diet-Pi-Installation)
* [Run node.js service with systemd](https://www.axllent.org/docs/view/nodejs-service-with-systemd/)
* [MEASUREMENTS: A look & listen to Roon Bridge](http://archimago.blogspot.de/2017/02/measurements-look-listen-to-roon-bridge.html)



