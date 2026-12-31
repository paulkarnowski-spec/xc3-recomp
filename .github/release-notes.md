Unofficial build of [XC3 Recomp](https://github.com/jmars125/xc3-recomp) 0.2.23 from this fork. For official releases and support, use the original project.

**Added to 0.2.23**

- [PR 151](https://github.com/jmars125/xc3-recomp/pull/151): new graphics settings, FSR 3 and cutscene pacing
- [PR 116](https://github.com/jmars125/xc3-recomp/pull/116): in-engine events end correctly at any frame rate, and only cutscenes are held at 30 fps (optional)
- Much better frame rate in crowded areas with DLSS or FSR 3 on. PR 151 looked settings up by name for every object drawn; they are now kept until you change one.
- Quicker updates: the setup no longer prepares all shaders again when an update leaves them unchanged. The first install of this version still does it once.

**Installing**

Download the file for your system and run the setup as with an official release. To update, choose your existing install folder. The packages contain no game files; you need your own copy of the game, update 2.2.1 and keys.

**Tested**

- Windows: the graphics settings and the frame rate fix were tested in the game with DLSS on an NVIDIA card. FSR 3 was not tested. The quicker shader step passed automated tests, but has not been tried in a full install.
- Linux: only checked that the package starts and passes the project's release checks. It has not been tested with the game.

`SHA256SUMS.txt` lists the checksums.
