# Official Retail Updates

I believe there were at least 4 retail editions of Ultima IV published for the Apple II series. My reasons are documented in the "Analysis" section below. I welcome further evidence that contradicts or supplements what I've found, and will update this page accordingly.

## Version naming scheme

There are no official version numbers, dates, or other identifiers anywhere on the disk media. Since I must invent a labeling scheme to distinguish them, I've chosen to name them after their most prominent sources rather than use a sequential pattern. This way, any editions we might later discover may be painlessly inserted into their proper time sequence without needing to renumber or rename any other labels.

## Hash IDs

You can identify the various editions by these CRC-32 hashes of your disk image files. I've ordered the rows from oldest to newest.

| Edition     | Program  | Towne    | Britannia| Underworld|
|-------------|----------|----------|----------|-----------|
| NEWDSK_A    | 0F551A42 | 1EBA1DF5 | 2DBE613C | 4B0F3F9F  |
| NUMERO_6    | 0F551A42 | 8C4EB387 | 2DBE613C | 4B0F3F9F  |
| FOUR_AM     | 165B2B0D | 2323F5EA | 2DBE613C | 4B0F3F9F  |
| MARVIN      | 165B2B0D | 572E9510 | 342BBBEA | 57F5639A  |

If yours isn't listed here, see the "Analysis" section below, where I've listed inferior variations of the ones above. If yours is truly unique, please contact me! I'd love to add it to this page.

## NEWDSK_A

Named for both "ultimaivnewdsks.zip" in the Asimov archive and the "[a]" tag used by various rom sites.

The oldest files I've found, timestamped 1995-03-30, match the data from this edition (not counting damaged portions).

How to Identify:
* Program - Attacking an empty square responds "NOTHING THERE"
* Towne - Visit the "herbs" shop in Skara Brae. Ask Presto about "SPELLS" and he will mention Tremor.
* Britannia - Ask Lord British about HONESTY. He will mention DAGGER ISLE.
* Underworld - exit the Altar of Love to the east and climb the ladder. There will be no ladder down.

## NUMERO_6

Named for the cracker whose surviving release is the only public evidence of this edition.

How to Identify:
* Program - Attacking an empty square responds "NOTHING THERE"
* Towne - Visit the "herbs" shop in Skara Brae. Ask Presto about "SPELLS" and he will NOT mention Tremor.
* Towne - Visit Skara Brae without Shamino in your party. He will be blocking access to the Ankh.
* Britannia - Ask Lord British about HONESTY. He will mention DAGGER ISLE.
* Underworld - exit the Altar of Love to the east and climb the ladder. There will be no ladder down.

## FOUR_AM

Named for the set cracked by "4am".

How to Identify:
* Program - Attacking an empty square responds "WHAT?"
* Towne - Visit Skara Brae without Shamino in your party. You can get between him and the Ankh.
* Towne - Use the keyword "LOOK" in any conversation. The response will include "YOU SEE A" on one line.
* Britannia - Ask Lord British about HONESTY. He will mention DAGGER ISLE.
* Underworld - exit the Altar of Love to the east and climb the ladder. There will be no ladder down.


## MARVIN

Named for the contributor of "Ultima4_original.zip" to the Asimov archive.

How to Identify:
* Program - Attacking an empty square responds "WHAT?"
* Towne - Use the keyword "LOOK" in any conversation. The top response line will be "YOU SEE" with no "A".
* Britannia - Ask Lord British about HONESTY. He will mention VERITY ISLE.
* Underworld - exit the Altar of Love to the east and climb the ladder. There will be a return ladder down.


# Analysis

Every disk image I have encountered is explored in detail here. It is my hope that archivists may use this info to clean up their archives and purge redundant and flawed files that serve no useful purpose.

## Determining authenticity

All disk images I have examined so far have been obtained from various public sources on the internet. None of them have detailed provenance, which would have been useful to authoritatively distinguish authentic publication differences from after-market deviations.

I have instead relied on forensic analysis to estimate authenticity. For example, if two files are byte-wise identical except for a section of exactly 256 zero bytes aligned perfectly on a sector boundary, that is almost certainly caused by an error during capture and may be disregarded. At the other extreme, if a change in assembly code caused expansion or shrinkage of the program's size and rippled a delta value through all subsequent jump and branch operands, that is almost certainly caused by recompiling from the source code and may be presumed an authentic change from the original publisher. Few hackers would have had the savvy or tools or interest to fix up all affected addresses without missing any; most hacks have overwhelmingly used an "in-place" jump-and-return technique to deliberately avoid shifting untouched code to new memory addresses. Between those two extremes lie several changes of uncertain origin: short runs of bytes that could equally likely have been fixed by the publisher or patched by a hacker. For these I check for their prevalence in various editions and rely on the reputation of whoever contributed them to the community.

The "FOUR_AM" and "MARVIN" sets are the most likely to be tamper-free, in my opinion. 4am's efforts are driven by an interest in preservation, and the process for each de-protected release is meticulously documented in exquisite detail. However, the source disks themselves might be suspect. The Britannia disk from that set is unfortunately contaminated by a saved game in progress; nonetheless it seems likely that the rest of the data, and the other disks, are unmodified, given 4am's declared mission of finding and de-protecting factory-issued disks rather than second generation copies. The Marvin set came with a text file dated 2005 that states "This bundle contains an Ultima IV Boot disk from Asimov and some unmodified data disks, made directly from the original game." I have no reason to suspect deception here.

With that, let's dive into the details!


## Disk identification methodology

For each unique disk image, I will list its CRC-32 hash and some common file names it goes by.

Where possible, I compared entire disk image files. This reveals bad dumps and minor patches of otherwise-identical sources.

In other cases, I extracted the DOS files into a folder to reveal similarities that were masked by alternative track/sector allocation layouts. Many of these files turned out to be identical, suggesting the re-layout was a result of the cracking process rather than originating from the publisher.

## SIDE A: Program Disk

This is a bootable disk with a modified version of Apple DOS 3.3. All game data are stored in standard DOS files, although they can only be read by the modified DOS since it altered the standard sector header bytes.

Any standard 143,360 byte disk image will necessarily be altered from the original, since that format only stores sector contents and not headers. Its DOS must also deviate from retail, since it must be able to read standard headers.

There could conceivably exist a perfectly preserved .nib or .woz image file but I have not found one yet.

### NEWDSK_A

Most variants of this edition originate with a crack by The Digital Gang / HotRod. It has a vanity screen proclaiming credit for the crack.

The DOS tracks are very similar to the edition published by 4am. This strongly suggests that HodRod left it mostly intact, simply disabling the copy protection routines just as 4am did. Though I have not thoroughly disassembled nor analyzed either one, it would not surprise me if the discrepancies were from the publisher having upgraded to a newer version of DOS between revisions.

**9D750FCF**
* asimov/u4boot.dsk.gz
* Ultima IV - Quest of the Avatar (cracked) (Boot) (Disk 1 of 4).dsk

This disk image is damaged and unplayable unless you already have a saved game; there are corrupt bytes in the picture files and the NEWGAME program that will crash.

**5F61BC21**
* asimov/ultima_iv_boot.dsk.gz

This is a better transfer of the same source. None of the damage is present, it is perfectly playable. It is overly long by 1 track (4096 bytes, total file size 147,456 bytes), all filled with zeroes.

The INIT program has been patched to skip the crack screen but it is still present on the disk. A 3-byte patch to the disk image at the following offset will restore it if you want to see:
```$003A48: EA EA 60  =>  20 90 41```

The hidden credit for the picture decompression routine has been vandalized for some reason. There is text embedded in the NEWGAME program, just in front of the "unpack" routine's main entry address, that never appears anywhere on screen while running the game. The original reads "SUPER-PACKER COPYRIGHT 1983 BY STEVEN MEUSE". This variant replaces "STEVEN" with "J.J.H." which may be the initials of the person who removed the crack vanity display.

**0F551A42 - RECOMMENDED**
* asimov/u4.zip/Ultima_IV_boot.dsk.gz
* Ultima IV - Quest of The Avatar (1985)(Origin)(Disk 1 of 4)[Fixed].dsk

This is the same file as 5F61BC21, truncated to standard 35 track length (143,360 bytes).

Note that MARVIN included this boot disk in his set. See the section on MARVIN SIDE A below.

**48F03B78**
* asimov/ultimaivnewdsks.zip/U4boot.dsk
* Ultima IV - Quest of The Avatar (1985)(Origin)(Disk 1 of 4).dsk

This variant was cracked by someone else. There are no vanity credits. The DOS tracks have been completely replaced with a version of David-DOS.

I list it alongside the HotRod cracks because the extracted files are identical except for these differences:
* INIT matches the 4am release, lacks vanity credit modification.
* "STEVEN" credit is intact, not vandalized.
* SUBS deviates only in how it calls the DOS RWTS routine (which makes sense, given that it has a different DOS).

This indicates to me it stems from the same retail edition.

**3A420F9E**
* Ultima IV - Side A BOOT (Cracked by Overbyte).dsk

Cracked by Overbyte, October 1985. Animated crack screen, vanity edits in the map area of the BGND art file. DOS is a unique variant. SUBS deviates to match DOS RWTS.

NOT RECOMMENDED for two reasons:
1. Music files are removed, and music driver code is zeroed. Attempting to activate a Mockingboard will freeze the game.
2. New game roster has swapped Mage and Shepherd; you'll confusingly recruit them from each other's towne. Also, Katrina is misnamed as "N".

I suspect both mods were introduced by Overbyte. Music may have been removed to make room for the animated vanity screen. Not sure what reason the NRST file was changed; maybe by mistake.

Remaining files have extra junk bytes appended but are otherwise identical to other NEWDSK_A variants.


### NUMERO_6

**5355FFAD**
* asimov/Ultima IV (version Numero 6).zip/UIV PROGRAM.dsk

Vanity edits are present. "SOFT-CRACKED BY NUMERO 6 (31 OCTOBRE 1985)" is added to INIT page and "Origins Systems" was replaced with "The Famous Numero 6" in the BGND art.

DOS is a unique variant with hi-res "jail bars" screen before anything else. Possibly used for all releases by this cracker. 

Other files on this disk are identical to NEWDSK_A. Since other disks from this set had changes, I believe this is a separate retail edition that simply had no modifications to this specific disk for the updated release.


### FOUR_AM

**165B2B0D**
* Ultima IV (4am crack) side A - Program.dsk

No vanity edits. DOS matches retail with minimal modifications, as documented by 4am. Preliminary analysis and partial disassembly shows that the retail DOS has mostly-intact Apple DOS 3.3 routines, with unused BASIC "SAVE" routines replaced with code used exclusively for copy protection.

Improvements, believed introduced by publisher:

* Exposition text when starting a new game has changed.
```
OLD: Settling back under the willow tree, you open the book to the Table of Contents.
NEW: Settling back under the willow tree, you open the book.
```
* Bug fix prevents X-it from balloon while in flight.
* Attacking an empty square now responds "WHAT?" instead of "NOTHING THERE". Text likely removed to make room for balloon fix; I confirm there were not enough spare bytes at the end of ULT4 memory region to fit the bytes needed to fix the X-it command.


### MARVIN

As stated in the text file included with this set, "This bundle contains an Ultima IV Boot disk from Asimov." He chose 0F551A42 from NEWDSK_A. Presumably he did not have access to tools for either cracking or making a .nib capture of his own disk.

We can only guess what his retail disk actually held. Probably not the one he chose, for these reasons:
* The others in his set are all different from NEWDSK_A.
* Those disks - which he claims are factory original - have incremental improvements upon FOUR_AM, so Marvin's must be newer.

If you choose to play the game with Marvin's set, I recommend using the 165B2B0D boot disk from FOUR_AM instead of the one he bundled, since it has additional improvements.


## SIDE B: Towne

This disk is in standard DOS 3.3 format, with no copy protection. Most game data are in standard DOS files. In tracks 1-16, each sector has conversation data for one NPC (256 total). These are only accessible directly by the DOS RWTS routine, not by any DOS file or Catalog entry.

### Flaws and Fixes

This is a fairly comprehensive itemization of which flaws were fixed in which editions.

| Edition     | Sell    | Rumor     | Presto    | Shamino  | Text      | Estro    | Look    |
|-------------|---------|-----------|-----------|----------|-----------|----------|---------|
| NEWDSK_A    |  *ORA*  |  *STONE*  |  *SORRY*  | *BLOCK*  |  *TYPO*   |  *REAS*  | *SEE A* |
| NUMERO_6    | **ADC** | **COLOR** | **GUESS** | *BLOCK*  |  *TYPO*   |  *REAS*  | *SEE A* |
| FOUR_AM     | **ADC** | **COLOR** | **GUESS** | **OPEN** | **PROOF** |  *REAS*  | *SEE A* |
| MARVIN      | **ADC** | **COLOR** | **GUESS** | **OPEN** | **PROOF** | **RESE** | **SEE** |

```
OLD: Sell-back code uses ORA ($0D) instruction to add gold. Full amount may not be awarded.
NEW: Sell-back code uses ADC ($6D) instruction to add gold. Full amount always awarded.
```
```
OLD: Rumor keyword in two of the pubs are "STONE" and "STONE".
NEW: Rumor keyword in two of the pubs are "BLACK" and "WHITE".
```
```
OLD: Presto's response to "No" is SORRY. Mistakenly lists Tremor as a Nightshade spell.
NEW: Presto's response to "No" is GUESS. Removed "Tremor" from his list of spells.
```
```
OLD: Shamino in Skara Brae is standing next to the Ankh, blocking access.
NEW: Shamino in Skara Brae is moved one square left, allowing access to the Ankh.
```
```
OLD: Typo in Lord British conversation: A KEY OF THREE PARTS CAN GE GAINED!
NEW: Typo in conversation is corrected: A KEY OF THREE PARTS CAN BE GAINED!

OLD: Consistently misspelled words: ALTER, PRINCIPAL, ACCEPT, INTELEGENCE, DOUBTFULL, BRAGGARD
NEW: Spelling corrected everywhere: ALTAR, PRINCIPLE, EXCEPT, INTELLIGENCE, DOUBTFUL, BRAGGART
```
```
OLD: Talk keyword for Estro is REAS, misspelled short form of "RESEARCH".
NEW: Talk keyword for Estro is RESE, corrected short form of "RESEARCH".
```
```
OLD: Generic prefix for response to "LOOK" is "YOU SEE A", causing repeated "A" for some NPCs.
NEW: Generic prefix for response to "LOOK" is "YOU SEE" without the redundant indefinite article "A".
```

Hash IDs of each edition's variants follow.

### NEWDSK_A

**659A76EB**
* Ultima IV - Quest of the Avatar (1985)(Origin)(Disk 4 of 4)(Town).dsk
* Ultima IV - Quest of the Avatar (cracked) (Towne) (Disk 3 of 4).dsk
* asimov/u4town.dsk.gz
* asimov/ultima_iv_town.dsk.gz

This disk image has harmless junk in the final sector, unused by the game.

**1EBA1DF5**
* Ultima IV - Quest of The Avatar (1985)(Origin)[a](Disk 4 of 4)(Town).dsk
* asimov/ultimaivnewdsks.zip

The final sector is zeroed out.

### NUMERO_6

**3A7B87C3**
* asimov/Ultima IV (version Numero 6).zip/UIV TOWNE.dsk

Damaged, not playable. Several sectors in the "TALK" tracks are filled with zeroes, including JULIA the Tinker. The rest of the disk is byte-wise identical to NEWDSK_A in some parts and to FOUR_AM in the rest.

Despite the damage, I believe the intact features on this disk constitute evidence of a unique retail pressing. Even though it comes from an unreliable set, it is the only one I've found with this exact combination of flaws and fixes. The Presto fix in particular seems extremely unlikely to have been introduced by anyone other than the publisher.

**8C4EB387**
* None.

I have not found any disk with this CRC-32 hash in the wild. This is the hash I get when replacing the damaged sectors with valid data from NEWDSK_A or FOUR_AM (the missing data is the same in both those editions). I have high confidence that someday we could discover an actual retail disk with this CRC-32 hash.


### FOUR_AM

**2323F5EA**
* Ultima IV (4am crack) side B - Towne.dsk


### MARVIN

**572E9510**
* asimov/Ultima4_original.zip/Towne.dsk


## SIDE C: Britannia

This disk is in standard DOS 3.3 format, with no copy protection. Most game data are in standard DOS files. In tracks 1-16, each sector has map data for a 16 x 16 region of the overworld (256 regions total). These are only accessible directly by the DOS RWTS routine, not by any DOS file or Catalog entry.

This disk also holds the saved game data. As such, it has the most variation among disk images.

One variant of the ROST file appears to be factory-authentic. Evidence supporting this idea:
* It is found on two different editions in identical form. Such coincidence would be incredible.
* The unused bytes in the name record for player slot 1 match the extra bytes in NRST. An active game overwrites these bytes with 0 when creating a new character as part of starting a new game.
* The game only uses 384 of this file's 512 bytes. On a disk with a player saved game, the 128 junk bytes that follow are taken from leftover memory. By contrast, in this variant of the file we find remnants of "BLOAD TEMP" and BSAVE TEMP" commands, not used by the game anywhere.
* Player one is named BRITISH.
* Despite recording only 9170 moves, the party has full avatarhood, all items, exactly 60 of each reagent. This strongly suggests it was used for QA testing.
* There are 0 members in PRTY, despite apparent player progress. This suggests it was deliberately zeroed before publication to masquerade as "No saved game on disk".


### NEWDSK_A

**2DBE613C - RECOMMENDED**
* Ultima IV - Quest of The Avatar (1985)(Origin)[a](Disk 2 of 4)(Britania).dsk
* asimov/ultimaivnewdsks.zip/U4brit.dsk

This has the factory pristine saved game.
> 00009170 moves, party size 0, Mage named BRITISH

**DCB4024A**
* Ultima IV - Quest of The Avatar (1985)(Origin)[cr](Disk 2 of 4)(Britania).dsk
* Ultima IV - Quest of the Avatar (cracked) (Britannia) (Disk 1 of 4).dsk
* asimov/u4brit.dsk.gz

Contaminated with a saved game; otherwise identical.
> 00022725 moves, party size 2, Tinker named ILNIC

**A260FDDC**
* asimov/ultima_iv_br.dsk.gz

Oversized by 1 track (4096 bytes, total file size 147,456 bytes), all filled with zeroes.

Contaminated with a hacked saved game.
> 00010318 moves, party size 8, MARIAH as a bard, IOLO as a mage.
> Clearly hex edited. No legitimate playthrough could produce STR DEX INT = $FF. These are BCD encoded values, max $99 expected and max $50 through ordinary play.

Also DAMAGED: 2 corrupt bytes in bay water at G'N"/G'L" (Track 6 / Sector 6) - [02 00] instead of [01 01]

**BCEEA6A3**
* asimov/ultima_iv_br.dsk

This is the same file as A260FDDC, truncated to standard 35 track length (143,360 bytes).

**1407B871**
* Ultima IV - Quest of The Avatar (1985)(Origin)(Disk 2 of 4)(Britania)[Fixed].dsk
* asimov/u4.zip/Ultima_IV_br.dsk.gz

This is the same file as BCEEA6A3, with the TLST file zeroed (temporary list of world objects cached for persistence when entering Townes and Dungeons).


### NUMERO_6

**E1A47378**
* asimov/Ultima IV (version Numero 6).zip/UIV BRITANNIA.dsk

Contaminated with a saved game; otherwise identical to 2DBE613C.
> 00008982 moves, party size 1, Bard named THE UNLOCKER


### FOUR_AM

**F4D69A6E**
* Ultima IV (4am crack) side C - Britannia.dsk

Contaminated with a saved game; otherwise identical to 2DBE613C.
> 00039274 moves, party size 5, Paladin named SIR RAMBO


### MARVIN

**342BBBEA**
* asimov/Ultima4_original.zip/Britannia.dsk

This has the factory pristine saved game.
> 00009170 moves, party size 0, Mage named BRITISH

Improvements, believed introduced by publisher:
```
OLD: Lord British gives first HELP response whenever thousands-place of move counter is 0 (rollover every 10,000).
NEW: Lord British gives first HELP response only while move counter is < 1000, no rollover.
```
```
OLD: Lord British says "MOONGLOW ON DAGGER ISLE" which isn't accurate.
NEW: Lord British says "MOONGLOW ON VERITY ISLE" which matches the printed map.
```


## SIDE D: Underworld

This disk is in standard DOS 3.3 format, with no copy protection. Most game data are in standard DOS files. In tracks 1-11, each sector has data for one dungeon room (16 each for 7 dungeons, plus 64 for the Abyss). These are only accessible directly by the DOS RWTS routine, not by any DOS file or Catalog entry.

### NEWDSK_A

**697AF9D3**
* Ultima IV - Quest of the Avatar (1985)(Origin)(Disk 3 of 4)(Dungeon).dsk
* asimov/ultima_iv_under.dsk.gz

Damaged, many zero sectors. Unplayable.

**3A85EBCD**
* Ultima IV - Quest of The Avatar (1985)(Origin)[cr](Disk 3 of 4)(Dungeon).dsk
* Ultima IV - Quest of the Avatar (cracked) (Underworld) (Disk 4 of 4).dsk
* asimov/u4dung.dsk.gz

Nearly perfect. Harmless junk bytes in final sector.

**4B0F3F9F - RECOMMENDED**
* Ultima IV - Quest of The Avatar (1985)(Origin)[a](Disk 3 of 4)(Dungeon).dsk
* asimov/ultimaivnewdsks.zip/U4under.dsk

Zeros in final sector. Believed to be a perfect retail image, since it matches 4am exactly.

**82A8302F**
* asimov/Ultima IV - Side B TOWN (Cracked by Overbyte).dsk

Misnamed. This is a Dungeon disk, not a Towne disk.

Damaged: dungeon 0 room 8 corrupted.


### NUMERO_6

**4B0F3F9F**
* asimov/Ultima IV (version Numero 6).zip/UIV UNDERWORLD.dsk

Identical. No change when this retail edition was updated.


### FOUR_AM

**4B0F3F9F**
* Ultima IV (4am crack) side D - Underworld.dsk

Identical. No change when this retail edition was updated.


### MARVIN

**57F5639A**
* asimov/Ultima4_original.zip/Underworld.dsk

Improvements, believed introduced by publisher:
* Fixed eastern exit in Covetous room 11 and player starting positions in Hythloth room 7.
* Added missing down-ladder in Wrong level 7. Ascending from Altar of Love is no longer a one-way trip.



# Remastered editions

There is no need to identify the fan-remastered releases by CRC-32, nor to enumerate them here. Each has the version number embedded in the program; press "T" during startup to see it.

Those versions and their release dates are kept public in this github repository: 
https://github.com/sean-gugler/u4remasteredA2/
