# IDE64 compatibility in ai64_extractor

Some development notes, TODOs, etc, that don't fit elsewhere...

## IDE64 file names

IDE64 in general supports 16 character file names and any custom 3 letter file extensions. When used via FuseCFS it is possible to use Unicode characters in file names to simulate some C64 characters.

## FuseCFS

FuseCFS is a filesystem driver forreading/writing IDE64 device CFS filesystem on Linux.

For FuseCFS output ai64 will use comma as extension separator.

### Unicode chars 

Most of these are box drawing symbols. From `petscii.c`

        case 0x2215: *s2 = 0x2f; break;
        case 0x5b:   *s2 = 0x5b; break;
        case 0xa3:   *s2 = 0x5c; break;
        case 0x5d:   *s2 = 0x5d; break;
        case 0x2191: *s2 = 0x5e; break;
        case 0x2190: *s2 = 0x5f; break;
        case 0xa0:   *s2 = 0xa0; break;
        case 0x258c: *s2 = 0xa1; break;
        case 0x2584: *s2 = 0xa2; break;
        case 0x2594: *s2 = 0xa3; break;
        case 0x5f:   *s2 = 0xa4; break;
        case 0x258f: *s2 = 0xa5; break;
        case 0x2592: *s2 = 0xa6; break;
        case 0x2595: *s2 = 0xa7; break;
        case 0x1fb8f:*s2 = 0xa8; break;
        case 0x1fb99: *s2 = 0xa9; break;
        case 0x1fb87:*s2 = 0xaa; break;
        case 0x251c: *s2 = 0xab; break;
        case 0x2597: *s2 = 0xac; break;
        case 0x2514: *s2 = 0xad; break;
        case 0x2510: *s2 = 0xae; break;
        case 0x2582: *s2 = 0xaf; break;
        case 0x250c: *s2 = 0xb0; break;
        case 0x2534: *s2 = 0xb1; break;
        case 0x252c: *s2 = 0xb2; break;
        case 0x2524: *s2 = 0xb3; break;
        case 0x258e: *s2 = 0xb4; break;
        case 0x258d: *s2 = 0xb5; break;
        case 0x1fb88:*s2 = 0xb6; break;
        case 0x1fb82:*s2 = 0xb7; break;
        case 0x1fb83:*s2 = 0xb8; break;
        case 0x2583: *s2 = 0xb9; break;
        case 0x2713: *s2 = 0xba; break;
        case 0x2596: *s2 = 0xbb; break;
        case 0x259d: *s2 = 0xbc; break;
        case 0x2518: *s2 = 0xbd; break;
        case 0x2598: *s2 = 0xbe; break;
        case 0x259a: *s2 = 0xbf; break;
        case 0x2500: *s2 = 0xc0; break;
        case 0x253c: *s2 = 0xdb; break;
        case 0x1fb8c:*s2 = 0xdc; break;
        case 0x2502: *s2 = 0xdd; break;
        case 0x1fb98:*s2 = 0xdf; break;
        case 0x03c0: *s2 = 0xff; break;

Only these are supported by ai64_extractor:

* "|" 0x2502 (box drawings light vertical) ($dd)
* "^" 0x2191 (upwards arrow) ($5e)

And theoretically:

* "/" 0x2215 (division slash) ($2f) - (but "/" character cannot appear in Linux file names)

Support lacking in c1541 D64 extractor:

* "<-" x2190 (leftwards arrow) $5f

## CD/DVD

You can use CD/DVD drives with ISO9660 filesystem on IDE64.

When using CD/DVD format as output, ai64 will use dot as extension separator. Filenames are cut to 16 characters, plus 3 letter custom extension.
