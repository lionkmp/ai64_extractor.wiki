# sd2iec compatibility in ai64_extractor

SD2IEC devices allow to use SD cards on C64. The firmware supports FAT12/FAT16/FAT32 filesystem on the card.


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

According to quick test other chars are also OK to copy to the card. Tested: ')', '+', '%', '&', '[', ']'

"_" (underline) on FAT appears as back arrow "<-" on C64.

## P00 files

The [P00 file format](https://www.infinite-loop.at/Power64/Documentation/Power64-ReadMe/AE-File_Formats.html) encapsulates the original Commodore filenames. These are automatically extracted by sd2iec, for reading and writing too. (I.e. you'll see the internal name in directory listing and you can rename it.)

The P00 file extension allows any digits to be used in name, e.g. P01, P02 up to P99. That is, if two long CBM names would became the same when cut, the index can be used to make a difference.

This allows all other file formats too: S00, R00, U00.

## D64 files

D64, D41(?), D71 and D81 are supported.

## DNP files

FIXME check what is that :)

## External resources

* [sd2iec readme](https://www.sd2iec.de/gitweb/?p=sd2iec.git;a=blob;f=README;h=5d99a5459318a73f8928c06c8498e52479361a2b;hb=HEAD)
* [SD2IEC card C64-Wiki page](https://www.c64-wiki.com/wiki/SD2IEC)
* [sd2iec firmware C64-Wiki page](https://www.c64-wiki.com/wiki/sd2iec_(firmware))
