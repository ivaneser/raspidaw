# MIDI DAW for Raspberry Pi (raspidaw)

A music studio on a Raspberry Pi: connect synthesizers over USB and record clips, songs and scenes from a web page.
Everything works by hand, and an AI can control all of it too, over MCP.

**[Watch the demo video](https://github.com/ivaneser/raspidaw/releases/download/demo-video/raspidaw-demo-1080p.mp4)** (12:58, 60 MB)

- MIDI routing between all connected instruments
- Clips, piano roll, on-screen keyboard with scales, track songs with pauses, scenes
- Sounds and controls of the instruments on the page: Yamaha SEQTRAK, Arturia MicroFreak, Waldorf Blofeld, PreenFM2,
  Modal Craft Synth 2, Korg NTS-1; any other can be added
- Live sound for listeners over Wi-Fi
- An MCP server for AI programs: composing, mixing, sound analysis, profiling of new instruments

## Install
You need a Raspberry Pi with a 64-bit processor, an SD card and an internet connection.

1. Flash **Raspberry Pi OS Lite (64-bit)** with [Raspberry Pi Imager](https://www.raspberrypi.com/software/). Set a user name,
   enter your Wi-Fi and switch on SSH.
2. Log in: `ssh pi@<pi-ip>`
3. Run the installer:
   ```bash
   sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/ivaneser/raspidaw/main/bootstrap.sh)"
   ```
4. After the restart open `http://<pi-ip>:3000`.

For the Pi's own Wi-Fi (network and password `midirouter`) write `sudo AP=1 bash -c ...` in step 3. `MCPI=0` leaves out the sound
module that AI programs use. To update, save the open session and run `sudo bash ~/myprojects/midirouter/bootstrap.sh`.
The full documentation is installed with the program, in `~/myprojects/midirouter`.

This repository holds the installer and the demo. The program itself is one archive, `raspidaw.tar.gz`, in
[Releases](https://github.com/ivaneser/raspidaw/releases/latest): the installer downloads and unpacks it, there is nothing to copy by hand.

## Demo: "China D Gong 72 v3"
The session from the video, in [demo/](demo):
- [China-D-Gong-72-SEQTRAK.zip](demo/China-D-Gong-72-SEQTRAK.zip): the project for a Yamaha SEQTRAK, seven samples and
  [instructions](demo/SEQTRAK-README.txt). Load the project with Yamaha's app, then add the samples. If a track is silent, check its Mute.
- [China D Gong 72 v3.json](demo/China%20D%20Gong%2072%20v3.json): the same session for this program. Copy it to
  `~/myprojects/midirouter/sessions/` and choose Load on the page.

Samples: "China traditional music instrument dataset" by Zhen Li, Hao Zhou, Shusong Xing, Binhui Wang,
[doi.org/10.5281/zenodo.8012071](https://doi.org/10.5281/zenodo.8012071), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), selected and renamed.

## Demo: "Cosmic Negotiations"
A Yamaha SEQTRAK project with voices from the Apollo missions, 56 BPM, 16 scenes, in [demo/](demo):
- [Cosmic-Negotiations-SEQTRAK.zip](demo/Cosmic-Negotiations-SEQTRAK.zip): the project for a Yamaha SEQTRAK, all seven samples and
  [instructions](demo/Cosmic-Negotiations-README.txt). Load the project with Yamaha's app, then add the samples.
- [Cosmic Negotiations.json](demo/Cosmic%20Negotiations.json): the same session for this program.

Samples: [Apollo 11](https://archive.org/details/Apollo11Audio) and [Apollo 13](https://archive.org/details/Apollo13Audio) recordings by NASA,
[Al Worden](https://archive.org/details/apolloworden) of Apollo 15 from an interview; all marked Public Domain at archive.org.

## License
[PolyForm Noncommercial 1.0.0](LICENSE.md): free to use, change and share for noncommercial purposes. Commercial use needs the
permission of the author. The samples keep their own licence.

Required Notice: Copyright 2026 Sergei Ivanenko (https://github.com/ivaneser/raspidaw)
