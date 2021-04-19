# sd2iec compatibility in ai64_extractor

SD2IEC devices allow to use SD cards on C64. The firmware supports FAT12/FAT16/FAT32 filesystem on the card.

* ai64_extractor implemented character compatibility for VFAT and sd2iec
* ai64_extractor implemented file name length compatibility. 2 options: -l 12 for custom extensions (D64, SID, etc), -L 16 for PRG, SEQ, REL, USR
  * Use `-l 12` for XE+ mode
  * Use `-l 12 -L 12` for XE- mode.

## sd2iec support plan

* Filenames 16 char + 3 char extension are too long in sd2iec, 16 must include extension -> DONE
* 12 char + extension would be fine -> DONE
* in XE+ mode PRG,USR,REL,SEQ could be 16+extension -> DONE
* Some other char-conversions are needed (see below) -> DONE

**Further possible imrovements**

* in both XE+ and XE- mode ".PRG" could be removed (no extension) to allow 16 chars
* in some cases even non-PRG could work without extension, e.g. SID files in a folder (unless also used with IDE64 FileManager) _(Reserved a "-r sid,prg" command line switch for this.)_
* Consider encapsulating everything in P00 (but I don't really like that idea, as coming from IDE64 background)
* Consider support for autoswap.lst files (this needs that the D64's of one program are in their own directories, ai64 does not create extra dirs currently. Not all ZIPs that contain multiple D64 files are related D64 files.)
* Could have a `-f sd2iec` and `-f sd2iec_no_xe` standard format settings to enable required switches

***

## sd2iec filenames

The [fatopts.c](https://www.sd2iec.de/gitweb/?p=sd2iec.git;a=blob;f=src/fatops.c;h=702e1fd6ae7043bc78babc4dd448182ffc79888c;hb=HEAD) file handles file names. Since it's a VFAT this does not have native support for PETSCII characters. 16 letter filenames are supported with standard C64 file extensions (no custom extensions). P00 format is natively supported for PETSCII compatibility.

PRG, SEQ, REL, USR extensions are supported.

When filename is too long, it is cut to 8.3 name with ~1, ~2 DOS like indexing. (README says length 8 is used for "maximum compatibility".)

## Extension hiding

There are two modes of the card, "hidden extension" or not:

* @XE+ _"If enabled, files in FAT with a PRG/SEQ/USR/REL extension will have their extension removed and the file type changed to the type specified by the file extension+_
* @XE-

In hidden extension (XE+) mode 16 character file names are allowed with the 4 standard extensions. Nonstandard extensions work up to 12 characters plus dot plus the extension. Anything beyond these is cut to 8.3 ~1 indexed names.

When the extension is not hidden (XE-), there is no way to use 16 character filenames, standard extensions work exactly as non-standard: anything is cut if longer than 12 chars plus dot plus 3 letter extension.

In both modes **files without extension** are considered PRG and allow 16 characters. 

In some cases it may be useful to drop extension. PRG for example. But also if you have a dir of full of SID files - you will know they are SID and you can play in SidPlay64. Giving you 4 more characters in file name. But in this case you can't play in IDE64 FileManager with the plugin assigned to file extension.

## Character support

In `pet2asc()` function

* 193-218 -> 65-90 (A-Z)
* 65->90 -> 97->122 (a-z)
* 65->90 -> 193-218  (That's a bug? Same range as previous line.)
* 255 -> '~'

In `is_valid_fat_char()` function:

* alphanumeric (digit or letter) + '!', ' ', '#', ')', '-', '.'
* `is_valid_fat_name()` allows only 1 dot in filename, last character must not be ' ' (space) or '.' (dot).
* Anything else is converted to '_' in `build_name()` that converts a PETSCII name to FAT (that is probably used only when making a name automatically for a P00)

Characters tested:

* Not allowed chars: | \ " < >  (Cannot copy to FAT SD on Linux) _(OK: all removed in ai64 -w mode!)_
* Tested and works as original: ! # $ % & ' ( ) + - . ; @ [ ]  _(OK, all allowed already)_
* ^ becomes up arrow on C64 _(TODO: Removed in non unicode mode)_
* _ underline becomes back arrow "<-" _(TODO: SPACE would represent underline better than <-)_
* { becomes SHIFT "+" (a big + sign), _(OK: always converted to "[" by ai64)_
* } becomes SHIFT "-" (a vertical line like |)  _(OK: always converted to "]" by ai64)_
* ~ becomes PI (on sd2iec this is the short-filename index separator!) _(OK: always converted to "-" by ai64)_
* Not tested because not copied by ai64 for other reasons: * , / : = ? \ ` (backtick always converted to apostrophe) (see [[ASCII codes]])

**ai64 changes needed**: 

* "^" is not necessary to remove -> under consideration.
* "_" should become SPACE -> implemented

## P00 files

The [P00 file format](https://www.infinite-loop.at/Power64/Documentation/Power64-ReadMe/AE-File_Formats.html) encapsulates the original Commodore filenames. These are automatically extracted by sd2iec, for reading and writing too. (I.e. you'll see the internal name in directory listing and you can rename it.)

The P00 file extension allows any digits to be used in name, e.g. P01, P02 up to P99. That is, if two long CBM names would became the same when cut, the index can be used to make a difference.

This allows all other file formats too: P00, S00, R00, U00.

XE0 to XE4 sd2iec settings specify the behavior with these files. When creating a new file, they may be automatically encapsulated in this format based on this setting. According to my test in XE0, when no encapsulation should occur, it still occurs if you have non-ascii characters in file name (see code references above). 

## D64 files

D64, D41, D71 and D81 are supported by sd2iec.

## DNP files

CMD Native Partition files. Won't create such in ai64.

## Uppercase/Lowercase

May not be important, but files created on C64 are always UPPERCASE on the SD card except when they contain mixed case. Create a dir with full uppercase or full lowercase, both will be uppercase on the SD card, but appear as lowercase on C64. Only mixed case file names  keep their case original.

_ai64 converts everything to lowercase anyway_

## Test VFAT disk image file

For faster testing of ai64_extractor output archives, this disk image can be used

    dd if=/dev/zero of=fatdisk.img count=2500 bs=1M
    fdisk fatdisk.img

This will create a 2.5GB disk image called `fatdisk.img`, and then in `fdisk` press "o" to initialize a DOS partition table. Then create a whole disk partition in it using 'n' (enter,enter,enter,enter). Then change it's type with 't' to value 'c'.

    sudo losetup -P --show -f fatdisk.img
    sudo mkfs.vfat /dev/loop24p1
    sudo mount /dev/loop24p1 /mnt/disk

This will create loopback device with -P for detecting partitions (use --sector-size if not 512). `mkfs.vfat` will format it. Use the device shown by losetup, but add "p1" for first partition. Mount it. Copying to this disk will report if there are some incompatible file names.

## External resources

* [sd2iec readme](https://www.sd2iec.de/gitweb/?p=sd2iec.git;a=blob;f=README;h=5d99a5459318a73f8928c06c8498e52479361a2b;hb=HEAD)
* [SD2IEC card C64-Wiki page](https://www.c64-wiki.com/wiki/SD2IEC)
* [sd2iec firmware C64-Wiki page](https://www.c64-wiki.com/wiki/sd2iec_(firmware))
* [sd2iec user's manual on c64os.com](http://www.c64os.com/post/sd2iecdocumentation)
