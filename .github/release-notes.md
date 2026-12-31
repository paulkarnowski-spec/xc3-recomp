Unofficial build of [XC3 Recomp](https://github.com/jmars125/xc3-recomp) 0.2.23 from this fork. For official releases and support, use the original project.

**Added to 0.2.23**

- [PR 151](https://github.com/jmars125/xc3-recomp/pull/151): new graphics settings, FSR 3 and cutscene pacing
- [PR 116](https://github.com/jmars125/xc3-recomp/pull/116): in-engine events end correctly at any frame rate, and only cutscenes are held at 30 fps (optional)
- Much better frame rate in crowded areas than with PR 151 alone, with DLSS or FSR 3 on. PR 151 looked settings up by name for every object drawn; they are now kept until you change one. The original 0.2.23 does not have this slowdown, but busy areas also ran noticeably better than in the upstream release in play testing (an impression, not a measured comparison).
- Quicker updates: the setup no longer prepares all shaders again when an update leaves them unchanged. The first install of this version still does it once. Building them for your GPU still runs after each update, now with a progress count.
- Smoother camera movement in busy areas than in the original 0.2.23: fewer short frame rate drops while new surroundings load, for example when you turn the camera in a town.
- Windows: the game starts without a command window. The log is still written to `logs\xc3.log`.
- Windows: the game window opens in front, so it can be started from Steam Big Picture with a controller.

**Installing**

Download the file for your system and run the setup as with an official release. To update, choose your existing install folder. The packages contain no game files; you need your own copy of the game, update 2.2.1 and keys.

**Tested**

- Windows: the graphics settings and the frame rate fix were tested in the game with DLSS on an NVIDIA card. FSR 3 was not tested. A full install was tested too. So were the smoother camera movement and the start without a command window. The game window was confirmed to open in front.
- Linux: only checked that the package starts and passes the project's release checks. It has not been tested with the game.

`SHA256SUMS.txt` lists the checksums.
