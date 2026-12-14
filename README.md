## Note: This is an Android/Termux (arm64) fork of verygenericname/gaster, which itself is forked from the original 0x7ff/gaster.

### Changes in this fork

* Added patches for compilation and USB OTG communication in Termux (arm64) on rooted Android devices.
* Disabled output buffering (`stdout`/`stderr`) so logs stream in real time when wrapped by external scripts/UI.
* Changed the PWND string identifier to `andra1n` for use with andra1n.

# Credits

* 0x7ff — original author of gaster
* verygenericname — maintained the upstream fork used here
* axi0mX — original checkm8 exploit
