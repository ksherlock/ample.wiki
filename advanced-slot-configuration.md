`mame apple2gs -fdc:3 35hd` enables a superdrive

* `-fdc:0`, `-fdc:1` "" / 525
* `-fdc:2`, `-fdc:3` "" / 35dd / 35hd / 35sd


`-listslots` gives a list of slots and options. run with slot flags to see sub options.

```
# mame64 apple2gs -sl7 cffa2 -listslots
...
                 sl7:cffa2:cffa2_ata:0 cdrom            ATAPI CD-ROM
                                  hdd              IDE Hard Disk
                                  px320a           PleXCombo PX-320A CD-RW/DVD-ROM Drive

                 sl7:cffa2:cffa2_ata:1 cdrom            ATAPI CD-ROM
                                  hdd              IDE Hard Disk
                                  px320a           PleXCombo PX-320A CD-RW/DVD-ROM Drive

```

```
# mame64 apple2gs -sl7 cffa2 -sl7:cffa2:cffa2_ata:1 cdrom
```