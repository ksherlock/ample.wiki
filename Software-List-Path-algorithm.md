`mame apple2gs mcs`

`mcs` is an entry in the `hash/apple2gs.xml` file which looks like this:
```
<software name="mcs">
	<description>Music Construction Set</description>
	<year>1996</year>
	<publisher>Electronic Arts</publisher>
		<part name="flop1" interface="floppy_3_5">
		<dataarea name="flop" size="819264">
			<rom name="music construction set (1986)(electronic arts)(disk 1 of 2).2mg" size="819264" crc="..." sha1="..." />
		</dataarea>
	</part>
	<part name="flop2" interface="floppy_3_5">
		<dataarea name="flop" size="819264">
			<rom name="music construction set (1986)(electronic arts)(disk 2 of 2).2mg" size="819264" crc="..." sha1="..." />
		</dataarea>
	</part>
</software>

```

The search path for the disk images is:

* `roms/apple2gs/mcs/music construction set (1986)(electronic arts)(disk 1 of 2).2mg`
* `roms/apple2gs/mcs.zip`
* `roms/apple2gs.zip`
* `roms.zip`
* above, but using `.7z` extension
* `roms/apple2gs/music construction set (1986)(electronic arts)(disk 1 of 2).2mg`