Preparing a raspberry with dietpi as roon endpoint with hifiberry-digi soundcard including roon extension manager with local extension repository.

## Dietpi 
1. [Installation](https://dietpi.com/phpbb/viewtopic.php?f=8&t=9#p9)
1.  DietPi-Config
    1.  Display Options
        1.  Disable Overscan : Enabled
    1.  Audio Options
        1.  Soundcard
            1.  hifiberry-digi
        1.  PSU noise reduction ?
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
              1.  Roon Extension Manager
    1.  SSH-Server
        1.  Dropbear → OpenSSH
1.  Enable Device in Roon Settings
1.  Dietpi-Config
    1.  Software Additonal
        1.  Shared Libraries
            1.  Node.js
    1.  Development / Programming
        1.  Git Client
1.  Log in as root and change the password for both root and the dietpi user
    1.  `passwd`
    1.  `passwd dietpi`

### Local Repos

Since v0.7.0 of [roon-extension-manager](https://github.com/TheAppgineer/roon-extension-manager) it’s possible to create local repositories for extensions which are not in the official repository.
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
        "display_name": "roon-extension-api-proxy",
        "description": "Restfull api proxy to Roon JS API",
        "repository": {
            "type": "git",
            "url": "https://github.com/marcelveldt/roon-extension-api-proxy.git"
        }
    },
    {
        "author": "Kevin Ketterle",
        "display_name": "Roon Now",
        "description": "Extension for the Roon music player which simply provides a \"Now Playing\" screen",
        "repository": {
            "type": "git",
            "url": "https://github.com/fxtwenty/roon-now.git"
        }
    }],
    "repository": { "url": "" }
}]
```

## Further adjustments
`nano /DietPi/config.txt`

```python
# Do not switch to HDMI on boot
hdmi_ignore_cec_init=1
```

## Links
* [MEASUREMENTS: A look & listen to Roon Bridge](http://archimago.blogspot.de/2017/02/measurements-look-listen-to-roon-bridge.html)
* [Diet Pi Installation](https://github.com/pluggemi/roon-web-controller/wiki/Diet-Pi-Installation)
* [Run node.js service with systemd](https://www.axllent.org/docs/view/nodejs-service-with-systemd/)
* https://github.com/TheAppgineer/roon-extension-manager/wiki/Installation

