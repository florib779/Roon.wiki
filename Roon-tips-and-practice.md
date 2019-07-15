Here you will find information and tips that can not be found in the [official Roon-documentation](https://kb.roonlabs.com/).

This document is a collection of notes as a personal reminder or reference book for me, in the hope that it may be useful to others as well.

# Audio material
By default, Roon plays the highest-quality version of albums / tracks in your library, but to get Tidal albums / tracks in your library you need to favor them in Tidal or add them to Roon.

## Sampling rate
High sampling rates not only increase the maximum displayable frequency, but also make it easier to digitally edit the audio material: if the available sample rate is higher than what is needed, digital audio effects can use more samples for the calculation.

For example, if you record 16-bit in the studio, you will not get full 16-bit, but a little less. In contrast, if you record in 24 bits, you will again not get a full 24 bits, but these can be converted to 16 bit for virtually complete loss of production.

With the bit rates the quality jump from 16 to 24 bits is clear.

## Digital Watermark
Not infrequently in audiophile forums of a strange sound is reported, which can best be described as a kind of phaser effect or fluttering tremolo sound. This is mostly heard in streaming services, but also in purchased downloads and Internet radios.
This is a digital watermark that is included as copy protection on Universal Music Group tracks. Universal Music recordings account for about 25% of most online catalogs, including Interscope, The Island Def Jam, Universal Republic, Verve, GRP, Impulse !, Decca, Deutsche Grammophon, Geffen, etc.

UMG uses a spread spectrum watermark. The watermarking scheme modulates the total energy in two different bands, 1 kHz to 2.3 kHz and 2.3 to 3.6 kHz. The energy is focused on the most sensitive frequencies, as it is harder to attack or remove them without significant audible distortion. The energy is increased or decreased in blocks of 0.04 seconds. Listen closely to the original and watermark audio samples and try to focus on the 1kHz to 3.6kHz noise range.

[Universals audible watermark](https://www.mattmontag.com/music/universals-audible-watermark)

# Sources for audio files
Instead of buying downloads, it is often cheaper to buy used CDs. It makes sense to buy a download when an album is available, for example, in a higher quality. It is also advisable to compare different providers, as they often offer the same albums in different quality and prices. Unfortunately, there are also country-specific differences.

A psychological effect of my personal experience is that you deal more intensively with a purchased album than, for example, with a streamed one.

A good source to find Hi Res Audio is [Meridianunplugged](http://www.meridianunplugged.com/ubbthreads/ubbthreads.php?ubb=showflat&Number=268318).
This is primarily about MQA files, but these are often found in FLAC or WAV format at different providers.

## Providers
It should be mentioned here only providers who offer at least CD quality. Of course there are many other providers, but I personally use the following ones:

[Find HD Music](http://www.findhdmusic.com/) is a search engine for high-resolution audio files.
[Here](http://www.findhdmusic.com/high-definition/directory/) are listed all the services that are currently available for the search.
As additional functions one can be informed about the appearance of new albums of his favorite artists by email.

* 7digital
  * Formats: FLAC, Hi-Res
* Bandcamp
  * Here, artists get 80-90% of sales.
  * Formats: FLAC, [Hi-Res](https://bandcamp.com/tag/hi-res) (not all files are tagged as Hi-Res by far)
* Burning Shed
  * Label of: Porcupine Tree, Anathema, Steven Wilson ...
  * Formats: FLAC, Hi-Res
* Hiresaudio
  * Formats: FLAC, Hi-Res
* HDtracks
  * Formats: FLAC, Hi-Res, DSD
  * You will need the download software from jriver
    1. Download Debian Live Image: https://cdimage.debian.org/debian-cd/current-live/i386/iso-hybrid/
    2. Download and install deb-file from here: https://yabb.jriver.com/interact/index.php?topic=92748.0
    3. Before you add your login data you should change the directory in settings, because the Debian Live Image usually has not enough disc space for downloading "bigger" albums.
* Nuclear Blast
  * Seems to have discontinued the download business.
  * FLAC, Hi-Res
* Qobuz
  * Tip: If a booklet exists for an album, all you have to do is purchase a song to download the booklet (does not work on 7digital).
  * [Formats](https://help.qobuz.com/hc/en-us/articles/115001676072-What-are-the-different-sound-qualities-and-audio-formats-): FLAC, Hi-Res
* Tidal-Store
  * Mostly higher prices than other providers.
  * In general, all albums / tracks that are available for streaming are also available as downloads.

# Physical Media

## CDs/DVDs

### Ripping

* [Exact Audio Copy](http://www.exactaudiocopy.de/)
* [morituri](https://github.com/thomasvs/morituri)
  * `rip offset find`
  * `rip cd rip --offset=6 --output-directory="/home/user/flac/" --track-template="%t %n" --disc-template="%A - %d" --working-directory="/tmp/"`
* [DVD Audio Extractor](http://www.dvdae.com/) (commercial)
* [How to Rip a DTS "5.1 Music Disc" to FLAC and keep the surround sound](https://ubuntuforums.org/showthread.php?t=1849260)

# Local files
## Tagging (meta data)
Roon cleans up your music library and updates the metadata associated with your music.

Although Roon has a rich metadata database, it sometimes happens, especially for less popular albums, that they can not be identified. Here it is helpful to tag these to supplement the missing data.

Software for editing meta data:
* [Musicbrainz Picard](https://picard.musicbrainz.org/)
* [Beets](http://beets.io/)

[File Tag Best Practice](http://kb.roonlabs.com/File_Tag_Best_Practice)

Starting in Roon 1.5 (Build 354), any track with the file tag `ROONRADIOBAN` set to values 1 or true or yes will no longer be selected by Radio.

## Converting

### 5.1 flac to Stereo flac
`ffmpeg -i /audio/5.1-input.flac -ac 2 /audio/stereo.flac`

### DTS wav to other lossless formats
If necessary simply replace .wav with another file format:
`for file in *.wav; do name=$(echo $file | sed "s/\\.wav//g"); ffmpeg -acodec dts -i "$name".wav -vn -sn -acodec flac "$name".flac; done`

## Grouping tracks in Roon
This procedure is currently a bit awkward. First, all pieces that are to be grouped must be tagged with an external (not within Roon) tag editor according to the following scheme:

* `WORK`: The Dark Ages/Babylon
* `PART`: I. The Dark Ages
* `WORK`: The Dark Ages/Babylon
* `PART`: II. Babylon

Afterwards the album has to be edited in Roon:

Metadata Preferences → Multi-part Composition Group → Choose Prefer File

## Editing, Cutting of audio files
Free software for editing audio files (for most plattforms):
* [Audacity](https://www.audacityteam.org/)
* [Ocenaudio](https://www.ocenaudio.com/)

# Streaming
## TIDAL
If you have problems with TIDAL, disable your account and activate it again.

# Images
In Roon, all the images embedded in the file tags, are stored next to the audio files or stored in a folder called `artwork` or `scans` next to the files are displayed. This includes all images that include `cover`, `front` or `folder`.

Related to [this post](https://community.roonlabs.com/t/has-liner-notes/55822/2) images will be showed in the following order on the album page:

1. `scans` or `artwork`
   1. `cover.jpg` or `front.jpg` or `folder.jpg`
      1. `back.jpg`
         1. `booklet1.jpg` or `liner1.jpg`
         2. `booklet2.jpg` or `liner2.jpg`

## Artists, Composers
Setpoints of the images to take advantage of the full width of the display:
* resolution examples
  * 1900 x 1000 or larger in the same aspect ratio
  * 1728 x 1080
  * 1600 x 1000
  * 1280 x 720
* at least 960px and aspect ratio greater than 1.55

## Sources for images
* Cover
  * [Coveralia](http://www.coveralia.com/)
  * [Discogs](https://www.discogs.com/)
  * [Fanart.tv](https://fanart.tv/)
    * Front-Cover, CD
    * There is a [Plugin for Musicbrainz Picard](https://picard.musicbrainz.org/plugins/) available. To use this an API key must be entered.
* Bandfotos
  * [Fanart.tv](https://fanart.tv/)
  * [Wikipedia](https://www.wikipedia.org/)

## Web Display
Since Roon Build 354 it's possible to [display](http://kb.roonlabs.com/Displays) Now Playing information and lyrics in your webbrowser and Chromecast devices.

### FireTV devices
It's possible to display it on FireTV devices with Firefox and Silk.

To prevent the screen from shutting off after a while, I use the app [Fully Kiosk Browser](https://www.ozerov.de/fully-kiosk-browser/) on my Android tablet and FireTV (there are different apks available).

## Clear TIDAL Image Cache
1. Quit Roon (or RoonServer)
2. Find and open your [Roon or RoonServer folder](https://kb.roonlabs.com/Database_Location)
3. Locate and delete only the cache folder (Roon/Cache)
4. Restart Roon

# Roon-Components
By separating core and control and output components, you get the greatest possible freedom and flexibility. The strict separation of the three following components has the advantage that the graphics-intensive control app runs with the user interface on another device and the central Roon computer is relieved of the complex graphics operations. This constellation brings clearly audible advantages over a full installation of Roon.

In general, it does not hurt if the device (core and bridge) is turned on around the clock. Of course, this assumes that you use an energy-efficient device as core and/or output. Since Roon Bridge requires very little CPU, there is little CPU activity (heat) and power consumption. On RaspberryPis it's also possible to limit the maximum processor performance. Shutting down a device, allowing all components to cool down (contraction), then rebooting and re-heating the components will probably do more harm than running it at a constant temperature.

## Roon Core/R.O.C.K.
[What are the differences (Roon Endpoint OS Options, Roon Server vs R.O.C.K.)?](https://community.roonlabs.com/t/what-are-the-differences-roon-endpoint-os-options-roon-server-vs-rock/26448/7)

### Remote control
* shutdown via URL: `http://rock.local/1/poweroff`

### Fritz!Box
* R.O.C.K. can be started by the Fritz!Box (WOL)
  * Network → Network Connections → Gerät bearbeiten (Pen) → Wake on LAN (at the bottom) → Start Computer
* If a hard drive is used as NAS storage, it can be put on some routers (for example Fritz! Box) in the energy saving mode.
  * [ROCK does not spin down drives as a choice. Spinning up and down drives decreases their longevity quite a bit, and in some circumstances can use more power.](https://community.roonlabs.com/t/roon-core-idle-activity/30465/11)
* NAS-URLs for file managers
  * `\\fritz.nas\FRITZ.NAS`
  * `smb://fritz.nas/FRITZ.NAS/`
* Access via FTP from the computer.
* Fritz!Box does not index automatically.
* It may happen that FRITZ.NAS does not recognize albums, despite many attempts to scan / copy the albums again, etc.
  * To counter such limitations, it is best to connect the external storage directly to the core.

### External Storage
[ROCK: Storage Basics](http://kb.roonlabs.com/ROCK:_Storage_Basics)

* In the case of a drive failure easy to replace.
* Easy to update at a later date.
* External storage can be easily removed, for example, before updating (to make sure that the music files are not deleted). This should not be the case, but who know's?
* External storage has a more favorable effect on the heat development within the housing than an internal hard drive.
* R.O.C.K. also works with NTFS, FAT32 and ext2/3/4 drives, but if you're new to USB storage, Roon's recommendation is exFAT.
  * With FAT32 no "Watching for new files in real time" works -> ext4 works.

## Possible Roon-Outputs
* Always use Ethernet between core and output.
  * Roon offers comprehensive and robust support for WiFi, but the sound quality is often not the same. For your highest quality rooms, plan for wired Gigabit Ethernet connections between the core and the outputs.
* [Electrically Isolate Your Networked Audio](http://www.audiostream.com/content/electrically-isolate-your-networked-audio)
  * Therefore, do not state as a categorical fact that Ethernet cables do not make a difference: you can, but not to the degree that you envisioned, and longer cables could accommodate more RF. This does not mean that you have to spend a fortune to solve the problem - far from it - but well-made and double-shielded (shielded twisted-pair plus shielded sheath) Ethernet cables are worth considering.

### RaspberryPi
* [Raspberry Pi 384 kHz/32 bit playback](https://community.roonlabs.com/t/raspberry-pi-384-khz-32-bit-playback/16529)
  * Hifiberry: Dedicated S/PDIF interface chip supports up to 192kHz/24bit resolution. While the hardware can output DTS/Dolby Digital, the software must be customized to support this.
    * 192kHz playback in S/PDIF is not officially supported over TOSLink (due to bandwidth limitations of TOSLink). Although this could work in some cases.
    * maximum 96kHz/24bit with Sennheiser RS 185 (TOSLink), otherwise no sound output.
  * [Raspberry Pi Tube HAT - Pi 2 Design](https://community.roonlabs.com/t/raspberry-pi-tube-hat-pi-2-design/10499)

#### Distributions for Roon Bridge
* [DietPi: creating a lean-and-mean Roon Bridge](https://community.roonlabs.com/t/dietpi-creating-a-lean-and-mean-roon-bridge/13908)
* [Ropieee](http://www.ropieee.org/)

### Amazon Echo (Dot)
* Playback of Roon via Bluetooth possible.
* Echo 3-Band Equalizer.
  * Can be controlled by voice command too.

#### Music-related voice commands (German)
##### Informationen
* Wer ist der Sänger von [Band]?
* Was war das [Zahl] Album von [Künstler/ Künstler]?

##### Skills
* Musikfakten
* Sonos
  * When a voice command is input, playback is interrupted on all Sonos zones.
  * voice commands that are working with Sonos-Hardware and Roon (German):
    * Lautstärke auf 3 (30 %) in (Raumname) 
      * 0-10 Lautstärkestufen 
    * Leiser/lauter in (Raumname)
    * (Mach Lautstärke-Stufe Stufen leiser)
    * (Mach Lautstärke-Stufe Stufen lauter)
    * Ton aus in (Raumname) 
    * Ton ein in (Raumname)
    * Pause in (Raumname)
    * Fortsetzen in (Raumname)
      * After resuming playback stops after a short time* Nächster Song
    * Stoppe die Musikwiedergabe in 3 Minuten



To be continued ...
