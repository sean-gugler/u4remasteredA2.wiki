This document details all the modifications introduced by the [Ultima IV Remastered project](https://github.com/sean-gugler/u4remasteredA2). Only deviations from the retail published edition are covered here. To learn more about UN-modified behaviors I encourage you to examine the project's source code and the comments within.

WARNING: Parts of this document contain gameplay SPOILERS!

NOTE: I've chosen to style "Mockingboard" without a capital "B"—even though several other writers style it as "MockingBoard"—because that is how it is styled on a [disk label](https://archive.org/download/sweet-micro-systems-mockingboard-presents-holiday-music/Diskette%20Label.jpeg) published in 1984 by Sweet Micro Systems themselves, creators of the Mockingboard.

Patching code in source vs. binary
----------
The original source for this game is not available. Many of the modifications shown here were initially made years ago to the C64 version of the binary program itself by MagerValp, first in his "Gold" edition and later in his "Remastered" edition. Binary patches had to be very careful not to add or remove bytes, as that would cause problems with Jump and Branch instructions elsewhere in the program.

Since I have reconstructed full assembly source that can replicate the entire game, I found it more expedient (and byte-saving) in many cases to simply alter the source in-place and recompile, allowing Jump and Branch instructions to be recalculated by the assembler. The byte saving was necessary due to the tighter memory constraints imposed by the presence of Apple DOS, which wasn't an issue on the C64 where there was plenty of unused memory to fit the patches and trainers. However, this means that any binary-patching mods you may find elsewhere will not work properly with this edition. I encourage you instead to fork the project and re-implement those mods in the source.

Patching binary data
----------
Some game files consist of resource data, not 6502 Assembly code. These files can be patched with '.prg.patch' files in this project.

The offsets listed in these patch files are relative to the .PRG files that are generated while building this project. These offsets will be different from what you'd find by inspecting the byte streams directly on the Apple II, as you can see in this comparison:

* `[ADDRESS][LENGTH][DATA...]` on Apple disk
* `[ADDRESS][DATA...]` in project .PRG file
* `[DATA...]` in Apple memory

Apple DOS 3.3 includes both the 2-byte load address and the 2-byte length of the data as the first 4 bytes of the on-disk byte stream. So if you're browsing with a sector editor, you need to add 2 to the offsets listed in my patch files.

When extracted to a modern file system, the 2-byte load address is retained but the length is omitted, being implicit in the file size. This is done to make it easy for viewing in [Regenerator 1.7](https://csdb.dk/release/?id=149429) which expects this file format for .PRG files.

Once loaded in Apple II memory, only the data is present. The address and length are both implicit. So if you're browsing memory with a debugger, you need to subtract 2 from the offsets listed in my patch files.

Save Compability
----------
The file format for saved games is preserved. The Britannia disk for the "remastered" edition and the retail edition can be freely exchanged, even while the game is running. The one exception is a game saved in the dungeon: the retail edition did not support dungeon saving, so it will improperly interpret that file and behave erratically if you attempt to load it.


OVERVIEW OF CHANGES
----------
**KEY:**
- (M) = ported to Apple from MagerValp's C64 edition
- (G) = implemented by Gugler, his own discovery
- (E) = implemented by Gugler, from external report

### Critical Bugs
- (M) Stack overflow if attacked by wandering monsters.
- (M) Stack overflow if attacked by bridge trolls.
- (M) Stack overflow if entire party is killed.
- (G) Stack overflow every moongate jump.
- (G) Stack overflow using Ztats during combat.
- (G) Stack overflow using Z-down spell at bottom of dungeon.
- (G) Stack underflow if characters attempt to take different exits from dungeon room.
- (G) Morning after inn wakes sleeping characters with invalid status 'A'.
- (G) Crash in healer if refuse to donate blood while elevated in sacrifice.
- (E) Stack overflow if kicked out of Codex.

### Other Errors
- (M) Some dungeon rooms lack proper entry placements.
- (M) Hythloth can be entered but not exited.
- (M) Boarding a ladder-up spawns a frigate on the surface.
- (M) Entering towne while in a balloon should not be allowed.
- (M) Lord British "HELP" repeats early-game text every 10,000 moves.
- (M) Thevel behaves as a regular "Joe", his valuable hints are inaccessible.
- (M) Shrines never give the 2- and 3-cycle hints.
- (M) Gate guards at Serpent's Hold behave as if they were Baron Sentri.
- (M) Chests dropped by townespeople can be attacked.
- (G) Chests dropped by townespeople can be talked to.
- (G) Cannot talk to the healer in Serpent's Hold castle.
- (G) Enemy strength for non-monsters was calculated wrong.
- (G) NPC questions worded as humility tests were not flagged to affect virtue.
- (G) Wrong virtue rewarded for donating gold.
- (G) Balloon can land on illegal terrain by quitting game and rebooting.
- (G) Player can be attacked by bridge trolls while drifting across in the balloon.
- (G) Completion of skull quest grants awards to wrong area of memory.
- (G) Using skull in dungeon only immobilizes wandering monsters, doesn't kill them.
- (G) Skull use in battlefield should affect combatants, not clear outer world of wandering monsters.
- (G) Skull cannot be used in *any* dungeon rooms; fixed to behave normally except in abyss, where it is disallowed entirely.
- (G) Packed image corrupted if header happens to end on page boundary (did not occur with retail alignment).
- (G) Mockingboard activation menu disables second card if first one is invalid.
- (G) New music doesn't fully initialize every channel.
- (G) Demo music silently overruns table until Mockingboard is activated.
- (G) Dismounting horse in certain townes causes a random NPC to vanish.
- (E) Two ladders in dungeon "Wrong" are mis-matched.
- (G) Dungeon "Covetous" has a room whose east exit is obstructed.
- (G) Cooldown timer for Hawkwind's virtue reward should match timer for shrine.
- (E) Cooldown timer for reagent searches should not reset when search finds non-reagents.

### Cosmetic Mistakes
- (M) Combat animations are erratic for certain types of foe.
- (M) Spelling, capitalization, and grammar.
- (G) Katrina prints both excuses if virtue is too low ("Thou art not humbleexperienced enough").
- (G) Ztats display of 3-part key is truncated if you have bell or book but not candle.
- (G) Ankh doesn't immediately update after attacking townsfolk and losing virtues.
- (E) Lord British says Moonglow is on the wrong island.
- (E) The conversational response to "LOOK" has a redundant word.
- (E) After donating blood, healer's name always becomes "Pendragon".

### Enhancements
- (M) Allow quit-&-save in dungeon.
- (M) Select an active character in combat for faster exploration in dungeon rooms.
- (M) Trainer menu to optionally enable cheat codes.
- (M) Trainers for free items.
- (M) Trainer to steer the balloon.
- (M) Trainer to avoid combat.
- (M) Trainer to enable rapid movement around the world.
- (M) Trainer to disable the idle "pass" timer.
- (M) Trainer to ask confirmation before exiting a towne.
- (G) Buy-back weapon at half price doesn't carry the hundreds place (optional fix with trainer).
- (G) Library shelf lettering makes one puzzle somewhat awkward.
- (G) Gender question did not support non-binary; add a neutral symbol.
- (G) Campfire behaves more sensibly in combat.
- (G) Ctrl+V turns music on and off during play, if Mockingboard was activated in pre-game Options menu.
- (E) Support IIgs with Mockingboard cards.
- (G) Support slotted Mockingboard model 4C on Apple //c

### Space Optimizations
- (G) Duplicate code to calculate distance
- (G) Unused code to fetch tile from world cache
- (G) Unused code for Lord British to revive dead player
- (G) Consolidate walk routines
- (G) Duplicate "print digit" routine
- (G) In-line "get sign" routine
- (G) Redundant zero check getting player number
- (G) Consolidate incrementers for gold and experience 
- (G) Convert terrain check from if/else-if series into table lookup
- (G) Simplify water check result
- (G) Redundant code in random-modulo
- (G) Combine duplicate terrain checks
- (G) Simplify terrain check result
- (G) Convert attack sprite from if/else-if series into table lookup
- (G) Math optimizations

### Discarded Changes
- (G) Auto-resurrect the main player.
- (G) Enforce limit on character-class foes.
- (G) Steed can be attacked in towne.


***
# CRITICAL BUGS

***
## Stack overflow if attacked by wandering monsters.

### Symptom
Being attacked on the world map allocates memory on the stack that it does not release. Eventually the stack may run out of space, resulting in a crash.

### Analysis
The 'player_attacked' routine is entered by JSR. If it decides the player gets attacked, it aborts the calling frame and exits via JMP 'do_attack'.

While it does already pop the calling frame, it neglects to honor the fact that the caller 'mobs_act' is ALSO entered by JSR from 'cmd_done'. At the moment of aborting, the callstack is TWO frames deep. We must add an additional pop to prevent leaking a frame on the stack.

```
cmd_done:
[...]
$63DB: 20 B5 6B            JSR check_water_hazards
$63DE: 20 2E 66            JSR spawn_monsters
$63E1: 20 7A 67            JSR mobs_act         <--- FRAME 1
$63E4: 20 B5 6B            JSR check_water_hazards


mobs_act:
$677A: A5 0B               LDA game_mode

$677C: C9 01               CMP #mode_world
$677E: D0 03               BNE :+
$6780: 4C 92 67            JMP mobs_act_world ; <-- JMP[W], still FRAME 1

$6783: C9 02       +       CMP #mode_towne
$6785: D0 03               BNE :+
$6787: 4C E8 69            JMP mobs_act_towne ; <-- JMP[T], still FRAME 1
[...]

mobs_act_world:
[...]
$67A2: A2 07               LDX #object_mobs_max
$67A4: BD 60 EE    @next   LDA object_tile_type,X
[...]
$67BF: 20 D3 67            JSR mob_world_take_turn ; <-- FRAME 2[W]
[...]
mob_world_take_turn:
[...]
$67DE: 20 2C 6D            JSR manhattan_dist_foe
$67E1: C9 02               CMP #$02
$67E3: B0 28               BCS check_range
player_attacked:
[...]
$67E8: 20 21 08            JSR j_primm
$67EB: 8D C1 D4 D4 [...]   .BYTE "ATTACKED BY"
$67F9: 20 4A 84            JSR print_attacker_name
[...]
$6808: 68                  PLA     ; <-- POP FRAME 2, lo byte
$6809: 68                  PLA     ; <-- POP FRAME 2, hi byte
$680A: 4C 63 47            JMP do_attack


mobs_act_towne:
[...]
$69F8: BD C0 EE            LDA npc_movement_ai,X
$69FB: F0 2D               BEQ @no_move
$69FD: 30 18               BMI @toward_player
[...]
@toward_player:
$6A17: 20 58 6D            JSR manhattan_dist_towne
$6A1A: C9 02               CMP #$02
[...]
$6A27: 20 E5 67            JSR player_attacked    ; <-- FRAME 2[T]
```

### Fix
The correct fix is to pop an additional frame before exiting via JMP.

```
$6806: 68                  PLA     ; not returning from JSR in "mobs_act" (world or towne)
$6807: 68                  PLA     ; 
$6808: 68                  PLA     ; BUGFIX: not returning from JSR in "cmd_done" either
$6809: 68                  PLA     ; 
$680A: 4C 63 47            JMP do_attack
```

***
## Stack overflow if attacked by bridge trolls.

### Symptom
Being attacked by bridge trolls allocates memory on the stack that it does not release. Eventually the stack may run out of space, resulting in a crash.

### Analysis
At the end of each player turn, the routine 'tile_effect' is entered by JSR. Effects from lava, swamp, magic fields, dungeon traps, and wind are applied at this time, all exited by RTS.

This routine also checks whether a player is standing on a bridge on the world map. There is a random chance to be attacked by trolls at this time. In this case, the routine is exited by JMP 'init_combat', aborting the ordinary turn sequence. It neglects to pop the call frame, though.

### Fix
The correct fix is to pop one frame before exiting via JMP.

```
tile_effect:
[...]
$641A: 20 21 08            JSR j_primm
$641D: 8D C2 D2 C9 [...]   .BYTE "BRIDGE TROLLS!"
[...]
$643E: 68                  PLA     ; BUGFIX
$643F: 68                  PLA     ; BUGFIX
$6440: 4C A1 6F            JMP init_combat
```

***
## Stack overflow if entire party is killed.

### Symptom
The code file "SAVE" is run whenever no party members are left alive, followed by a JMP to 'cmd_done'. No accommodation is made for how deep the current call stack might be, so those frames remain on the stack, never unpopped. Eventually the stack may run out of space, resulting in a crash.

### Analysis
There are several situations that can result in a total party kill (TPK) event; pretty much any time damage is applied. It is therefore very difficult to know exactly how many call frames should be popped. Here are some of the known situations, which vary from 1 to 4 frames deep:

* check_water_hazards > enter_whirlpool > damage_party, "thy ship sinks"
* check_water_hazards > enter_twister > damage_party, "thy ship sinks"
* mobs_act > mob_world_take_turn, fire_cannon_pirate > damage_party, "thy ship sinks"
* mobs_act > mob_world_take_turn > fire_red_missile > damage_party, "thy ship sinks"
* cmd_done > anyone_awake, all dead
* cmd_done, next_turn > anyone_awake, all dead

Rather than spend the effort to unwind the stack, we can take advantage of the knowledge that 'cmd_done' is the top-most frame from which nothing ever RTS, and simply reset the stack to be completely empty.

### Fix
Setting the stack register to $FF puts it all the way at the bottom. There is no "load S" instruction, but we can load X and transfer directly from X to S.

```
src/patchedgame/program/ULT4.s

$84BF: A9 02               LDA #disk_britannia
$84C1: 20 42 08            JSR j_request_disk
$84C4: 20 1B 08            JSR j_primm_cout
$84C7: 84 C2 CC CF [...]   .BYTE "BLOAD SAVE,A$8800"
$84DB: 20 00 88            JSR $8800
$84DE: A9 01               LDA #music_explore
$84E0: 20 20 03            JSR music_ctl
$84E3: A2 FF               LDX #$FF    ; BUGFIX
$84E5: 9A                  TXS         ; BUGFIX
$84E6: 4C 75 63            JMP cmd_done
```

***
## Stack overflow every moongate jump.

### Symptom
Entering a moongate allocates memory on the stack that it does not release. Eventually the stack may run out of space, resulting in a crash.

### Analysis
The moongate subroutine 'check_enter_moongate' first checks whether a moongate is present in the target tile. If not, it returns with RTS, but if so, it teleports and continues with 'JMP cmd_done', leaking the return address on the stack. The special shrine teleport also leaks in the same way.

It is correct to treat this as the tail section of a proper subroutine, rather than always exiting via JMP, because movement by galloping horse needs to call it twice. For example, the routine for moving west is shown here:

```
$4476: A5 14               LDA horse_mode
$4478: F0 06               BEQ :+   ; if not galloping, skip extra move
$447A: 20 B6 44            JSR @try_move
$447D: 20 4B 08            JSR j_update_view
$4480: 20 B6 44    +       JSR @try_move
$4483: 4C 75 63            JMP cmd_done
```
Game design further dictates that the second 'try_move' be skipped if the first one enters a moongate. Rather than patching code for all four directional movements to conditionally branch, it is simpler to just patch the common moongate routine to pop and discard the return address before JMP when teleporting.

### Fix
After the routine determines there is a moongate, it is committed to teleporting and we know it must exit with JMP instead of RTS. The next step, which determines whether it is a gate-to-gate jump or entry into a shrine, can be re-written to use fewer bytes, making room for the stack pop.

Since not every phase pair is possible (Trammel is never 3 when Felucca is 6, for example), we find that `Trammel * 2 + Felucca == 12` if and only if both are 4.
```
src/patchedgame/program/ULT4.s

ORIGINAL
$877A: A5 12               LDA moon_phase_trammel
$877C: C9 04               CMP #$04
$877E: D0 1A               BNE gate_to_gate
$8780: A5 13               LDA moon_phase_felucca
$8782: C9 04               CMP #$04
$8784: D0 14               BNE gate_to_gate

PATCHED
$8780: 68                  PLA 
$8781: 68                  PLA 
$8782: A5 12               LDA moon_phase_trammel
$8784: 0A                  ASL     ;implicit CLC
$8785: 65 13               ADC moon_phase_felucca
$8787: C9 0C               CMP #$0C
$8789: D0 14               BNE gate_to_gate
```

Bonus savings: the new routine is 1 byte smaller than the original.

***
## Stack overflow using Ztats during combat.

### Symptom
Using the Ztats command during combat allocates memory on the stack that it does not release. Eventually the stack may run out of space, resulting in a crash.

### Analysis
The "Ztats" routine begins at $5E00, as listed in the alphabetic command table. Like most other commands, it is entered by JMP and exits by 'JMP cmd_done'.
```
src/patchedgame/program/ULT4.s

cmd_table:  [...]
$4265: 00 5E               .WORD cmd_ztats

cmd_ztats:
$5E00: 20 21 08            JSR j_primm
$5E03: DA F4 E1 F4 F3 A0 E6 EF F2 AD 00   .BYTE "Ztats for-"
$5E0E: 20 5D 08            JSR j_getplayernum
[...]
zstats_for_player:
$5E1F: 20 69 08            JSR j_clearstatwindow
$5E22: 20 5D 63            JSR save_cursor
[...]
```
During combat, a separate command table is used. This one enters the same routine but at a slightly later point ($5E1F) to skip asking which player. It enters via JSR to append an epilogue that changes the exit JMP to 'combat_cmd_done', but this logic is flawed in two ways: 1) since Ztats has no RTS, JSR pushes an address that is never popped; 2) since it never returns here, the epilogue is never called.
```
combat_cmd_table:  [...]
$78B7: CB 7D               .WORD combat_cmd_ztats

combat_cmd_ztats:
$7DCB: 20 21 08            JSR j_primm
$7DCE: DA F4 E1 F4 F3 8D 00   .BYTE "Ztats"
$7DD5: 20 1F 5E            JSR zstats_for_player  ; NEVER RETURNS
$7DD8: 20 45 08            JSR j_update_status    ; DEAD CODE [1]
$7DDB: 20 F2 84            JSR invert_player_name ; DEAD CODE [2]
$7DDE: 4C 1E 72            JMP combat_cmd_done    ; DEAD CODE [3]

```
The second flaw is harmless because it turns out this epilogue is unnecessary. The Ztats routine itself calls those two JSR's in its own epilogue, so they are not missed; furthermore, the regular 'cmd_done' already delegates to 'combat_cmd_done' when it detects combat mode is active.
```
quit_view:
$5FD1: 20 69 08            JSR j_clearstatwindow
$5FD4: 20 45 08            JSR j_update_status    ; [1]
[...]
$5FDF: 20 F2 84            JSR invert_player_name ; [2]
$5FE2: 4C 75 63    @done   JMP cmd_done

cmd_done:
$6375: 20 9B 84            JSR anyone_awake
$6378: A5 0B               LDA game_mode  ;combat modes are all negative numbers (high bit $80 set)
$637A: 10 03               BPL :+
$637C: 4C 1E 72            JMP combat_cmd_done    ; [3]
```

### Fix
The simplest fix is a one-byte patch to replace JSR with JMP and avoid pushing anything unnecessary onto the stack.
```
$7DD5: 4C 1F 5E            JMP zstats_for_player  ; NEVER RETURNS
```

***
## Stack overflow using Z-down spell at bottom of dungeon.

### Symptom
Casting this spell when the player is already at the bottom level of a dungeon allocates memory on the stack that it does not release. Eventually the stack may run out of space, resulting in a crash.

### Analysis
All exit conditions from this command handler lead to either JMP $41D0 (done) or JMP $4EEB (failed), except in the case identified above in which JSR is erroneously used.

This seems like a simple clerical error.

### Fix
The correct fix is a one-byte patch to replace JSR with JMP.
```
src/patchedgame/program/ULT4.s

spell_z_down:
[...]
$4E2E: 20 EB 4E            JSR $4EEB  ;MISTAKE
$4E2E: 4C EB 4E            JMP $4EEB  ;FIX
```

***
## Stack underflow if characters attempt to take different exits from dungeon room.

### Symptom
In a dungeon room, all players must use the "same exit". It is not allowed for one character to exit north if another has already exited west, for example. If that is attempted, the rejection logic unnecessarily releases memory from the stack. Eventually the stack may have nothing left to release, resulting in a crash.

### Analysis
Rejecting a move means "aborting" the command routine. Instead of RTS, which would allow the caller to proceed with the rest of the logic for that command, the rejection pops the return address off the stack and jumps directly to the command's end.

However, the combat 'try_move' handler at $7923 is not entered via JSR, and does not exit via RTS at any time. It has multiple exit points for various conditions such as "SLOW PROGRESS", normal movement, or fleeing. Each one exits by 'JMP combat_cmd_done'. It is therefore unnecessary and incorrect for the abort to pop anything off the stack. Possibly this logic was leftover from an earlier draft, in which the message display may once have been a JSR subroutine, but this is not the case in the final retail edition.
```
src/patchedgame/program/ULT4.s

$7A03: 68                  PLA 
$7A04: 68                  PLA 
$7A05: 20 21 08            JSR j_primm
$7A08: [...]               .BYTE "ALL MUST USE THE SAME EXIT!"
$7A25: A9 01               LDA #sound_blocked
$7A27: 20 54 08            JSR j_playsfx
$7A2A: 4C 1E 72            JMP combat_cmd_done
```

### Fix
Simply remove both PLA instructions, or replace them with NOP.
```
$7A03: EA                  NOP 
$7A04: EA                  NOP 
```

***
## Morning after inn wakes sleeping characters with invalid status 'A'.

Also known as "A is for Zombie".

### Symptom
Any character that is already sleeping (with status 'S') before resting at an inn acquires the undefined status 'A' upon waking. This effectively removes them from play.

### Analysis
Status code 'A' might be a relic from an earlier design when the opposite of Sleeping could have been Awake. This is pure conjecture, but it seems plausible that "Awake" was changed mid-development to "Good" as a more general term for neither sleeping, poisoned, nor dead.

In the final design, status 'A' has no meaning. Such a player is neither dead nor alive; the subroutine that checks "is alive" looks explicitly for status 'G', 'S', or 'P'. That player cannot be hurt because damage routines only affect alive players. They don't even appear in combat because only alive players are placed on the field. Neither will the presence of a zombie prevent a TPK (total party kill) event, since that code also checks if any players are alive.

The zombie player cannot be brought back to normal by any mundane magic; the spells for "Awake", "Cure", and "Resurrect" check for 'S', 'P', and 'D' status, respectively. Only a visit to Lord British will restore this player to status 'G', since that routine affects all players except those that are dead (status 'D') ... and zombies are not dead.

### Fix
The inn should replace 'S' status with 'G' instead of 'A'. This is simple to achieve with a 1-byte patch.
```
src/patchedgame/towne/SHP6.s
$8A65: 20 B2 8E            JSR is_alive
$8A68: 30 25               BMI @skip
$8A6A: A0 12               LDY #player_status
$8A6C: B1 FE               LDA (ptr1),Y
$8A6E: C9 D3               CMP #'S'
$8A70: D0 04               BNE @recover_hp
$8A72: A9 C1               LDA #'A'   ; <-- 'G', $C7
$8A74: 91 FE               STA (ptr1),Y
```

***
## Crash in healer if refuse to donate blood while elevated in sacrifice.

### Symptom
When you have enough sacrifice points, and enough health points, talking with a healer shop will prompt you to donate blood. If you refuse, the game will very likely crash.

### Analysis
There is code missing from the end of the SHP5 file. It is present in the disk sector, but the file length value is truncated.

It is not clear to me whether the retail edition actually shipped like this, or if it was an errant value that emerged when capturing the disk contents into modern media storage or when disabling the copy protection with 4am's toolset. Fortunately the missing data was easily found, and could be restored painlessly.

### Fix
The restored code looks like this:

```
@lost_an_eighth:
$8EBF: 20 21 08            JSR j_primm
$8EC2: 8D D4 C8 CF         .BYTE $8D, "THO"
$8EC6: D5 A0 C8 C1         .BYTE "U HA"
$8ECA: D3 D4 A0 CC         .BYTE "ST L"
$8ECE: CF D3 D4 8D         .BYTE "OST\n"
; truncated here
$8ED2: C1 CE A0 C5         .BYTE "AN E"
$8ED6: C9 C7 C8 D4         .BYTE "IGHT"
$8EDA: C8 A1 8D 00         .BYTE "H!\n", 0
$8EDE: A4 D9               LDY zp_save_reg
$8EE0: A9 99               LDA #$99
$8EE2: 4C B0 8E            JMP @continue
```


***
## Stack overflow if kicked out of Codex.

### Symptom
There are only two exit conditions from the Codex: pass all the tests and win the game, or fail any single test and be returned to the surface. Failing a test leaves memory on the stack. Eventually the stack may run out of space, resulting in a crash.

### Analysis
It is actually entering the Codex that causes this memory to be lost, not the failing of the tests.

The version of DOS 3.3 included with Ultima IV leaves 2 call frames on the stack whenever the "BRUN" command is used. There are a few files loaded and run in this fashion:

* *BOOT* - does not pop the frames.
* *NEWGAME* - does not pop the frames.
* *ULT4* - does not pop the frames.
* *END* - does not pop the frames.
* *HELP* - pops the frames upon entry.
* *LORD* - pops the frames when entered from HELP, which uses BRUN LORD. Does not pop frames when entered from ULT4, which uses BLOAD LORD.

LORD is the most interesting case. Here are the relevant entries:
```
src/patchedgame/britannia/LORD.s

;Entry point from HELP via BRUN
$8800: 68                  PLA 
$8801: 68                  PLA 
$8802: 68                  PLA 
$8803: 68                  PLA 
$8804: 4C 8F 89            JMP next_question
;Entry point from ULT4 via BLOAD, JSR
$8807: A5 15               LDA player_has_spoken_to_lb
$8809: D0 05               BNE @check_alive
$880B: E6 15               INC player_has_spoken_to_lb
$880D: 4C D1 96            JMP lb_intro

src/patchedgame/britannia/HELP.s
return_to_main_conv
$90EF: A9 00               LDA #music_off
$90F1: 20 20 03            JSR music_ctl
$90F4: 20 1B 08            JSR j_primm_cout
$90F7: 84 C2 D2 D5 [...]   .BYTE "BRUN LORD,A$8800"

src/patchedgame/program/ULT4.s
$5B62: 20 1B 08            JSR j_primm_cout
$5B65: 84 C2 CC CF [...]   .BYTE "BLOAD LORD,A$8800"
$5B79: A9 C2               LDA #music_British
$5B7B: 20 20 03            JSR music_ctl
$5B7E: 20 07 88            JSR talk_lord_british
```

### Fix
The BOOT, NEWGAME, and ULT4 files are only run once each. Since these cannot accumulate and present no risk of overflow, I left them alone.

The HELP and LORD files correctly clean themselves up already.

The END file is the only one needing adjustment. The correct solution is to pop the extraneous frames immediately upon entry. Each frame is a 16-bit address, so it takes two 8-bit pop instructions per frame.

```
src/patchedgame/underworld/END.s

;BUGFIX prepended
$8800: 68                  PLA 
$8801: 68                  PLA 
$8802: 68                  PLA 
$8803: 68                  PLA 
;proceed with original entry code
$8804: 2C 8B C0            BIT hw_LCBANK1
$8807: 2C 8B C0            BIT hw_LCBANK1
$880A: 20 1B 08            JSR j_primm_cout
$880D: 84 C2 CC CF [...]   .BYTE "BLOAD CSTRING,A$4000"
```


***
# OTHER ERRORS

***
## Some dungeon rooms lack proper entry placements.

### Symptom
There are two scripted encounter rooms in Destard and two more in Hythloth where the players all start in the upper-left of the screen. This only happens when entering from specific directions.

### Analysis
Let's have a look inside the data format for dungeons.

#### Dungeon Maps
There are 8 dungeons in Ultima IV. Their maps are in files DNG0 through DNG7. Each byte within these files represents a location in the dungeon. Geometrically, each level is topologically toroidal—more simply conceived as a grid with "wrap-around" connectivity on every edge. Since the repeat cadence for both X and Y axes is 8 units for every level in every dungeon, each level can be represented by a simple 8x8 rectangular patch of the infinitely-tiled plane.

Since there are 8 levels of size 8x8 in every dungeon, each file size is $0200 (512 = 8x8x8). In memory this gets loaded to address range $0800 - $09FF. (Note, the temporary .PRG files made when building this project will have two extra bytes at the beginning to specify the load address.)

For example, here are the final 64 bytes of DNG2 (Destard), which represent the bottom level (7):
```
$09C0: F0 00 C0 00 F0 00 F0 F0 
$09C8: F0 00 DD 00 F0 00 00 00 
$09D0: F0 00 C0 00 F0 F0 F0 00 
$09D8: F0 00 DE 00 00 10 F0 00 
$09E0: F0 00 00 00 F0 E0 F0 00 
$09E8: F0 F0 F0 F0 F0 10 F0 00 
$09F0: F0 00 00 00 F0 F0 F0 00 
$09F8: F0 00 DC 00 E0 00 F0 DF
```

$F0 is a wall, $00 an empty hallway, and $Dn an encounter room, where 'n' is one of the sixteen possible scripted encounter rooms per dungeon. We can see four rooms in the above data: $DD, $DE, $DC, and $DF.

#### Room Maps
Each room stores its detail data as a raw sector on the Underworld disk. Conveniently, the disk format of Apple DOS 3.3 uniformly has 16 sectors on every track, and there are 16 rooms per dungeon; so the track/sector location assigned to each room is simply its dungeon number and room number, respectively. (__Exception__: The Abyss has 16 rooms every 2 levels, for a total of 64 rooms occupying tracks $7 through $A.)

For example, the 256-byte data for Destard ($2) room $D occupies Track $2, Sector $D. In the uncompressed `u4underworld.do` file (or the complete `DNG.bin` track dump generated by this project's Makefile), you'll find that data at offsets $2D00-$2DFF. In memory each room gets loaded to address range $0200-$02FF.

The first half of the data specifies the initial placements of changeable things: secret triggers, monsters, and players. Since the players may enter from any of four directions, there are four separate tables for them.
```
$0200: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  4 secret triggers, 4 bytes each
$0210: 00 00 00 00 00 C4 94 94 9C C4 C4 C4 C4 9C C4 9C  up to 16 monsters
$0220: 00 00 00 00 00 01 06 05 02 08 09 03 08 01 08 03  monster X coord
$0230: 00 00 00 00 00 02 04 06 01 07 08 07 01 09 03 03  monster Y coord
$0240: 05 04 06 05 04 06 04 06 02 02 02 01 01 01 00 00  players entering from North
$0250: 07 08 09 09 09 0A 0A 0A 05 05 05 04 06 05 04 06  players entering from East
$0260: 05 06 04 05 06 04 06 04 08 08 08 09 09 09 0A 0A  players entering from South
$0270: 03 02 01 01 01 00 00 00 05 05 05 06 04 05 06 04  players entering from West
[...]
```
Each player table lists the X coordinates for each player followed by the Y coordinates. For example, if the party enters this room from the east, the 3rd party member will be placed on the screen at X,Y coordinate 09,05:
```
        1  2  3  4  5  6  7  8  player slot
$0250: 07 08 09 09 09 0A 0A 0A  X coordinate
$0258: 05 05 05 04 06 05 04 06  Y coordinate
```

The second half of the room data contains the terrain map. Map size is 11x11 = 121, so 7 of the available 128 bytes are leftover at the end,  unused. Like the monster table, values in this data are indices into the master sprite sheet. For example, $04 is grass, $16 is hexagonal floor tile, and $39 is a rocky wall.
```
$0280: 39 39 39 7F 16 16 16 7F 39 39 39 
$028B: 39 04 04 04 04 04 04 04 04 04 39 
$0296: 39 04 7C 7B 04 04 04 7C 7B 04 39 
$02A1: 7F 04 04 04 04 04 04 04 04 04 7F 
$02AC: 16 04 7C 7B 04 04 04 7C 7B 04 16 
$02B7: 16 04 04 04 04 04 04 04 04 04 16 
$02C2: 16 04 7C 7B 04 04 04 7C 7B 04 16 
$02CD: 7F 04 04 04 04 04 04 04 04 04 7F 
$02D8: 39 04 7C 7B 04 04 04 7C 7B 04 39 
$02E3: 39 04 04 04 04 04 04 04 04 04 39 
$02EE: 39 39 39 7F 16 16 16 7F 39 39 39 
$02F9: 00 00 00 00 00 00 00
```

#### Broken Rooms

Destard rooms $C and $E have a similar layout as the Altar rooms: broadly plus-shaped, with 3-unit wide entrances from any of the four directions. However, they are only authored to expect an entrance from North or South. (We can only guess why. Maybe these rooms originally had walls on the west and east, and were changed during development, forgetting to update the entrance tables.)

The zeroes here cause every player to be placed at coordinate 0,0 (top-left) when entering from East or West.
```
T/S:offset
2/C:40  05 04 06 05 04 06 04 06  02 02 02 01 01 01 00 00  North
2/C:50  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  East
2/C:60  05 06 04 05 06 04 06 04  08 08 08 09 09 09 0A 0A  South
2/C:70  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  West

2/E:40  05 04 06 05 04 06 04 06  02 02 02 01 01 01 00 00  North
2/E:50  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  East
2/E:60  05 06 04 05 06 04 06 04  08 08 08 09 09 09 0A 0A  South
2/E:70  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  West
```

Since these rooms so closely mimic the Altar room layout, it seems reasonable to simply copy entrance values from there. That feels likely how the original author would have fixed this issue.
```
T/S:offset for Altar room (F)
2/F:40  05 04 06 05 04 06 04 06  02 02 02 01 01 01 00 00 
2/F:50  08 08 08 09 09 09 0A 0A  05 06 04 05 06 04 06 04 
2/F:60  05 06 04 05 06 04 06 04  08 08 08 09 09 09 0A 0A 
2/F:70  02 02 02 01 01 01 00 00  05 06 04 05 06 04 06 04
```

Visually, this is how those placement coordinates look on the 11x11 map for player slots 1-8:
```
+---7 8---+
|   546   |
|   213   |
|         |
863     368
 41     14 
752     257
|         |
|   312   |
|   645   |
+---8 7---+
```

Hythloth (DNG6) room $7 has a similar issue for East and South entry. MagerValp chose the same 3x3 positioning of players, offset to match that room's non-centered geometry. However, an apparently authentic later pressing for Apple II used a slightly different positioning, not present in the 4am edition I've been working from. This positioning is now restored in the Remaster.

Hythloth (DNG6) room $9 is missing the West entry. MagerValp chose logical placements for those in the Commodore 64 edition; I've replicated them for Apple II.

```
T/S:offset (patched) for Hythloth

6/7:50  08 08 08 09 09 09 0A 0A  03 02 01 03 02 01 03 01
6/7:60  03 02 01 03 02 01 03 01  08 08 08 09 09 09 0A 0A 

6/9:70  01 01 02 03 03 03 04 01  05 04 05 05 04 06 05 03
```

### Fix
The complete game data is not included in this project. It is extracted during build from a source game disk. The raw sectors are written sequentially to the file `DNG.bin`.

We can use the project's binary patching mechanism on this file to introduce modifications before writing it to our new disk image.

```
patches/underworld/DNG.bin.patch

# Patch dungeon room 12 in Destard.

# East entry.
offset(2c50) match(00 00 00 00 00 00 00 00) replace(08 08 08 09 09 09 0a 0a)
offset(2c58) match(00 00 00 00 00 00 00 00) replace(05 06 04 05 06 04 06 04)

# West entry.
offset(2c70) match(00 00 00 00 00 00 00 00) replace(02 02 02 01 01 01 00 00)
offset(2c78) match(00 00 00 00 00 00 00 00) replace(05 06 04 05 06 04 06 04)

[etc.]
```

***
## Hythloth can be entered but not exited.

### Symptom
There's a scripted encounter room on level 5 that can be entered from the west or north, but only exited to the north. Diving into the dungeon from the surface cave has you arrive at this room from the west, from whence you can proceed to the north and continue deeper. But once in the deeps, you cannot return to the surface. And if you enter the dungeon from its secret entrance, you arrive at a place with no surface ladder and a bee-line ladder to the deeps.

Once you've found yourself on the north side of the one-way encounter room, there is no way to exit the dungeon except through an Altar room or spells such as X-it or Y-up.

### Analysis
It is vital to the main quest that the player explore the region surrounding Hythloth's natural cave entrance (not the secret one). There is no way to gain access to that area by land or by ship, and Blink spells do not function nearby. The only way to reach it is by exiting from within the dungeon; hence the only way to first _enter_ the dungeon is from the secret entrance or an Altar room, which leaves you trapped below, unable to reach the surface without magic.

It seems like an oversight to have this chamber impassable from below. Having arrived at the surface, there is no reason to dive back in except to explore any areas that were missed. Surely the expected traversal path for levels 0 through 4 was by fighting your way up to the surface, especially since the player is expected to hunt for the white stone along the way.

MagerValp's solution was to introduce a trigger square that opens a hole in the west wall. I see no reason not to use his particular location choices, and so have copied his implementation from the Commodore 64 into the Apple II edition.

#### Trigger Data
As mentioned above in the section "Some dungeon rooms lack proper entry placements," 16 bytes of the room's definition data declare up to 4 possible triggers, using 4 bytes each. When any player character moves onto a trigger location, it will change 1 or 2 other locations to a new tile type. Both locations will be changed to the same type. The 4 bytes are assigned as follows:
```
00: tile type to create
01: location of trigger
02: location 1 to change to new tile type
03: location 2 to change to new tile type
```

Each location encodes an X coordinate in its 4 high bits and a Y coordinate in its low 4 bits.

For the "dead end" room discussed above, we'll introduce a trigger at 9,8 to create two hexagonal floor tiles ($16) at 0,5 and 0,4.
```
DATA: 16 98 05 04

####   ####
#  #   #  #
#  #   #  #
# ##   ## #
E #     # #  <-- secret exit
E         #  <-- secret exit
###     ###
####   ####
#  ## ## T#  <-- trigger
#         #
###########
```

### Implementation
The complete game data is not included in this project. It is extracted during build from a source game disk. The raw sectors are written sequentially to the file `DNG.bin`.

We can use the project's binary patching mechanism on this file to introduce modifications before writing it to our new disk image.

The target data is in Hythloth (track $6) room $9, and the trigger data is at offset $00 in this sector.

```
patches/underworld/DNG.bin.patch

offset(6900) match(00 00 00 00) replace(16 98 05 04)
```


***
## Boarding a ladder-up spawns a frigate on the surface.

### Symptom
In a dungeon, move to a location that has only a ladder up (not both up and down). Press the 'B' key to attempt the "Board" command. The response "Board frigate!" will be printed, although nothing obvious happens. Upon exiting the dungeon, however, the player will find themselves aboard a new frigate.

This can be convenient at Covetous, which borders the ocean, but for other dungeons the frigate will be landlocked and useless.

### Analysis
An unboarded transport—such as frigate, horse, or balloon—is stored in the object table as a type value and X,Y coordinate location. Once boarded, the tile is removed from the object table and the 'player_transport' variable is set to that type. Exiting a transport clears that variable and creates a new entry in the object table for it at the current location. Thus, a boarded transport only exists in the value of that one variable.

The 'cmd_board' routine only checks the tile type at the player's current coordinate. It does not check whether the current map is the world map.

By coincidence, the dungeon tile value for a ladder up matches the tile type for a frigate ($10). The 'cmd_board' routine recognizes this as a legitimate form of transport, dutifully searches the object table to remove the matching transport at the player's location, doesn't find one, but nonetheless changes the 'player_transport' variable to match the tile where the player is standing.

The dungeon logic ignores that variable, so it does not manifest until the player returns to the surface.

### Fix
Add a few instructions to the 'cmd_board' routine to disallow boarding a frigate unless currently on the world map.

```
@board_ship:
$47DC: A5 0A               LDA current_location    ;loc_world = $00
$47DE: D0 F9               BNE @nothing_boardable  ;branch if non-zero
$47E0: A9 10               LDA #tile_ship_first
$47E2: 20 3D 48            JSR do_board
```


***
## Entering towne while in a balloon should not be allowed.

### Symptom
While flying in a balloon, press "E" to enter a towne or castle just as the balloon floats above it. The game will permit you to enter the towne but you'll still be in the balloon, unable to exit it because you're aloft, unable to land because you're not over grass, and unable to drift because there is no wind! You'll be trapped in the balloon with no option but to reboot the game disk.

### Analysis
The 'cmd_enter' routine can be altered to disallow the action while aboard a balloon. The patch must be selective to only check explicitly for balloon, because we still need to allow entering a towne while riding a horse.

### Fix
```
src/patchedgame/program/ULT4.s

cmd_enter:
$5002: 20 21 08            JSR j_primm
$5005: C5 EE F4 E5 [...]   .BYTE "Enter"
$500C: A5 0A               LDA current_location
$500E: F0 0E               BNE @not_allowed        ; BUGFIX
$5010: A5 0E               LDA player_transport    ; BUGFIX
$5012: C9 18               CMP #tile_balloon       ; BUGFIX
$5014: F0 03               BNE :+                  ; BUGFIX
$5016: 20 B2 41            JMP done_cant           ; BUGFIX
$5019: A2 20       :       LDX #object_last
$501B: CA          @next   DEX 
$501C: 10 03               BPL :+
@not_allowed:
$501E: 4C 51 41            JMP done_what
```

***
## Lord British "HELP" repeats early-game text every 10,000 moves.

### Symptom
When talking with Lord British, asking him "HELP" will yield different messages appropriate to the player's progress in the game. His earliest advice is intended for players who have not yet made 1,000 moves. However, this advice re-appears during moves 10,000 - 10,999 and so on, repeating every 10,000 moves.

### Analysis
The move counter has a capacity of eight digits. It is stored big-endian, in Binary-Coded-Decimal (BCD), so every 4 bits represent a base-10 digit. For example, if the move count were to reach 12345678 it would be stored in hexadecimal as follows:
```
@ $001C = $12
@ $001D = $34
@ $001E = $56
@ $001F = $78
```

The "HELP" code only checks the "thousands" place digit for 0 to decide if the first message should print.

```
src/patchedgame/britannia/HELP.s

$8809: A5 1E               LDA move_counter + 2
$880B: 29 F0               AND #$F0
$880D: D0 03               BNE check_companions
$880F: 4C 6C 88            JMP help_early
```

### Fix
All digits above the "thousands" place should also be checked for 0. The message will still repeat should the entire counter happen to overflow back to 0, but this should be exceedingly rare. Most games will typically take only 30,000 - 100,000 moves, far less than the 100,000,000 moves required to overflow.

This mistake was corrected on a later pressing of the game, apparently. The "Ultima4_original.zip" contributed in 2005 by "Marvin" claims to be factory authentic, and has several fixes that are not present in the edition that 4am contributed.

```
$8809: A5 1C               LDA move_counter        ; BUFFIX Only give early help while
$880B: 05 1D               ORA move_counter+1      ; BUGFIX move counter < 1,000 - not just
$880D: D0 09               BNE check_companions    ; BUGFIX simply when thousands digit is 0
$880F: A5 1E               LDA move_counter + 2
$8811: 29 F0               AND #$F0
$8813: D0 03               BNE check_companions
$8815: 4C 72 88            JMP help_early
```

***
## Thevel behaves as a regular "Joe", his valuable hints are inaccessible.

### Symptom
There is data for a character named "Thevel" that does not appear in the game.

### Analysis
The disk location of Thevel's data—track 6 sector 6—indicates he belongs in the towne of Britain.
* Each data record for an NPC takes up one sector
* The track number is the same as location number
* The sector numbers are itemized in the MAPx file

There can be up to 32 NPCs in a towne. The last 32 bytes of each MAPx file indicate which conversation data to use for each one; some are re-used across multiple generic characters, such as guards. Britain is location 6. Map file "F" (6th letter) has every conversation sector accounted for except for #6.

There are three characters in the towne of Britain mapped as "Joe", #7. One of them is stationary. This seems the most likely candidate for which one should have been Thevel. Most generic-response characters are mobile, while most of the unique characters are stationary.

### Fix
A one-byte patch can be applied to the data file.
```
patches/towne/MAPF.prg.patch
offset(04f0) match(07) replace(06)
```
(See note up top about [patching binary data](#patching-binary-data))

***
## Shrines never give the 2- and 3-cycle hints.

### Symptom
No matter how many cycles you meditate at any given shrine, you always get the same advice from that shrine. This is a shame, because there are valuable gameplay hints in the other advice messages.

### Analysis
Text is present in the game to provide different advice based on whether you meditate 1, 2, or 3 cycles. The code clearly attempts to find the right message but makes calculation mistakes.

All messages are stored in a single table, with starting index 1, so the formula for finding the message index should be `Shrine * 3 + (Cycles - 1) + 1`.

The first part (`Shrine * 3`) is done through a 0-based table lookup, rather than arithmetic:

```
shrine_msg_idx:
	.byte $00,$03,$06,$09,$0c,$0f,$12,$15,$18
```

The second part is also done through a table lookup, this one with starting index 1. This seems inefficient given the triviality of the remaining arithmetic, but the contents of the table seem to indicate an earlier draft in which the virtue points awarded (`Cycles * 3`) were used as the lookup index:

```
shrine_msg_per_cycle + 1:
	.byte 0, 0, 0, 1, 1, 1, 2, 2, 2
```

Since the final retail code uses the unmodified `Cycles` value (1-3) as the lookup index, it always gets a message offset of "+0" for the message index.

Full disassembly:
```
$89F1: 20 21 08    @vision JSR j_primm
$89F4: 8D D4 C8 D9 [...]   .BYTE "THY THOUGHTS ARE PURE,"
                           .BYTE "THOU ART GRANTED A VISION!"
$8A28: A0 06               LDY #virtue_spirituality
$8A2A: AD 02 8C            LDA num_cycles
$8A2D: 0A                  ASL 
$8A2E: 6D 02 8C            ADC num_cycles   ; A = Cycles * 3
$8A31: 20 04 8B            JSR inc_virtue   ; award A points to virtue Y
[...]
$8A3C: AC 01 8C            LDY shrine_num
$8A3F: B9 05 8C            LDA shrine_msg_idx,Y   ; table size 8 of starting message per shrine
$8A42: 18                  CLC 
$8A43: AC 02 8C            LDY num_cycles
$8A46: 79 0D 8C            ADC shrine_msg_per_cycle,Y  ; table size of 9, for Cycles * 3 ... oops
$8A49: 18                  CLC 
$8A4A: 69 01               ADC #$01
$8A4C: 20 D7 8C            JSR print_hint   ; table of 24 messages in a row, 3 per shrine
```

### Fix
One way that saves 24 bytes is to eliminate the two tables entirely and use pure arithmetic to calculate the message number:

```
$8A3C: AC 01 8C            LDA shrine_num
$8A3F: 0A                  ASL 
$8A40: B9 01 8C            ADC shrine_num
$8A43: B9 02 8C            ADC num_cycles
$8A46: 20 D7 8C            JSR print_hint   ; table of 24 messages in a row, 3 per shrine
```

Another way, which does not change the byte count, is to patch the second table so the math comes out correct in the end. Since only the first 3 values are ever checked, the rest may remain unchanged.

```
shrine_msg_per_cycle + 1:
	.byte 0, 1, 2,  1, 1, 1, 2, 2, 2
```

***
## Gate guards at Serpent's Hold behave as if they were Baron Sentri.

### Symptom
The two guards on either side of the entrance give the same conversational responses that Baron Sentri does.

### Analysis
Their 'npc_dialogue' values in the MAPD file are $01, same as Baron Sentri. There are no NPCs assigned to $02, which upon sector inspection, is appropriate for a gate guard.

### Fix
A two-byte patch can be applied to the data file.
```
patches/towne/MAPD.prg.patch
offset(04fe) match(01 01) replace(02 02)
```
(See note up top about [patching binary data](#patching-binary-data))

***
## Chests dropped by townespeople can be attacked.

### Symptom
When you defeat an NPC in combat within a towne, they may leave behind a chest. This chest can be attacked and the player will enter combat against it as a "phantom".

### Analysis
The entire object table is available for NPCs within a towne. The "loot drop" is implemented by re-using the object slot of a defeated NPC for a chest tile. This has the unintended side effect of making the chest behave as an immobile NPC, including support for engaging in combat with it.

### Fix
Add a case for chests to the "not attackable" exemption check, alongside whirlpools and twisters.
```
src/patchedgame/program/ULT4.s

cmd_attack:
[...]
:	jsr get_mob_at_temp_xy
	bpl :+
[...]
:	stx zp_index1
	lda object_tile_type,x
	cmp #tile_chest     ; ADDED
	beq @nothing_there  ; ADDED
	cmp #tile_whirlpool
	beq @nothing_there
	cmp #tile_twister
	beq @nothing_there
```

***
## Chests dropped by townespeople can be talked to.

### Symptom
When you defeat an NPC in combat within a towne, they may leave behind a chest. If the player attempts to talk to this chest, it will respond as if it were the NPC that dropped it.

### Analysis
The "loot drop" is implemented by re-using the object slot of a defeated NPC for a chest tile. The tile type value is changed to chest, but the dialogue type is unchanged. The "cmd_talk" routine looks in the object table for a non-zero tile type, at the target location, with a non-zero dialogue value. Thus, a chest at the location of a former NPC looks exactly like the NPC as far as "talk" is concerned.

### Fix
Clear the dialogue table value to 0 when spawning a chest as dropped loot.

```
@drop_loot:
	jsr get_free_object_slot
	lda pre_combat_x
	sta object_xpos,x
	lda pre_combat_y
	sta object_ypos,x
	lda #tile_chest
	sta object_tile_type,x
	sta object_tile_sprite,x
	lda #$00              ; ADDED
	sta npc_dialogue,x    ; ADDED
	jmp combat_over
```


***
## Cannot talk to the healer in Serpent's Hold castle.

### Symptom
Trying to talk to the healer in Serpent's Hold castle always results in "Funny, no response."

### Analysis
The "SHPS" file holds the Y-axis coordinate of every shopkeeper in every towne-like location. The healer in Serpent's Hold is at row 18 of the map, but the value in the table is mis-recorded as hexadecimal $0C. This was likely a human clerical error, confusing hex $12 with decimal 12.

### Fix
A one-byte patch can be applied to the data file.
```
patches/towne/SHPS.prg.patch
offset(1f) match(0c) replace(12)
```
(See note up top about [patching binary data](#patching-binary-data))


***
## Enemy strength for non-monsters was calculated wrong.

### Symptom
When fighting against non-monsters, such as townsfolk or guards, their strength data is wrong. For some foe types it's not off by much, but in others the difference is dramatic:
* Toughness of paladins and shepherds are swapped
* Children and jesters are as tough as cyclops
* Beggars are as tough as liches

### Analysis
For non-monster foes, calculation of the index into the strength data table is missing a divide-by-two.
```
Wrong:  (TYPE & $1F)     + $24
Right:  (TYPE & $1F) / 2 + $24
```
Detailed code analysis is below, but first let's see a comparison of the correct index and intended strength values with the wrong index and resulting values. (Note that everything below "shepherd" overruns the bounds of the data table, pulling values from whatever memory comes after it.)

```
GOOD     BAD
(24) 70  (24) 70 MAGE
(25) 30  (26) 60 BARD
(26) 60  (28) 60 FIGHTER
(27) 40  (2A) 90 DRUID
(28) 60  (2C) 80 TINKER
(29) 80  (2E) 30 PALADIN
(2A) 90  (30) 20 RANGER
(2B) 30  (32) 80 SHEPHERD
(2C) 80  (34) C8 GUARD
(2D) 30  (36) 8A MERCHANT
(2E) 30  (38) 86 BARD
(2F) 30  (3A) 8C JESTER
(30) 20  (3C) C4 BEGGAR
(31) 20  (3E) 90 CHILD
(32) 80  (40) A0 BULL
(33) FF  (42) A8 LORD BRITISH
```

The code routine that calculates table index from any foe type is shown here; the accumulator is used for both input and output. For visual reference of expected input values, have a look at the Commodore file [tiles.png](https://raw.githubusercontent.com/sean-gugler/u4remastered/master/src/tiles/tiles.png). Foe type is an index into that sprite sheet. It must be divided by the number of animation sprites for that foe to be converted into a strength table index; for example, a "NIXIE" has only 2 animation variants, while an "ORC" has 4.

All non-monster types also have 2 animation frames, but the required division by 2 is absent in that code branch.
```
src/patchedgame/program/ULT4.s

foe_index_from_tile:
$7E86: 10 0C               BPL @not_monster  ; TILE < $80
$7E88: 29 7F               AND #$7F
$7E8A: 4A                  LSR A
$7E8B: C9 08               CMP #$08   ; TILE & $7F / 2  (NIXIE, first row of monsters)
$7E8D: 90 04               BCC @done
$7E8F: 4A                  LSR A      ; TILE & $7F / 4 + 4  (ORC, rest of monsters)
$7E90: 18                  CLC 
$7E91: 69 04               ADC #$04
@done:
$7E93: 60                  RTS 
@not_monster:
$7E94: 29 1F               AND #$1F   ; TILE & $1F
$7E96: 18                  CLC 
$7E97: 69 24               ADC #$24   ; (TILE & $1F) + $24
$7E99: 60                  RTS 
```

### Fix
Fortunately a little clever math can fix this logic with a small, in-place, 2-byte patch to addresses $7E95-$7E96.

We need to insert an LSR instruction to divide by 2. If we can guarantee that the lowest bit is 0, LSR will take care of setting up the CLC condition and we can eliminate that instruction. Luckily the prior instruction is an AND, so with a small adjustment to its operand we can indeed make that guarantee.
```
@not_monster:
$7E94: 29 [1E]             AND #$1E   ; clear low bit to 0
$7E96: [4A]                LSR A      ; divide by 2 and also shift that 0 into the Carry flag
$7E97: 69 24               ADC #$24   ; (TILE & $1F) / 2 + $24
$7E99: 60                  RTS 
```


***
## NPC questions worded as humility tests were not flagged to affect virtue

### Symptom
While talking with an NPC, if you answer certain questions with too much pride you will be penalized in the virtue of humility. Yet there are other questions that seem deliberately worded as humility tests for which no penalty is applied.

### Analysis
The data files for character dialogue show that each character has at most one question they may ask you. The data format also stores a flag to indicate whether that question should be treated as a humility test. (Spoiler alert: all such questions are worded such that answering "yes" is always the prideful response. This simplifies the code design. So when in doubt, answer "no"!)

Four of the questions that are _not_ flagged as virtue tests are worded in a way that is strongly consistent with other questions that _are_. Given the presence of other types of data mistakes in the original dialogue data that were repaired in the C64 Remastered edition v2.2.1, it feels rational to "fix" these four as well.

As evidence, here are comparisons of those four with similar ones:
* NOT flagged as humility tests
  * **Browning**: "Hast thou never lied?" (yes) "That seems unlikely!"
  * **Aristotle**: "Art thou honorable at all times?" (yes) "That is impressive."
  * **Santayana**: "Dost thou always tread the right path?" (yes) "Doubtful!"
  * **Slysam**: "Art thou a thief?" (yes) "Oh, I'd better watch out!"
* ARE flagged as humility tests
  * **Sir Hrothgar**: "Art thou the most valiant of souls?" (yes) "This is not likely!"
  * **Flamis**: "Hast thou always been just?" (yes) "Unlikely."
  * **Estro**: "Hast thou never committed *any* crime!?" (yes) "I believe thou art boasting a lie!"
  * **Diane**: "Art thou the most loving person?" (yes) "Doubtful!"
  * **Slim**: "Art thou always humble?" (yes) "Doubtful."
  * **Silver John**: "Art thou a pirate?" (yes) "Good matey!"

I debated whether Slysam was actually a mistake or intentional. Comparing to Silver John though (a character in the same towne), it seems written in the same spirit of bragging that your player is as tough as he is.

### Fix
The binary offsets of the retail edition will mismatch the offsets of this Remaster because we have altered the data format to eliminate unused data and make room for grammatical fixes. The fix is therefore best applied to the reconstructed JSON-format data file rather than the binary data files.

In each of the four cases above, change the following value from 'false' to 'true'.
```
src/talk/talk.json
        "humility_question": true, 
```


***
## Wrong virtue rewarded for donating gold

### Symptom
Meditating for 1 cycle at the shrine of SACRIFICE advises the player to "give thy last gold piece unto the needy". Doing so awards points to HONOR.

### Analysis
Virtues are assigned a consistent sequential numbering throughout the game, and Honor is adjacent to Sacrifice. This seems to be a simple clerical error, possibly confusing 0-based indexing (SACRIFICE = `virtue_array[4]`) with 1-based indexing (SACRIFICE = 5th virtue).

### Fix
A one-byte data patch is sufficient.
```
src/patchedgame/towne/talk.s

give_gold_add_virtue:
$8CCA: AD 14 ED            LDA gold + 1
$8CCD: 0D 13 ED            ORA gold
$8CD0: D0 07               BNE @has_gold_left
$8CD2: A9 03               LDA #$03
$8CD4: A0 05               LDY #$05   ; <-- change to #$04
$8CD6: 20 D2 8D            JSR add_virtue
@has_gold_left:
```

***
## Balloon can land on illegal terrain by quitting game and rebooting.

### Symptom
While playing, if you attempt to land the balloon on anything except a grass tile, you will get the response "NOT HERE" and the balloon will continue flying.

If instead, you choose the "Quit and Save" command, the game will be saved at your position and the balloon will continue flying ... but when you next load the game, you will find yourself at that position in a _landed_ balloon.

This can be exploited to cheat the game. For example, you could bypass the armada of ships and poisonous, swampy valleys protecting the abyss and land right next to the abyss entrance.

### Analysis
Even though the balloon flying state is stored in the saved game file "PRTY", it is reset upon startup of a new session after loading.

There are in fact two variables that keep track of the balloon state. They are consulted for distinct purposes, even though they are kept in sync by all game logic. One is checked by the line-of-sight calculations while rendering the world map. The other is checked by command validation routines and the wind drifting routine.

```
src/patchedgame/program/ULT4.s

load_saved_game:
$4033: 20 1B 08     JSR j_primm_cout
$4036: 84 C2 CC CF [...]   .BYTE "BLOAD PRTY,A$0"
$4047: A5 0F               LDA party_size
$4049: D0 18               BNE load_saved_map
[...]
load_saved_map:
$4063: 20 1B 08     JSR j_primm_cout
$4066: 84 C2 CC CF [...]   .BYTE "BLOAD LIST,A$EE00"
$4079: 84 C2 CC CF [...]   .BYTE "BLOAD ROST,A$EC00"
game_start:
$408D: A9 00               LDA #$00
$408F: 85 0D               STA terrain_occlusion
$4091: 85 F4               STA balloon_movement
$4093: 85 0A               STA current_location
```

### Fix
We are lucky the balloon state is part of the saved game file, even though the retail edition essentially ignores it. This makes writing a patch to honor it fairly straightforward. Only six bytes need to be changed in-place.

```
game_start:
$408D: A5 0D               LDA terrain_occlusion
$408F: 85 F4               STA balloon_movement
$4091: A9 00               LDA #$00
$4093: 85 0A               STA current_location
```

***
## Player can be attacked by bridge trolls while drifting across in the balloon.

### Symptom
If the turn timeout happens to occur just as the player drifts across a tile where bridge trolls could be found, the player might be attacked even though they are aloft in the balloon.

The same thing can happen if the player deliberately issues a "Pass" command while passing over such a tile. (Hold down the space bar while drifting towards a bridge to have the greatest chance of observing this.)

### Analysis
No other wandering monster attacks are possible while the balloon is drifting. They do not take their turns at all. Being attacked by bridge trolls therefore seems like a mistake.

### Fix
Simply move the existing balloon check earlier in the `tile_effect` routine.

```
src/patchedgame/program/ULT4.s

tile_effect:
	lda balloon_movement ; <---
	bpl :+               ; <---
	rts                  ; <---
:	lda game_mode
[...]
@no_trolls:
	;THREE LINES MOVED FROM HERE TO ABOVE
	lda game_mode
```

***
## Completion of skull quest grants awards to wrong area of memory.

The number of issues with the skull make me wonder how late it was introduced into the game. It doesn't seem to have been tested quite thoroughly.

### Symptom
Completing the skull quest produces a congratulatory message, but no other tangible reward.

### Analysis
The intent was apparently to award 10 points to each virtue. Unfortunately the wrong area of memory is incremented; fortunately that area appears otherwise unused, so no other ill effects are observed.

This is clearly a clerical error. Register Y is mistakenly assigned a literal value instead of loading from zero page.
```
src/patchedgame/britannia/USE.s

$8AD6: A9 07               LDA #$07
$8AD8: 85 EA               STA $EA
@next_virtue:
$8ADA: A0 EA               LDY #$EA     ;BUG: should not have '#' here!
$8ADC: A9 10               LDA #$10
$8ADE: 20 04 8C            JSR inc_virtue
$8AE1: C6 EA               DEC $EA
$8AE3: 10 F5               BPL @next_virtue
```

### Fix
A one-byte patch can be applied, changing the instruction opcode from $A0 to $A4.
```
$8ADA: A0 EA               LDY #$EA     ;MISTAKE
$8ADA: A4 EA               LDY $EA      ;FIX
```

***
## Using skull in dungeon only immobilizes wandering monsters, doesn't kill them.

### Symptom
The game allows the player to use the skull in a dungeon. However, unlike on the surface, where every nearby foe is eliminated instantly, any foes present in the dungeon will simply stop moving. If the player chooses to walk onto the same space they occupy, they will still attack.

### Analysis
This bit of the code routine for USE on the Underworld disk appears to have been copy-pasted verbatim from the USE routine on the Britannia disk:
```
$8AF1: A2 1F               LDX #object_max
$8AF3: A9 00               LDA #$00
$8AF5: 9D 60 EE    @clear  STA object_tile_type,X
$8AF8: 9D 00 EE            STA object_tile_sprite,X
$8AFB: CA                  DEX 
$8AFC: 10 F7               BPL @clear
```

Clearing 'type' and 'sprite' is sufficient to remove an object from the world map. But in the dungeon, objects are also recorded in the lower 4 bits of the dungeon map tile they occupy.

### Fix
Additional code must be written to look up the dungeon tile based on the object's X,Y coordinate. Then the lower bits must be cleared.

It also seems reasonable to only clear the current level, not the entire dungeon.

The following code only clears foes; it could be enhanced to also clear chests the same way that skull use does on the world map. That didn't occur to me until I was writing this explanation. :-)

```
$8B0F: A2 1F               LDX #object_max
;----- BUGFIX begin 
@clear:
$8B11: BD C0 EE            LDA object_dng_level,x
$8B14: C5 0C               CMP dungeon_level
$8B16: D0 19               BNE @next_object    ; skip objs on other levels
$8B18: BD 20 EE            LDA object_xpos,x
$8B1B: 85 06               STA dest_x
$8B1D: BD 40 EE            LDA object_ypos,x
$8B20: 85 07               STA dest_y
; j_gettile_dungeon  INPUT: dest_x, dest_y, dungeon_level  OUTPUT: A, ptr1
$8B22: 20 96 08            JSR j_gettile_dungeon
$8B25: 29 F0               AND #dng_tile_type_mask    ; clear lower 4 bits
$8B27: 91 FE               STA (ptr1),y
;----- BUGFIX end
$8B29: A9 00               LDA #$00
$8B2B: 9D 60 EE            STA object_tile_type,x
$8B2E: 9D 00 EE            STA object_tile_sprite,x
@next_object:
$8B31: CA                  DEX 
$8B32: 10 DD               BPL @clear
```

***
## Skull use in battlefield should affect combatants, not clear outer world of wandering monsters.

### Symptom
Using the skull on the world map or in a towne destroys all characters and items instantly. In combat, it appears to have no effect, but the player finds upon exiting combat that the world or towne is now devoid of characters.

### Analysis
This is not a simple matter of a code flaw. There's just no code anywhere to clear the battlefield this way. I suspect the skull may have been a late addition to the game, and not every possibility was considered.

Since the correct behavior seems so obvious, I developed a code routine modeled after the Tremor spell to match player expectations for the skull.

### Fix
The fix had to be applied in all three USE files. Fortunately, there is plenty of space in the overlay area of memory for the extra code.

The excerpt here is shown for the Britannia disk, but all three files have the same patch.
```
src/patchedgame/britannia/USE.s

$8A2F: 20 21 08            JSR j_primm
$8A32: 8D D9 CF D5 [...]   .BYTE "YOU HOLD THE"
$8A40: C5 D6 C9 CC [...]   .BYTE "EVIL SKULL OF"
$8A4E: CD CF CE C4 [...]   .BYTE "MONDAIN THE"
$8A5A: D7 C9 DA C1 [...]   .BYTE "WIZARD ALOFT..."
$8A6C: 20 86 8B            JSR shake_screen
$8A6F: 20 78 08            JSR j_invertview
$8A72: 20 86 8B            JSR shake_screen
$8A75: 20 78 08            JSR j_invertview
$8A78: 20 86 8B            JSR shake_screen
$8A7B: A5 0B               LDA game_mode   ; ENHANCED
$8A7D: 30 ..               BMI @combat     ; ENHANCED
$8A7F: A2 07               LDX #object_mobs_max
$8A81: A9 00               LDA #$00
$8A83: 9D 60 EE    @clear  STA object_tile_type,X
$8A85: 9D 00 EE            STA object_tile_sprite,X
$8A88: CA                  DEX 
$8A89: 10 F7               BPL @clear
$8A8B: 20 4B 08            JSR j_update_view
@penalty:
[...] ;deduct virtue points

; ENHANCED: skull in combat kills combatants, not out-of-combat mobs
@combat:
	ldx #foes_max
@next:
	lda combat_foe_tile_type,x
	beq @skip
	cmp #tile_lord_british
	beq @skip
@kill_foe:
	stx zp_index
	lda combat_foe_cur_x,x
	sta target_x
	lda combat_foe_cur_y,x
	sta target_y
	lda #tile_attack_red
	sta attack_sprite
	jsr j_update_view_combat
	lda #sound_damage
	jsr j_playsfx
	ldx zp_index
	lda #$00
	sta attack_sprite
	sta combat_foe_hp,x
	sta combat_foe_tile_type,x
@skip:
	dex
	bpl @next
	bmi @penalty
```

***
## Skull cannot be used in *any* dungeon rooms; fixed to behave normally except in abyss, where it is disallowed entirely.

### Symptom
Using the skull in dungeon combat, including rooms, prints the response "No effect." This doesn't match behavior on the surface.

### Analysis
Since the skull can be used in dungeon corridors, it doesn't quite make sense to disable it in combat. My guess is this was done to retain the intended experience and difficulty of progressing through the abyss. Several other game features are disabled in the abyss, such as the Z-down and Y-up spells. It makes sense from both design and world lore perspectives that the skull would not function here. The retail implementation feels a bit ham-fisted though.

```
src/patchedgame/underworld/USE.s

use_skull:
$8AAF: AD 17 ED            LDA skull
$8AB2: C9 01               CMP #$01
$8AB4: F0 03               BEQ @have_skull
$8AB6: 4C 39 88            JMP print_none_owned

@have_skull:
$8AB9: A5 0B               LDA game_mode          ;RETAIL
$8ABB: 30 EF               BMI j_print_no_effect  ;RETAIL
$8ABD: 20 21 08            JSR j_primm
$8AC0: 8D C8 CF CC [...]   .BYTE "HOLDING THE EVIL"
$8AD2: D3 CB D5 CC [...]   .BYTE "SKULL ALOFT..."
```
(Note also the printed text here is inconsistent with the other USE modules. The Remastered edition modifies it to match.)

We can exempt the skull from functioning in the abyss—including the corridors—while still allowing it to behave in ordinary combat the same as it does elsewhere. There is a check in the "use" routine for the underworld that can be modified from checking whether the player is in combat into checking whether the player is in the abyss. In combination with the code I wrote to handle the skull in combat, this allows the skull to behave as the player might expect in a dungeon room, instantly destroying all foes.

### Fix
Replace 4 bytes with 6 others to change "branch if high-bit of game_mode is set" (which indicates combat and rooms) into "branch if current_location is loc_dng_abyss".
```
@have_skull:
$8AB9: A5 0A               LDA current_location   ;REVISED
$8ABB: C9 18               CMP #loc_dng_abyss     ;REVISED
$8ABD: F0 ..               BEQ j_print_no_effect  ;REVISED
$8ABF: 20 21 08            JSR j_primm
[...]
```

***
## Packed image corrupted if header happens to end on page boundary (did not occur with retail alignment).

### Symptom
One of the intermediate unreleased builds of the Remastered edition had corrupted images displayed in certain Shrines, upon ascendance to partial avatar.

### Analysis
As a result of other bug fixes and enhancements, the Shrine image data became shifted in memory and the start of packed data after the header bytes happened to align exactly on a page boundary. This revealed an imperfection in the Super Unpacker routine by Stephen Meuse, who is credited in a byte array in the code (and apparently nowhere else).

To be completely general, every increment to a 16-bit pointer's low byte should check for overflow (carry) and conditionally increment the high byte as well. This was not being done after reading the Pattern Code from the packed image header.

Both SHRN and END are affected. NEWGAME has the same routine, but is not affected because data is always loaded to a known address on a page boundary, so the conditional increments are unnecessary.

### Fix
The robust fix is to add the missing instructions for a standard 16-bit increment.

```
src/patchedgame/britannia/SHRN.s

$948B: A1 FC               LDA (ptr2,X)
$948D: 85 B4               STA spk_repeat_code
$948F: E6 FC               INC ptr2
$9491: D0 02               BNE :+
$9493: E6 FD               INC ptr2 + 1
$9495: A1 FC       :       LDA (ptr2,X)
$9497: 85 B5               STA spk_pattern_code
$9499: E6 FC               INC ptr2
$949B: D0 02               BNE :+         ;IMPROVEMENT
$949D: E6 FD               INC ptr2 + 1   ;IMPROVEMENT
$949F: A0 16       :       LDY #max_spk_col
```


***
## Mockingboard activation menu disables second card if first one is invalid.

### Symptom
No visible symptoms without a debugger. Flawed logic is dormant and cannot be reached.

### Analysis
The code has provisional logic to use only card 2 if the slot for card 1 is set to 0 (disabled or none present). This logic has a flaw—probably unnoticed during testing because it cannot be reached—which I feel compelled to remedy nonetheless. If card 2 is of type 3, the slot address for both PSGs (Programmable Sound Generator chip) get set to 0 and become effectively disabled.

```
src/patchedgame/program/MBSI.s

"MB" = Mockingboard

GIVEN:
mb_1_slot = 0
mb_1_type = (irrelevant)
mb_2_slot = 1-7
mb_2_type = 3

@count_mbs:
$80B8: A4 80               LDY mb_1_slot
$80BA: D0 12               BNE check_mb_types  ;branch only if Y is not 0
$80BC: A5 82               LDA mb_2_slot
$80BE: D0 04               BNE @only_use_mb_2
[...]
@only_use_mb_2:
$80C4: 85 80               STA mb_1_slot   ;copy MB 2 values into MB 1 veriables
$80C6: A5 83               LDA mb_2_type
$80C8: 85 81               STA mb_1_type
$80CA: A9 00               LDA #$00
$80CC: 85 82               STA mb_2_slot   ;disable MB 2
check_mb_types:
$80CE: A5 81               LDA mb_1_type
$80D0: C9 03               CMP #$03
$80D2: B0 16               BCS @both_psg_same_slot
[...]
@both_psg_same_slot:
$80EA: 84 80               STY mb_1_slot   ;Y is still 0 from first line above!
$80EC: 84 82               STY mb_2_slot
```

In practice the entire `only_use_mb_2` block is dormant and unreachable because the input validation routines guarantee that card 1 will have a valid slot number 1-7 before ever getting here.

```
src/patchedgame/program/BOOT.s

$69BF: 20 F4 6A    @get_input JSR input_char
$69C2: C9 9B               CMP #char_ESC
$69C4: D0 03               BNE :+
$69C6: 4C 66 67            JMP menu_main
$69C9: C9 B1       :       CMP #'1'
$69CB: 90 F2               BCC @get_input
$69CD: C9 B8               CMP #'7'
$69CF: B0 EE               BCS @get_input
[...]                      ... accept and proceed
```

### Fix
The fix is trivial to add. Simply populate the Y register with the correct slot number for card 2.

```
@only_use_mb_2:
$80C3  A8                  TAY             ;BUGFIX in case type = 3
$80C4: 85 80               STA mb_1_slot   ;copy MB 2 values into MB 1 veriables
$80C6: A5 83               LDA mb_2_type
$80C8: 85 81               STA mb_1_type
[...]
@both_psg_same_slot:
$80EA: 84 80               STY mb_1_slot   ;Y now has the correct slot number
$80EC: 84 82               STY mb_2_slot
```

***
## New music doesn't fully initialize every channel.

### Symptom
No audible symptoms without a debugger. Each tune typically resets the channels at the start of its data, so the in-code initialization before starting a tune isn't critical.

### Analysis
While studying and symbolicating the code, I happened upon this loop:

```
$0420: AE F1 04            LDX mb_num_channels
$0423: CA                  DEX 
$0424: A9 00               LDA #$00
@next_channel:
$0426: 9D 00 07            STA chan_env_stage,X
$0429: 9D 6C 07            STA chan_level,X
$042C: 9D 6D 07            STA chan_level + 1,X
$042F: CA                  DEX 
$0430: 10 F4               BPL @next_channel
```

The presence of both `chan_level` and `chan_level + 1` clearly indicate that this per-channel memory is two bytes wide. Inspection of other code shows that `chan_env_stage` also has a 2-byte stride per channel, interleaved with `chan_active`.

However, this code is looping in 1-byte memory strides via the X register. The "+1" store at $042C is redundant with the previous loop iteration's store at $0429. Furthermore, only the lower half of these tables are touched, and several `chan_active` entries are unwittingly cleared.

While I _was_ able to observe stale data being left in the upper half of this range, I was _not_ able to provoke any audible misbehavior from those artifacts. They are quickly overwritten by commands from the new tune data.

### Fix
Although it is benign for the existing Ultima IV music data, we might as well fix this flaw with a few extra instructions. There is enough room in this part of memory to squeeze in 4 more bytes.

```
$0420: AD F1 04            LDA mb_num_channels  ;<-- was LDX
$0423: 0E                  ASL   ; BUGFIX: doubling is easier in A than X
$0424: AA                  TAX   ; BUGFIX
$0425: CA                  DEX   ; BUGFIX
$0426: CA                  DEX
$0427: A9 00               LDA #$00
@next_channel:
$0429: 9D 00 07            STA chan_env_stage,X
$042C: 9D 6C 07            STA chan_level,X
$042F: 9D 6D 07            STA chan_level + 1,X
$0432: CA                  DEX
$0433: CA                  DEX   ; BUGFIX: extra decrement for 2-byte stride
$0434: 10 F4               BPL @next_channel
```


***
## Demo music silently overruns table until Mockingboard is activated.

### Symptom
No visible symptoms without a debugger. The effect happens to be benign by chance; the actual data encountered beyond the table bounds do not manifest any problems.

### Analysis
While studying and symbolicating the code, I happened upon this loop:

```
music_bank_letter:
$6A8A:                     .BYTE "OTDCB", 0
[...]
$6AB3: A2 00               LDX #$00
$6AB5: AD 89 6A            LDA music_bank
$6AB8: DD 8A 6A    @next   CMP music_bank_letter,X
$6ABB: F0 03               BEQ @get_tune_number
$6ABD: E8                  INX 
$6ABE: D0 F8               BNE @next    ;bug
@get_tune_number:
[...]
```

The intention was probably to stop looping once the '0' marker was reached at the end of the table. However, the BNE (Branch if Not Equal) instruction is checking the X register itself, rather than the contents at `music_bank_letter,X` and so it loops 256 times until INX has overflowed back to 0.

Strange also that the "found" condition ends up in the same place as "not found". Both situations proceed from `@get_tune_number` which is written to assume a valid X value. Perhaps the intent was to have X default to 0 if no match could be found. What actually happens is that the initial value for `music_bank`, $FF, is coincidentally matched by some data beyond the table bounds, so X ends up as $1A. What happens beyond that is all nonsense calculated from bad data.

Yet, the end result is benign. The ultimate purpose of the `update_music` routine is to observe when the `tune_playing` value changes to become equal to `tune_queue_next`, and to calculate a new value for `tune_queue_next`. Only the music driver pays attention to those values, and when it is running, the `music_bank` value will be within range of the table and the loop will not misbehave. Whenever the loop acts on bad data it is because the music driver has not been started; hence, any bad `tune` values are completely ignored and have no effect at all.

### Fix
No fix is required. However, to placate my sense of decency, I've adjusted the logic anyway. This modification uses the same number of bytes as the original.

```
$6AAF: A2 FF               LDX #$FF
$6AB1: E8          @next   INX 
$6AB2: BD 8A 6A            LDA music_bank_letter,X
$6AB5: F0 1B               BEQ @advance_demo_tune  ;BUGFIX: break loop at end of table
$6AB7: CD 85 6A            CMP music_bank
$6ABA: D0 F5               BNE @next
@get_tune_number:
```

***
## Dismounting horse in certain townes causes a random NPC to vanish.

### Symptom
If you enter Paws or Vesper on a horse, dismounting while in towne will cause one random NPC to vanish. They will not reappear until you exit and re-enter the towne.

The same thing will happen in Jhelom, Minoc, or Magincia, if you haven't yet recruited the eligible resident.

### Analysis
The dismount routine looks for an empty slot in the object table to remember the horse. It only checks slots $08-$1F because, on the world map, the first eight slots are reserved for foes.

```
@find_empty_slot:
	ldx #$1f	;object_max
@next:
	lda object_tile_type,x
	beq @exit_transport
	dex
	cpx #$08	;object_inanimate_first
	bcs @next
@random_slot:
	jsr j_rand
	and #$0f
	ora #$10	;overwrite random slot 10-1F
	tax
@exit_transport:
[...]
```

In the above mentioned townes, all of these slots are in use. Hence an existing object will be replaced by the horse being dismounted.

The conventions for object table usage in a towne are different than on the world map. In towne, there are no reserved slots; all 32 are equally available for NPCs and chests; they should also be available for horses. Furthermore, the above mentioned townes do have at least one unused and empty slot within the first 8. Therefore the entire object table should be checked, not just the upper 24.

This means the do_board routine must also be patched to check every slot for a transport. The patch need not check the map type, because the necessary revision for townes will have no impact for the world. When the world map is active there will simply be no transports in the first 8 slots and they'll be harmlessly skipped.

```
do_board:
	sta zp_transport
	ldx #$1f	;object_max
@next:
	lda object_tile_type,x
	and #animation_mask
	cmp zp_transport
	bne @skip
	lda object_xpos,x
	cmp player_xpos
	bne @skip
	lda object_ypos,x
	cmp player_ypos
	beq @remove_from_map
@skip:
	dex
	cpx #$08	;object_inanimate_first
	bcs @next
	bcc @done
@remove_from_map:
	lda #$00
	sta object_tile_type,x
	sta object_tile_sprite,x
@done:
	lda tile_under_player
	sta player_transport
	rts
```

### Fix
Replace the @find_empty_slot loop to count up to the max slot, starting from slot 0 or 8 depending on the current location being towne or world.

```
@find_empty_slot:
	ldx #$00
	lda current_location
	bne @next	;$00 == loc_world
	ldx #$08	;object_inanimate_first
@next:
	lda object_tile_type,x
	beq @exit_transport
	inx
	cpx #$20	;object_last
	bcc @next
@random_slot:
[...]
```

Change the do_board loop to always check every slot. To save a few bytes, X is pre-decremented and checked for -1, eliminating the @skip section.

```
do_board:
	sta zp_transport
	ldx #$20	;object_last  CHANGED
@next:
	dex			; ADDED
	bmi @done	; ADDED
	lda object_tile_type,x
	and #animation_mask
	cmp zp_transport
	bne @next	; CHANGED
	lda object_xpos,x
	cmp player_xpos
	bne @next	; CHANGED
	lda object_ypos,x
	cmp player_ypos
	bne @next	; CHANGED
@remove_from_map:
	lda #$00
	sta object_tile_type,x
	sta object_tile_sprite,x
@done:
	lda tile_under_player
	sta player_transport
	rts
```

***
## Two ladders in dungeon "Wrong" are mis-matched.

### Symptom
Level 3 has a ladder down that leads to a corridor of money chests. The corresponding ladder up is misaligned, located one square north of where you enter.

Level 8 has a ladder up, to the east of the Altar of Love, for which there is no corresponding ladder down. It's a one-way trip.

### Analysis
It was pointed out to me that the retail DOS edition fixed both of these, by relocating the level 4 ladder and by introducing a level 7 ladder. These can be seen in the maps generated from its data files at the [Ultima Codex](https://wiki.ultimacodex.com/wiki/Wrong_(Ultima_IV)).

Replicating the fix is as simple as changing the relevant bytes in the level maps of this dungeon. Byte value $10 is a ladder up, $20 is a ladder down. ($40 is a chest and $00 is empty.)

See the section "Some dungeon rooms lack proper entry placements" for more detail about the data layout of the dungeon maps.

### Fix
```
patches/underworld/DNG3.prg.patch

offset(00da)
    match(f0 00 00 00 00 00 f0 10)
  replace(f0 00 00 00 00 00 f0 40)

offset(00e2)
    match(f0 00 f0 d2 f0 00 f0 40)
  replace(f0 00 f0 d2 f0 00 f0 10)

offset(019a)
    match(f0 00 00 f0 00 00 f0 40)
  replace(f0 00 00 f0 20 00 f0 40)
```

***
## Dungeon "Covetous" has a room whose east exit is obstructed.

### Symptom
In level 7 there is a secret exit in the east wall of the middle room, opened by a trigger against the west wall. However, for reasons unknown, there is a wall placed across the alcove that grants access to the eastern exit, so it cannot be reached.

This is especially problematic if the room is _entered_ from the east. This will be the case if the player descends from level 6 via the up/down ladder at sextant coordinate A'F", A'B"—the one from which both orbs can be seen. If the player enters in this fashion, they can't get out the way they came in because it requires the secret trigger to open; neither can they reach the secret trigger since their way out of the alcove is blocked by this wall. They'll find themselves trapped in the room with no recourse but to commit suicide with a field spell or rebooting the game.

### Analysis
The obstruction wall was removed in the retail Commodore 64 and DOS editions of the game. It makes sense to do so for Apple II as well.

See the section "Some dungeon rooms lack proper entry placements" for more detail about the data layout of the dungeon maps.

### Fix
```
patches/underworld/DNG.bin.patch

offset(4bb7)
    match(7F 16 16 16 16 16 16 7F 16 16 7F)
  replace(7F 16 16 16 16 16 16 16 16 16 7F)
```

***
## Cooldown timer for Hawkwind's virtue reward should match timer for shrine.

### Symptom
Every time you talk to Hawkwind you are awarded Spirituality virtue points. This is inconsistent with meditating at shrines, where the reward is only granted if 100 turns have passed since your previous meditation.

### Analysis
Both cooldown timers use the same memory location, `last_meditated` ($0019). However, the shrine correctly compares it against the third byte of the move counter (nnnnNNnn) to measure passage of time, whereas the Hawkwind code (SHP9) mistakenly compares it against the fourth byte (nnnnnnNN).

The effect is that Hawkwind _fails_ to award points exactly 100 moves later, but otherwise _grants_ them. This is clearly the opposite of the design intent.

### Fix
One byte needs adjustment to check the correct memory location.
```
src/patchedgame/towne/SHP9.s

$8A02: A5 1E               LDA move_counter + 2    ; was + 3  (A5 1F)
$8A04: C5 19               CMP last_meditated
$8A06: F0 13               BEQ @done
$8A08: 85 19               STA last_meditated
```

***
## Cooldown timer for reagent searches should not reset when search finds non-reagents.

### Symptom
By design, searching for Mandrake or Nightshade only succeeds if 10 turns have passed since the previously successful search.

However, the counter will aggressively reset upon a successful search for ANY item on the Britannia world map, including quest items, not just reagents.

### Analysis
It's difficult to determine if this was a deliberate design decision or an unintended side effect. Having the counter reset in the code sequence for "YOU FIND" actually takes more bytes than if it were in both reagent sequences. In this location it has to re-load and re-mask the relevant move-counter byte. This suggests code compactness was not a consideration for this placement.

It seems to me that finding a quest item should not reset the cooldown timer for reagents, since only reagents check for the timer expiration. In practice there are no quest items near enough to a reagent farm to suggest that one should deliberately interfere with the other. The only time a player might notice is by using a particular series of Blink spells, or by coincidence having the move counter roll over to the same tens-place digit every hundred moves or so (this is a quirk of expediently storing only the tens digit for comparison rather than actually using a proper countdown timer).

For this release I've decided to change the behavior and make them independent. I did not fix the hundred-moves cycle ... perhaps I should.

### Fix
Relocate the store from `print_you_find` to both `@found` routines.

```
src/patchedgame/britannia/SEAR.s

print_you_find:
[...]
<<< $8851: A5 1F               LDA move_counter + 3
<<< $8853: 29 F0               AND #$F0
<<< $8855: 85 1A               STA last_found_reagent

find_mandrake:
[...]
$8872: A5 1F               LDA move_counter + 3
$8874: 29 F0               AND #$F0
$8876: C5 1A               CMP last_found_reagent
$8878: D0 03               BNE @found
$887A: 4C 0A 88            JMP print_nothing_here
@found:
  >>>: 85 1A               STA last_found_reagent
$887D: 20 41 88            JSR print_you_find
$8880: 20 21 08            JSR j_primm  ;b'MANDRAKE ROOT!\r\x00'

find_nightshade:
[same]
```


***
# COSMETIC MISTAKES

***
## Combat animations are erratic for certain types of foe.

### Symptom
Attacking an interactable object of a type that lacks animation frames will cause its sprite in combat to flicker between the expected tile and an inappropriate one.

Affected objects include:
* Injured/sleeping person
* Water in Castle Britannia
* Lords and Ladies in castles
* Ankh in Cove
* Campfire in Yew
* Right-facing horse in Paws, or your own dismounted steed
* Chests dropped by killed townespeople

### Analysis
Chests should not really be attackable. On the world map, object slots $00-$07 are reserved for attackable foes, and slots $08-$1F are reserved for chests and transports; thus dropped chests already cannot be attacked on the world map. On a towne map, however, all object slots are shared between the towne's NPC population and any dropped items such as chests or transports. Pre-placed chests are not attackable, as they are present in the map data rather than the object table, but dropped chests are vulnerable to attack.

The simplest place to exempt them from attack is in the same place Whirlpools and Twisters are exempted:

```
src/patchedgame/program/ULT4.s

cmd_attack:
[...]
$4713: BD 60 EE            LDA object_tile_type,X
$4716: C9 8C               CMP #tile_whirlpool
$4718: F0 F4               BEQ @nothing_there
$471A: C9 8E               CMP #tile_twister
$471C: F0 F0               BEQ @nothing_there
```

The rest of the known flickering object types may legitimately be attacked; we just have to fix their animation logic. The `idle_combat` routine correctly assigns 4 frames of animation for anything type $90 or above; everything else is assumed to have 2 frames, which is actually only true for type ranges $20-$2F, $50-$5F, and $80-$8F.

For 2 of the 6 flickering types, we can find proper foe types that look similar enough to substitute:
* Lords and Ladies $1F => class Paladin $2A
* Injured/sleeping person $38 => beggar $58

For 2 more of the 6 flickering types, their lower neighbor is similar enough to approximate animation in a more pleasing way than their upper neighbor. For these we can simply swap in the lower neighbor to match the existing logic of the animation routine, which randomly takes the tile number as given or adds one to it:
* Water $02 => Water $01
* Horse $15 => Horse $14

```
src/patchedgame/program/SUBS.s

$0B81: 20 4A 15            JSR rand
$0B84: 29 01               AND #$01  ;randomly add 0 or 1
$0B86: 18                  CLC 
$0B87: 7D 50 EF            ADC combat_foe_tile_type,X
$0B8A: 9D 60 EF            STA combat_foe_drawn_tile,X
```

For the remaining 2 flickering types, there is no suitable visual substitute in the entire sprite sheet. They must remain static and not animate in combat. For these we can add exemptions in the animation routine, the same way it already exempts sleeping objects (such as from a sleep spell).

```
src/patchedgame/program/SUBS.s

$0B70: BD 50 EF            LDA combat_foe_tile,X
$0B73: F0 47               BEQ @next
$0B75: BD 70 EF            LDA combat_foe_slept,X
$0B78: D0 3C               BNE @dontanim
$0B7A: BD 50 EF            LDA combat_foe_tile,X
$0B7D: C9 90               CMP #$90
[...]                      BCS ...
```

The last remaining problem is how these objects are described in combat. For the 2 that we substituted legitimate foe types, they will appear and behave exactly as those substitutes. The rest are misleadingly described as "phantoms", the catch-all label for any object type the game cannot find in its foe table. To properly fix this we will need to add entries in the string table and patch the display code to find them.

We do not need to patch the foe strength table. The existing logic will use a bitmask to pick a value from some other type. There is no compelling reason to choose different values than the ones fate has already chosen:
* Water => Mage class
* Horse => Bard NPC
* Ankh => Bull
* Campfire => Paladin class


### Fix
Exempt Chest from attack:

```
src/patchedgame/program/ULT4.s

cmd_attack:
[...]
	lda object_tile_type,x
	cmp #tile_chest     ; BUGFIX
	beq @nothing_there  ; BUGFIX
	cmp #tile_whirlpool
	beq @nothing_there
```

Substitute alternate animation sprites:

```
do_attack:
	ldx zp_index1
	lda object_tile_type,x
; BUGFIX: bad animations if you attack towne characters of these types.

	cmp #tile_human_prone
	bne :+
	lda #tile_beggar

:	cmp #tile_water_shallow
	bne :+
	lda #tile_water_coast

:	cmp #tile_walk
	bne :+
	lda #tile_class_paladin

:	cmp #tile_horse_east
	bne :+
	lda #tile_horse_west

: ;BUGFIX end
	sta foe_type_encountered
```

Exempt Ankh and Campfire from animating:

```
$0B6B: BD 50 EF            LDA combat_foe_tile,X
$0B6E: F0 4F               BEQ @next
$0B70: C9 3D               CMP #tile_anhk          ; BUGFIX
$0B72: F0 45               BEQ @dontanim           ; BUGFIX
$0B74: C9 4B               CMP #tile_camp_fire     ; BUGFIX
$0B76: F0 41               BEQ @dontanim           ; BUGFIX
$0B78: BD 70 EF            LDA combat_foe_slept,X
$0B7B: D0 3C               BNE @dontanim
$0B7D: BD 50 EF            LDA combat_foe_tile,X
$0B80: C9 90               CMP #$90
[...]                      BCS ...
```

Add strings:

```
src/patchedgame/program/SUBS.s

strings:
[...]
	msbstring "SPIRITUALITY"
	msbstring "HUMILITY"
	; BUGFIX: added for special NPCs so they're not "phantoms"
	msbstring "WATER"
	msbstring "HORSE"
	msbstring "ANKH"
	msbstring "CAMPFIRE"

src/include/strings.i

	string_water = $9f
	string_horse = $a0
	string_ankh = $a1
	string_campfire = $a2

src/patchedgame/program/ULT4.s

print_target_name:
[...]
@inanimate:
	ldx #4
:	cmp special_type,x
	beq :+
	dex
	bne :-
:	lda special_string,x
	jmp @print

special_type:
	.byte 0
	.byte tile_water_coast
	.byte tile_horse_east
	.byte tile_anhk
	.byte tile_camp_fire
special_string:
	.byte string_phantom
	.byte string_water
	.byte string_horse
	.byte string_ankh
	.byte string_camp_fire
```

***
## Spelling, capitalization, and grammar.

Some of the changes include:
* Shrine advice: "to be avioded!" => "avoided"
* Shrine advice: "for tis an evil thing" => "for 'tis an evil thing"
* Shrine advice: "thy lifes blood" => "thy life's blood"
* Shrine advice: "actions speak well thee" => "actions speak well of thee"
* Shop: "sulfer ash" => "sulfur"
* Shop: "a bargan" => "a bargain"
* Shop: "the ultima in non-magic" => "the ultimate in non-magic" :-)
* Pub rumor: "For navagation" => "navigation"
* Pub rumor: "but, only the one who knows where it lies is [person]" => "but, the only one who knows"
* Lord British: "The fair towne of Moonglow on Dagger Isle, is where" => "Moonglow, on Dagger Isle, is where"
* Gypsy: "Thou has been" => "Thou hast been"
* Gypsy: "Thou may deny" => "Thou mayst deny"
* Descriptions: "dispell" => "dispel"
* Descriptions: "ressurect" => "resurrect"
* Descriptions: "tremmor" => "tremor"
* Descriptions: "Serpants Hold" => "Serpent's Hold"
* Descriptions: "Hylothe" => "Hythloth"
* Descriptions: "alter" => "altar"
* Spell cast: "WH0" => "WHO" (zero with slash on Apple font)
* Various: "doth thou" => "dost thou"
* Hawkwind: "atribute" => "attribute"
* Dialogue: "on guard!" => "en garde!"
* Dialogue: "sailer" => "sailor"
* Dialogue: "magic missle" => "magic missile"

There are dozens more. Consult the [diff](https://github.com/sean-gugler/u4remasteredA2/commit/222d9c81cb61ccada393e31b91689b7cc5c26e9d#diff-b349aa407128780444510db6644cb5a0ea42339b2a833a229ca53830a8c9894c) if you want to see them all.

***
## Katrina prints both excuses if virtue is too low

### Symptom
In response to JOIN, if you have not accrued enough virtue points to recruit Katrina, this message is printed:
```
THOU ART NOT HUMBLEEXPERIENCED ENOUGH FOR ME TO JOIN THEE.
```

### Analysis
There is a single routine for all characters that prints their rejection reasons. The sub-section for Katrina / Humility is lacking an RTS instruction (ReTurn from Subroutine), so it continues into the next section intended for Experience. No other characters or virtues have this problem.

```
src/patchedgame/towne/talk.s

$8B55: 20 21 08            JSR j_primm
$8B58: [...]               .BYTE "THOU ART NOT"
$8B66: 20 EB 8C            JSR decline_reason
[...]
decline_reason:
$8CEB: A6 D8               LDX zp_number
$8CED: D0 0B               BNE @compassionate
[...]                      [...]

@spiritual:
$8D4E: CA                  DEX 
$8D4F: D0 0E               BNE @humble
$8D51: 20 21 08            JSR j_primm
$8D54: D3 D0 C9 [...]      .BYTE "SPIRITUAL"
$8D5E: 60                  RTS 

@humble:
$8D5F: CA                  DEX 
$8D60: D0 0A               BNE @experienced
$8D62: 20 21 08            JSR j_primm
$8D65: C8 D5 CD [...]      .BYTE "HUMBLE"
                     ;bug: RTS missing

@experienced:
$8D6C: 20 21 08            JSR j_primm
$8D6F: C5 D8 D0 [...]      .BYTE "EXPERIENCED"
$8D7B: 60                  RTS 
```

### Fix
Add the missing RTS.


***
## Ztats display of 3-part key is truncated if you have bell or book but not candle.

### Symptom
If you have bell or book but not candle, display of the 3-part key is truncated.

```
Should be:
BELL BOOK
3-PART KEY: TLC

Seen instead:
BELL BOOK
LC
```

### Analysis
The code that skips printing "CANDL" branches too far ahead. It seems likely that this branch targeted the next "local" label when instead it should have targeted a "named" label. (This assumes the assembler that was used for development supported that kind of labeling; the observed pattern fits this guess.) Possibly the label in question was given a name later, to be used as a direct jump target from somewhere else, but the local branch instruction was not updated.

In the following reconstructed disassembly, the miscalculated branch at $6206 jumps to $6234.
```
src/patchedgame/program/ULT4.s

display_items:
$61D9: AD 0E ED            LDA bell_book_candle
$61DC: F0 33               BEQ display_3_part_key
$61DE: 20 84 62            JSR next_line
$61E1: AD 0E ED            LDA bell_book_candle
$61E4: 29 04               AND #item_flag_bell
$61E6: F0 09               BEQ :+
$61E8: 20 21 08            JSR j_primm
$61EB: C2 C5 CC CC A0 00   .BYTE "BELL "
$61F1: AD 0E ED    :       LDA bell_book_candle
$61F4: 29 02               AND #item_flag_book
$61F6: F0 09               BEQ :+
$61F8: 20 21 08            JSR j_primm
$61FB: C2 CF CF CB A0 00   .BYTE "BOOK "
$6201: AD 0E ED    :       LDA bell_book_candle
$6204: 29 01               AND #item_flag_candle
$6206: F0 2C               BEQ :+          ;MISCALCULATED BRANCH
$6208: 20 21 08            JSR j_primm
$620B: C3 C1 CE C4 CC 00   .BYTE "CANDL"
display_3_part_key:     ;<--- PROBABLY USED TO BE A NAMELESS LABEL ':'
$6211: AD 0F ED            LDA threepartkey
$6214: F0 36               BEQ display_horn_etc
$6216: 20 84 62            JSR next_line
$6219: 20 21 08            JSR j_primm
$621C: B3 A0 D0 [...]      .BYTE "3 PART KEY:"
$6228: AD 0F ED            LDA threepartkey
$622B: 29 04               AND #key3_flag_truth
$622D: F0 05               BEQ :+
$622F: A9 D4               LDA #'T'
$6231: 20 24 08            JSR j_console_out
$6234: AD 0F ED    :       LDA threepartkey   ;<--- LANDS HERE
$6237: 29 02               AND #key3_flag_love
$6239: F0 05               BEQ :+
$623B: A9 CC               LDA #'L'
$623D: 20 24 08            JSR j_console_out
$6240: AD 0F ED    :       LDA threepartkey
$6243: 29 01               AND #key3_flag_courage
$6245: F0 05               BEQ display_horn_etc
$6247: A9 C3               LDA #'C'
$6249: 20 24 08            JSR j_console_out
display_horn_etc:
[...]
```

### Fix
A one-byte patch can be applied to adjust the miscalculated branch, changing 2C to 09.

```
$6201: AD 0E ED    :       LDA bell_book_candle
$6204: 29 01               AND #item_flag_candle
$6206: F0 09               BEQ display_3_part_key  ;FIXED
```


***
## Ankh doesn't immediately update after attacking townsfolk and losing virtues.

### Symptom
Attacking someone in a towne will cause the player to lose virtue points for compassion, justice, and honor. If the player was an avatar in any of these virtues, they will lose that avatar status. However, the symbol in the status window that displays current avatar attributes does not change until some time later.

### Analysis
In other cases where avatar status is lost, the 'j_update_status' routine is called immediately. This call is missing from the part of the 'cmd_attack' routine that penalizes virtue points.

### Fix
Add the missing call after all virtues are decremented.

```
cmd_attack:
[...]
$474E: A0 01               LDY #virtue_compassion
$4750: A9 05               LDA #$05
$4752: 20 71 85            JSR dec_virtue

$4755: A0 03               LDY #virtue_justice
$4757: A9 03               LDA #$03
$4759: 20 71 85            JSR dec_virtue

$475C: A0 05               LDY #virtue_honor
$475E: A9 03               LDA #$03
$4760: 20 71 85            JSR dec_virtue

$4763: 20 45 08            JSR j_update_status   <-- BUGFIX
```


***
## Lord British says Moonglow is on the wrong island.

### Symptom
In conversation, part of Lord British's response to "HONESTY" mentions "MOONGLOW ON DAGGER ISLE." However, Moonglow is actually on Verity Isle, according to the printed map that came with the game.

### Analysis
This mistake was corrected on a later pressing of the game, apparently. The "Ultima4_original.zip" contributed in 2005 by "Marvin" claims to be factory authentic, and has several fixes that are not present in the edition that 4am contributed.

### Fix
Simply replace the text DAGGER with VERITY. Conveniently, they're the same length.


***
## The conversational response to "LOOK" has a redundant word.

### Symptom
In conversation with Calabrini in Moonglow, for example, the response to "LOOK" is:
```
YOU SEE A
A TALL MAGE.
```

### Analysis
The article "A" is printed twice. It was presumably added to most of the NPC descriptions when the creators realized "A" is not universally applicable. Sometimes "AN" or "THE" is more appropriate.

The extraneous article is even more glaring with Inoo in Moonglow, for example:
```
YOU SEE A
AN OLD GYPSY.
```

This mistake was corrected on a later pressing of the game, apparently. The "Ultima4_original.zip" contributed in 2005 by "Marvin" claims to be factory authentic, and has several fixes that are not present in the edition that 4am contributed.

### Fix
The official patch replaced the letter 'A' with a space. When recompiling from source, we can simply delete both 'A' and the space before it.


***
## After donating blood, healer's name always becomes "Pendragon".

### Symptom
Each healer has a unique name. No matter which healer you visit, though, after donating blood the game prints thier name as "Pendragon" thereafter.

### Analysis
The delay routine while donating blood uses the zero-page address `$EA` to count down the delay. This is the same address used to store the "current shop" number. This is mostly harmless, since it is only consulted for offset in the string table, such as when printing the healer's name.

In looking for a better zero-page address to use, we may as well choose one that is already used in the healer shop module `SHP5.s`. It is tempting to re-use `zp_count` since its other use is well-localized and temporary, and semantically it makes good sense for a delay value. Unfortunately that address (`$F0`) is also used somewhere inside the call to `j_update_view` within the delay loop.

Instead we'll re-use `$D8`. That address is stable and otherwise unmodified during the loop. Its existing symbol `zp_price` makes no sense here though, so we'll introduce a new symbol `zp_delay` at the same address.

### Fix
At the top of `SHP5.s`, add the new symbol:
```
zp_delay = $d8  <-- added
zp_price = $d8
zp_index = $ea
zp_count = $f0
```

In the `yes_donate` routine, replace `zp_index` with `zp_delay`:
```
	lda #$0a     ;delay 10 update cycles
	sta zp_delay       ; <-- was zp_index
:	jsr j_update_view
	dec zp_delay       ; <-- was zp_index
	bne :-
```


***
# ENHANCEMENTS

The items in this section are intended to be invisible unless deliberately invoked. This allows a player to enjoy the experience of the original design without overt intrusion of anything "non-canon".

The one exception is arguably my modification to the library puzzle. I hope purists will consider this in the same spirit as correcting grammar mistakes. If you object to such changes, feel free to fork this project or simply play the retail edition; it is eminently playable despite the flaws listed on this page, if one is careful to avoid them. (The stack issues can be mitigated by occasionally saving the game and rebooting.)

***
## Allow quit-&-save in dungeon.

### Goal
The retail edition only allows quitting and saving current game status while on the overworld. Since dungeon expeditions can last quite long, it would be convenient to be able to save the game there also.

### Analysis
Saving the game writes three files to disk:
* PRTY ($0000 - $0020) holds various game variables, such as the move counter, current transport, and player location.
* ROST ($EC00 - $EDFF) holds inventory and characteristics for the entire player roster, such as health points, gold, and spells.
* LIST ($EE00 - $EEFF) holds the state of all objects on the map.

Those memory areas contain all the values needed to preserve the game state on the overworld, of course. But they also contain everything needed while in the dungeon:
* PRTY contains game_mode, which can be mode_world($01) or mode_dungeon($03)
* PRTY contains all X,Y coordinates used while in the dungeon, including not just current position but the overworld position to return to upon exit.
* PRTY contains the current dungeon level and light duration.
* LIST contains dungeon objects while in the dungeon. The overworld objects are temporarily written to the file TLST already, so that they may be restored upon exiting the dungeon.

Only three pieces of code need to be changed to permit dungeon saving, all in `src/patchedgame/program/ULT4.s`
1. The "Quit" command handler needs to allow `mode_dungeon`
2. Loading the game state at startup needs to detect `mode_dungeon`
3. The dungeon startup code needs to be refactored so saved state can be preserved.

### Implementation

#### *Quit command*
The handler checks explicitly for `current_location == loc_world`, so we will add a check for `game_mode == mode_dungeon` as well. The Britannia disk is already prompted before save; we will add an additional prompt after save to re-insert the dungeon disk if necessary. Conveniently, `mode_world(0) + 1 == disk_britannia(1)` and `mode_dungeon(2) + 1 == disk_dungeon(3)`, so we can use simple arithmetic for this code logic.

```
cmd_quit:
$58D1: 20 21 08            JSR j_primm
$58D4: D1 F5 E9 F4 [...]   .BYTE "Quit & save..."
$58E4: 20 4B 59            JSR @print_move_count

---> : A5 0B               LDA game_mode
---> : 85 D8               STA zp_save_reg1    ; Value for j_request_disk after save
---> : E6 D8               INC zp_save_reg1    ; disk# = game_mode + 1
---> : C9 03               CMP #mode_dungeon
---> : F0 07               BEQ :+

$58E7: A5 0A               LDA current_location
$58E9: F0 03               BEQ :+
$58EB: 4C A1 41            JMP done_not_here

$58EE: A9 00       +       LDA #music_off
$58F0: 20 20 03            JSR music_ctl
$58F3: A9 02               LDA #disk_britannia
$58F5: 20 42 08            JSR j_request_disk
$58F8: 20 1B 08            JSR j_primm_cout
$58FB: 84 C2 D3 C1 [...]   .BYTE "BSAVE LIST,A$EE00,L$100"
$5914: 84 C2 D3 C1 [...]   .BYTE "BSAVE ROST,A$EC00,L$200"
$592D: 84 C2 D3 C1 [...]   .BYTE "BSAVE PRTY,A$0,L$20"

---> : A5 D8               LDA zp_save_reg1
---> : 20 42 08            JSR j_request_disk

$5943: A9 01               LDA #music_main
$5945: 20 20 03            JSR music_ctl
$5948: 4C 75 63            JMP cmd_done
```

#### *Loading from saved files*
At game startup we need to detect if the value `mode_dungeon` was stored for the variable `game_mode` in the PRTY save file. If so, make sure a few not-saved zero-page variables are initialized, then jump to the dungeon startup code instead of the overworld startup.

This code must come after the balloon initialization, or strange behavior may occur upon exiting the dungeon, such as beginning to wind-drift without a balloon.
```
load_saved_map:
$4063: 20 1B 08            JSR j_primm_cout
$4066: 84 C2 CC CF [...]   .BYTE "BLOAD LIST,A$EE00"
$4079: 84 C2 CC CF [...]   .BYTE "BLOAD ROST,A$EC00"
game_start:
[...]
$408F  85 F4               STA balloon_movement
;---> ENHANCEMENT BEGIN
$4091: A5 0B               LDA game_mode
$4093: C9 03               CMP #mode_dungeon
$4095: D0 10               BNE @start_in_world

$4097: A9 00               LDA #$00
$4099: 85 0B               STA game_mode       ;mode_suspended
$409B: 85 F5               STA wind_direction  ;wind_dir_west
$409D: A9 FF               LDA #$FF
$409F: 85 CD               STA music_volume
$40A1: 20 31 51            JSR load_dungeon    ;new routine, see next section below
$40A4: 4C 11 64            JMP cmd_done

@start_in_world:
;---> ENHANCEMENT END
[...]
$4097: A9 01               LDA #$01
$4099: 85 0B               STA game_mode       ;mode_world
$409B: 85 F5               STA wind_direction  ;wind_dir_north
[...]
$40A3: A9 FF               LDA #$FF
$40A5: 85 CD               STA music_volume
[...]
```

#### *Dungeon startup code*
The retail edition first loads the dungeon code, then initializes the game-state variables assuming entry from the surface cave mouth. We will extract the loading portion (including music) into a new subroutine. This way loading a saved game can retain the state variables exactly as saved from last session.

```
begin_dng_load:
$511B: 20 31 51            JSR load_dungeon   ; <-- ADDED
; SECTION "A" WAS HERE
$511E: A9 01               LDA #dng_dir_east
$5120: 85 10               STA dng_direction  ; stored with PRTY
$5122: A5 FA               LDA temp_x
$5124: 85 00               STA player_xpos    ; stored with PRTY
$5126: A5 FB               LDA temp_y
$5128: 85 01               STA player_ypos    ; stored with PRTY
$512A: A9 00               LDA #$00
$512C: 85 0C               STA dungeon_level  ; stored with PRTY
; SECTION "B" WAS HERE
$512E: 4C 11 64            JMP cmd_done

load_dungeon:
; SECTION "A"
$5131: A9 00               LDA #music_off
$5133: 20 20 03            JSR music_ctl
$5136: A9 04               LDA #disk_dungeon
$5138: 20 42 08            JSR j_request_disk
$513B: 20 1B 08            JSR j_primm_cout
$513E: 84 C2 CC CF [...]   .BYTE "BLOAD DNGD,A$8C00"
$5152: 20 5E 51            JSR load_map_dungeon
$5155: A9 03               LDA #mode_dungeon
$5157: 85 0B               STA game_mode      ; stored with PRTY
; SECTION "B"
$5159: A9 C4               LDA #music_Dungeon
$515B: 20 20 03            JSR music_ctl

$515E: 60                  RTS                ; <-- ADDED
```

41 additional bytes were needed to implement this feature. Several optimizing rewrites were needed to fit it. See the section below on "Space Optimizations".


***
## Select an active character in combat for faster exploration in dungeon rooms.

### Goal
Back-port a useful feature from Ultima V and direct all in-combat commands to a single character, instead of taking turns through each character.

### Analysis
This feature is imported nearly verbatim from the Commodore 64 Remastered edition. Only `active_char_combat_start` is changed: skip the call to `j_clearkbd` and just RTS.

### Implementation
The hooks are injected as follows:

```
src/patchedgame/program/ULT4.s

begin_combat:
$716E: A9 02               LDA #music_combat
$7170: 20 20 03            JSR music_ctl
---> : 20 06 FB            JSR j_active_char_combat_start
$7173: 2C 10 C0            BIT hw_STROBE
$7176: A9 00               LDA #$00
$7178: 85 B8               STA key_buf_len
start_players_turn:
---> : 20 09 FB            JSR j_active_char_player_turn
; $717A: A9 01               LDA #$01              ;REMOVE
; $717C: 85 D4               STA curr_player       ;REMOVE
$717E: 85 C5               STA curr_player_turn
[...]
@check_fled_or_slept:
$7194: A6 D4               LDX curr_player
$7196: BD 9F EF            LDA combat_player_tile-1,X
$7199: F0 F6               BEQ @end_turn
$719B: C9 38               CMP #$38     ;#tile_human_prone
$719D: F0 F2               BEQ @end_turn
---> : 20 0C FB            JSR j_active_char_check
; $719F: 20 4B 08            JSR j_update_view     ;REPLACE
$71A2: 20 F2 84            JSR invert_player_name
[...]
@invalid_key:
---> : 20 0F FB            JMP j_active_char_check_command
; $721B: 4C 51 41            JMP done_what         ;REPLACE
combat_cmd_done:
$721E: A5 C5               LDA curr_player_turn
```

See `src/trainer/TRAINERS.s` for the actual routines called by the above hooks.


***
## Trainer menu to optionally enable cheat codes.

### Goal
During the initial loading screen, press 'T' to see the "Trainer" menu and enable cheat codes.

### Analysis
The menu layout and code were ported nearly verbatim from the Remastered edition for Commodore 64. Adjustments were made to accommodate Apple arrow keys and lack of color highlighting.

I chose to make the menu hidden unless invoked because I prefer the aesthetic of preserving the original experience as much as possible. I'm not against enhancements, but if they can be invisible and non-intrusive to those who would rather ignore them, so much the better.

### Implementation
The INIT routine concludes with running the BOOT file at $6000. It is a simple matter to conditionally run the MENU file instead, at the same address, which will then delegate to the BOOT file upon conclusion, overwriting itself.

```
src/patchedgame/program/INIT.s

$4126: 20 1B 08            JSR j_primm_cout
$4129: 84 C2 CC CF [...]   .BYTE "BLOAD SHP1"
$4135: 84 C2 CC CF [...]   .BYTE "BLOAD TBLS,A$E000"
$4148: 84 C2 CC CF [...]   .BYTE "BLOAD HTXT,A$E400"
; begin modification
$415B: 00                  .BYTE 0
$415C: AD 00 C0            LDA hw_KEYBOARD
$415F: C9 54               CMP #'T'
$4161: F0 16               BEQ trainer_menu
$4163: 20 1B 08            JSR j_primm_cout
$4166: 84 C2 D2 D5 [...]   .BYTE "BRUN BOOT,A$6000"
$4178: 00                  .BYTE 0
trainer_menu:
$4179: 20 1B 08            JSR j_primm_cout
$417C: 84 C2 D2 D5 [...]   .BYTE "BRUN MENU,A$6000"

src/patchedgame/program/MENU.s

done:
$6018: 20 1B 08            JSR j_primm_cout
$601B: 84 C2 D2 D5 [...]   .BYTE "BRUN BOOT,A$6000"
$602D: 00                  .BYTE 0
```

For simplicity I chose to store the trainer settings, as selected by the player, in an otherwise unused area of memory that remains untouched throughout game play. There is a gap between the largest overlay and DOS 3.3 that I chose to exploit for this purpose.

DOS initially occupies $9600 - $BFFF, but after the "MAXFILES 1" command early in the INIT routine, the area from $9600 - $9AA5 is released. (MAXFILES is initally 3; each file table occupies $253 bytes: $100 data, $100 track/sector list, $2D file control block, $1E file name, $08 pointers to data/ts_list/fcb/next_table.)

Overlays are loaded at $8800, the largest of which is LORD, ending at $998C. This leaves a gap of $119 bytes from $998D - $9AA5.

I chose to reserve 16 bytes at $9A90 - $9A9F for trainer settings. The trainer routines directly check these memory locations to determine if each trainer is active or not.

Furthermore, since I am already freely adjusting byte counts with other source modifications, I decided not to mimic MagerValp's approach of preserving the byte count of the original code. Instead of replacing existing bytes with JSR to external trainers, I directly injected patch code into the places needed.


***
## Trainers for free items.

### Goal
To alleviate grinding for players who dislike that aspect of gameplay, make certain inventory items freely available, never consumed.

### Analysis
These can all be done with simple patches to skip the checks for possession and corresponding decrements.

Items selectable in the Trainer menu include:
* Unlimited Magic
* Unlimited Food
* Unlimited Torches
* Unlimited Keys
* Unlimited Gems

### Implementation
```
src/patchedgame/program/ULT4.s

choose_spell:
---> : AD 90 9A            LDA trainer_magic
---> : D0 3C               BNE @trainer_magic
$48D3: AC 21 49            LDY current_spell
$48D6: B9 40 ED            LDA mixtures,Y
$48D9: D0 03               BNE :+
$48DB: 4C E0 41            JMP done_have_none
[...]
@deduct_mp:
$490D: 91 FE               STA (ptr1),Y
@trainer_magic:                  ; <--- added label
$490F: AD 21 49            LDA current_spell
[...]
$491E: 6C FE 00            JMP (ptr1)

cmd_ignite:
$5592: 20 21 08            JSR j_primm
$5595: C9 E7 EE E9 [...]   .BYTE "Ignite torch!"
---> : AD 92 9A            LDA trainer_torch
---> : D0 0A               BNE :+
$55A4: A0 08               LDY #party_stat_torches
$55A6: 20 4F 85            JSR dec_stat
$55A9: B0 03               BCS :+
$55AB: 4C E0 41            JMP done_have_none
$55AE: A9 64       :       LDA #100
$55B0: 85 11               STA light_duration

cmd_jimmy_lock:
---> : AD 93 9A            LDA trainer_jimmy
---> : D0 0A               BNE :+
$55E3: A0 0A               LDY #party_stat_keys
$55E5: 20 4F 85            JSR dec_stat
$55E8: B0 03               BCS :+
$55EA: 4C E0 41            JMP done_have_none
$55ED: A9 3B       :       LDA #tile_door_unlocked

cmd_peer_gem:
$585E: 20 21 08            JSR j_primm
$5861: D0 E5 E5 F2 [...]   .BYTE "Peer at "
---> : AD 94 9A            LDA trainer_peer
---> : D0 0A               BNE :+
$586A: A0 09               LDY #party_stat_gems
$586C: 20 4F 85            JSR dec_stat
$586F: B0 03               BCS :+
$5871: 4C 51 41            JMP done_what
$5874: 20 21 08    :       JSR j_primm
$5877: E1 A0 E7 E5 [...]   .BYTE "a gem!"

eat_food:
$65FE: 85 D8               STA zp_number1
$6600: F8                  SED 
---> : AD 91 9A            LDA trainer_food
---> : D0 3B               BNE @done
[...]
$662C: D8          @done:  CLD 
$662D: 60                  RTS
```


***
## Trainer to steer the balloon.

### Goal
During ordinary play, the only way to control movement while aloft in the balloon is indirectly by using spells to control the wind. With this trainer active, the balloon ignores wind and the player may freely travel with ordinary movement commands, unhindered by terrain.

I have taken MagerValp's trainer one step further and allowed the balloon to climb altitude twice. The first climb reaches steering height; a second climb reaches wind height, during which the balloon behaves as it does without the trainer. Conversely, descending from wind height returns the player to steering height, and a second descent will attempt to land the balloon.

### Analysis
There are two game variables related to the balloon. The retail edition happens to keep them in sync at all times, but we are lucky they did not take the optimization of folding them into a single variable; it is very convenient for developing this trainer that their two purposes are kept apart.

* `terrain_occlusion` is checked by the line-of-sight calculations while rendering the world map.
* `balloon_movement` is checked by command validation routines and the wind drifting routine.

For our needs, we can leave the first alone and alter the second from having two states to having three states.

The values for `terrain_occlusion` and `trainer_balloon` are therefore unchanged from the retail and C64 editions, respectively.

| VARIABLE | on | off |
| - | - | - |
| `terrain_occlusion` | $00 | $ff |
| `trainer_balloon` | $01 | $00 |

We are lucky again that `terrain_occlusion` is the only one stored in the saved game file. While it means we cannot distinguish between "steering" and "drifting" across a game reboot, it also means our saved games will remain compatible with the retail edition. (This would not be so if we were to write "steering" into a saved game, as the retail edition wouldn't know what to do with that value.) This also means we are free to re-assign different values to all states for `balloon_movement` to minimize the math needed for new code. The rest of this section explores which values might be optimal.

#### Choosing values for balloon movement states
There are several regions of code I needed to re-formulate. Using "L,D,S" as shorthand for Land, Drift, and Steer values, "M" as shorthand for the Movement variable, and "T,O" as shorthand for the current values of the Trainer and Occlusion variables:
```
1. LOAD      M := S if O && T, else D if O, else L
2. KLIMB     M := S if L && T, else D
3. DESCEND   M := S if D && T, else L if over grass
4. MOVE      allow if S
5. X-IT      allow if L
6. END TURN  skip mobs if D || S
7. TILE      skip effect if D || S
8. WIND      drift if D
```
SAVE needs no change regardless of how I re-assign values to `balloon_movement`. It will continue to disregard that variable and store only `terrain_occlusion`.

To use as few bytes as possible, I tried to lean heavily on flags Carry, Zero, and Negative, and instructions INX, DEX, INC, DEC, LSR, ASL, ORA, AND. My explorations focused on choosing the best three values among candidates -1, 0, 1, 2.

Note that `D || S == not L`, and that L or not L can be trivially tested by bending the rules of clean semantic separation and checking `terrain_occlusion` instead. Formulas that depend only on L are not affected by choice of values for `balloon_movement` and may be excluded from evaluation of candidate value-sets.

I've omitted the full code listings for each candidate here and simply summarized my results. The following table shows the number of additional bytes needed for a given set of L,D,S values. The three rows given show the choices that yielded the smallest results for Load, Klimb, and Descend, respectively. 
| L |  D | S | LOAD | KLIMB | DESCEND | MOVE | WIND | TOTAL |
| - |  - | - | - | - | - | - | - | - |
| 0 |  1 | 2 |   9 |  15 |  17 |  20 |   5 |  66 |
| 1 | -1 | 0 |  11 |  12 |  20 |  16 |   4 |  63 |
| 2 | -1 | 0 |  13 |  12 |  19 |  16 |   4 |  64 |

The overall winning set was 1, -1, 0. Implementations for this set are shown below.


### Implementation

All code is in `src/patchedgame/program/ULT4.s` except WIND, which is in `src/patchedgame/program/SUBS.s`.

Each region shows both retail and revised code for quick comparison. Code removed from retail is marked with a left arrow `<---`, and code added by revision is marked with a right arrow `--->`.

Each "Logic" statment from above is repeated to show the intended semantic effect, followed by a "Formula" in mathematical terms that mimics how the actual code implements the logic.

__LOAD__
* Logic
  * M := S if O && T, else D if O, else L
* Formula
  * M = O ? (T - 1) : (O + 1)
```
;      $00 occlude_on  => $01 landed
;      $ff occlude_off:
;      $01 trainer_on  => $00 steer
;      $00 trainer_off => $ff drift
game_start:
---> : A6 0D               LDX terrain_occlusion
---> : E8                  INX
---> : D0 04               BNE :+
---> : AE 96 9A            LDX trainer_balloon
---> : CA                  DEX
---> : 86 F4       :       STX balloon_movement
$40AD: A9 00               LDA #$00
$40AF: 85 0A               STA current_location
```

__KLIMB__
* Logic
  * M := S if L && T, else D
  * note L implies 'not O'
* Formula
  * M = O ? -1 : T - 1
  * O = -1
```
cmd_klimb:
[...]
;      $ff occlude_off => $ff drift
;      $00 occlude_on:
;      $00 trainer_off => $ff drift
;      $01 trainer_on  => $00 steer
$56C5: A5 0E               LDA player_transport
$56C7: C9 18               CMP #tile_balloon
$56C9: D0 C1               BNE @deny
---> : A6 0D               LDX terrain_occlusion
---> : D0 06               BNE :+
---> : C6 0D               DEC terrain_occlusion
---> : AE 96 9A            LDX trainer_balloon
---> : CA                  DEX 
---> : 86 F4       :       STX balloon_movement
$56D7: 20 21 08            JSR j_primm
$56DA: E1 EC F4 E9 [...]   .BYTE "altitude"
<--- : A9 FF             ; LDA #$FF
<--- : 85 F4             ; STA balloon_movement
<--- : 85 0D             ; STA terrain_occlusion
$56E4: 4C 13 64            JMP cmd_done
```

__DESCEND__
* Logic
  * M := S if D && T, else L if over grass
* Formula
  * note bit $02 is only on if M == D
  * if not (M/2 & T): M = 0
  * else if grass: M = 1, O = 0
```
---> print_descend:
---> : 20 21 08            JSR j_primm
---> : C4 E5 F3 E3 [...]   .BYTE "Descend "
---> : 60                  RTS 
cmd_descend:
$4F84: A5 0E               LDA player_transport
$4F86: C9 18               CMP #tile_balloon
$4F88: F0 44               BEQ @balloon
---> : 20 74 4F            JSR print_descend    ;inline code moved above to subroutine
$4F8D: A5 0A               LDA current_location
[...]
;      $ff drift && $01 trainer_on => $00 steer
;      $00 steer  => regular game logic
;      $01 landed => regular game logic
@balloon:
---> : A5 F4               LDA balloon_movement
---> : 4A                  LSR 
---> : 2D 96 9A            AND trainer_balloon
---> : F0 0B               BEQ @try_land
---> : E6 F4               INC balloon_movement
---> : 20 77 4F            JSR print_descend    ;re-use extracted subroutine
---> : 20 C9 86            JSR print_newline
---> : 4C 13 64    @done   JMP cmd_done
---> @try_land:
$4FE1: 20 21 08            JSR j_primm
$4FE4: CC E1 EE E4 [...]   .BYTE "Land Balloon"
$4FF2: A5 C8               LDA tile_under_player
$4FF4: C9 04               CMP #tile_grass
$4FF6: D0 0A               BNE @not_here
---> : A9 01               LDA #balloon_landed
---> : 85 F4               STA balloon_movement
$4FFC: A9 00               LDA #occlusion_on
<--- : 85 F4             ; STA balloon_movement  ;no longer same value
$4FFE: 85 0D               STA terrain_occlusion
$5000: F0 DC               BEQ @done  ; always
@not_here:
[...]
```

__MOVE__
* Logic
  * allow if S
* Formula
  * do if M == 0
```
cmd_direction_up: [down, left, right]
[...]
$4270: A5 0E               LDA player_transport
$4272: C9 18               CMP #tile_balloon
$4274: D0 10               BNE @check_ship
---> : A5 F4               LDA balloon_movement
---> : D0 09               BNE @not_steering
---> : 20 9D 83            JSR print_north [south, west, east]
---> : 20 0F 08            JSR j_move_north [south, west, east]
---> : 4C 13 64            JMP cmd_done
@not_steering:
$42B7: 4C 54 42            JMP done_drift_only
@check_ship:
```

__X-IT__
* Logic
  * allow if L
* Formula
  * note that when O == 0, M == L
```
cmd_x_it:
[...]
$5D60: A5 0E               LDA player_transport
[...]
$5D6E: C9 18               CMP #$18     ;#tile_balloon
$5D70: F0 14               BEQ @balloon
[...]
@balloon:
<--- : A5 F4             ; LDA balloon_movement
---> : A5 0D               LDA terrain_occlusion
$5D88: F0 03               BEQ @find_empty_slot
$5D8A: 4C A1 41            JMP done_not_here
```

__END TURN__
* Logic
  * skip mobs if D || S
* Formula
  * note that when O == -1, M == D or S
```
@player_done:
[...]
<--- : A5 F4             ; LDA balloon_movement
---> : A5 0D               LDA terrain_occlusion
$63D9: 30 0C               BMI @update_dungeon
$63DB: 20 B5 6B            JSR check_water_hazards
$63DE: 20 2E 66            JSR spawn_monsters
$63E1: 20 7A 67            JSR mobs_act
$63E4: 20 B5 6B            JSR check_water_hazards
@update_dungeon:
```

__TILE__
* Logic
  * skip effect if D || S
* Formula
  * note that when O == -1, M == D or S
```
tile_effect:
[...]
<--- : A5 F4             ; LDA balloon_movement
---> : A5 0D               LDA terrain_occlusion
$6443: 10 01               BPL :+
$6445: 60                  RTS          ;airborne
```

__WIND__
* Logic
  * drift if D
* Formula
  * drift if M < 0
```
update_balloon:
<--- : A5 0E             ; LDA player_transport
<--- : C9 18             ; CMP #tile_balloon
<--- : D0 24             ; BNE @no_drift
$0B23: A5 F4               LDA balloon_movement
---> : 10 20               BPL @no_drift  ;was BEQ
```

***
## Trainer to avoid combat.

### Goal
When the player is about to be attacked, prompt to ask if they'd like to avoid the encounter. No combat can occur without player consent.

### Analysis
There are three places in code where a monster may attempt to initiate combat: wandering encounter on the surface, wandering encounter in a dungeon, and crossing a bridge.

Each of these needs to check whether the trainer is active, and if so, call a subroutine that prompts the player for input before proceeding.

The subroutine itself is borrowed from the C64 remaster, with a small modification. On C64 the JSR calls to this routine are patched into code when the trainer is selected. On Apple, I've chosen to avoid the patching process to save memory; instead, I have the subroutine check whether the trainer is active, and if not, return the same value as if the player had responded to allow combat.

One further tweak is needed to print the "Attacked by {monster}" prompt in the dungeon. The retail edition simply enters combat with no text prompt. I've extracted that prompt into a new subroutine that expects the monster type to be stored in the variable `foe_type_encountered`.

Finally, if the player chooses not to be attacked in the dungeon on the monster's turn, I'd like to allow the player to initiate attack on their own turn. Without this enhancement, pressing the "A" key to attack while standing in the same square as an opponent would print the nonsensical response "Attack what?" because the original game never expected the player to need to initiate attack with a command. They would simply move into the same space as a foe and combat would automatically begin.

### Implementation
First, I'll show the refactor of `attacked_by`. This alters the expectation of where to find the monster type, from `object_tile_type,x` (not appropriate for dungeon) to `foe_type_encountered`.

```
ORIGINAL

player_attacked:
	jsr j_update_view

	jsr j_primm
	.byte $8d, "ATTACKED BY", $8d, 0
	jsr print_attacker_name

	ldx zp_cur_mob_index
	lda object_xpos,x
	[...]

print_attacker_name:
	ldx zp_cur_mob_index
	lda object_tile_type,x
	;(continue to next routine)
print_target_name:
```

The text prompt is moved to a new routine, and the `print_attacker_name` prologue is inlined at the one and only placed that called it.

```
REFACTOR

player_attacked:
	jsr j_update_view

>>	ldx zp_cur_mob_index    ;INLINED 'print_attacker_name'
>>	lda object_tile_type,x

>>	sta foe_type_encountered  ;set up input
>>	jsr attacked_by           ;new call

	ldx zp_cur_mob_index
	lda object_xpos,x
	[...]

attacked_by:
	jsr j_primm
	.byte $8d, "ATTACKED BY", $8d, 0
>>	lda foe_type_encountered
	;(continue to next routine)
print_target_name:
	[...]
```

Next, I'll show the injection of the `check_avoid` routine for the trainer option.

```
player_attacked:
	jsr j_update_view
	ldx zp_cur_mob_index
	lda object_tile_type,x
	sta foe_type_encountered
	jsr attacked_by
>>	bne :+                 ;We must restore X register if
>>	ldx zp_cur_mob_index   ;returning to 'mobs_act_towne',
>>	rts                    ;so it can continue dex loop.
:	ldx zp_cur_mob_index
	lda object_xpos,x
	[...]

attacked_by:
	jsr j_primm
	.byte $8d, "ATTACKED BY", $8d, 0
	lda foe_type_encountered
>>	jsr print_target_name  ;Can't just append 'check_avoid'
>>	jsr check_avoid        ;to 'print_target_name' because
>>	rts                    ;that's called from other places.
print_target_name:
	[...]
```

Injections for dungeon and bridge attacks.

```
cmd_attack:
	jsr j_primm
	.byte "Attack-", 0
	lda game_mode
	cmp #mode_dungeon
	bne :+
>>	lda #$00               ;Allow dungeon attack check, but
>>	sta zp_trainer_avoid   ;don't prompt player to avoid
>>	jsr dng_check_attacked ;since permission is implicit.
	jmp done_what
:	jsr input_direction  ;not dungeon
	[...]

cmd_done:
[...]
@update_dungeon:
[...]
	jsr j_print_direction
>>	lda trainer_avoid      ;Allow avoid prompt when the
>>	sta zp_trainer_avoid   ;player moves into a monster.
	jsr dng_check_attacked
	[...]

dng_check_attacked:
	sta foe_type_encountered
	sta foe_type_combat
>>	lda zp_trainer_avoid   ;skip "ATTACKED BY" text
>>	beq :+                 ;if trainer is inactive
>>	jsr attacked_by        ;because it wasn't in
>>	bne :+                 ;the original game.
>>	rts
:	lda player_xpos
	[...]

tile_effect:
[...]
	jsr j_primm
	.byte $8d, "BRIDGE TROLLS!", $8d, 0
	jsr check_avoid  ; <-- ADDED
	bne :+           ; <-- ADDED
	rts              ; <-- ADDED
:	lda #tile_troll
	sta foe_type_encountered
	[...]
```

And lastly, the new `check_avoid` trainer itself.
```
;OUTPUT: BEQ for avoided, BNE for allowed
check_avoid:
	ldx trainer_avoid
	dex
	bne :+  ;-1 means no trainer, allow without prompt
	jsr j_primm
	.byte "Avoid? ", 0
	jsr input_char
	cmp #'Y'
:	rts
```

***
## Trainer to enable rapid movement around the world.

### Goal
The 'T' key is used to Talk with NPCs in townes, but has no purpose on the world surface. It can be re-used to Teleport instead.

### Analysis
This trainer was written by MagerValp for the Commodore 64 remaster, taking advantage of the existing teleport routine in the SUBS file used for moongate travel. Five types of teleport destination were supported: Towne, Dungeon, Shrine, Location (castle or village), and arbitrary world X/Y Coordinate. There are 8 locations each for the 4 categories supported, but in the existing retail location table, Townes are sandwiched between Castles and Village, making the math slightly more complicated.

Here's a visual summary of the location_map_x/y tables in ULT4.s
```
CCCCTTTTTTTTVVVVDDDDDDDDSSSSSSSS
12341234566856781234567812345678
````

To fit in the more limited memory on Apple 2, I simplified the logic by combining Towne and Location, and accepting a LETTER as input instead of a NUMBER for all location types. This allow me to re-use the code for inputting raw coordinates, which also expects a letter in the range A-P. For towne-like locations this has the additional benefit of matching exactly the in-game letter assignments used to view those locations from the observatory.
```
TTTTTTTTTTTTTTTTDDDDDDDDSSSSSSSS
ABCDEFGHIJKLMNOPABCDEFGHABCDEFGH
````

Upon teleporting, the C64 code clears the entire object table, including any transports that might be on the world map. I altered the trainer to only clear the "monster" region of the object table (slots 0-7), leaving alone any chests and transports.

### Implementation
The full trainer code can be found in `src/trainer/TRAINERS.s`. Its main entry point is a subroutine which either returns normally if Talk is appropriate or else pops the return address and jumps directly to cmd_done after potentially calling `jsr j_player_teleport`.

The injection in main code can then be a simple call to that subroutine.
```
src/patchedgame/program/ULT4.s

cmd_talk:
---> : 20 00 FD            JSR j_trainer_teleport
$5AD5: 20 21 08            JSR j_primm
$5AD8: D4 E1 EC EB [...]   .BYTE "Talk-"
```


***
## Trainer to disable the idle "pass" timer.

### Goal
There is a real-world timer for taking each turn. If you wait too long, the game automatically makes a "pass" move for you, as if you'd pressed the spacebar. This can cause monsters to creep up on you, and other unwanted effects, while you might be pondering your real-world notes or the game map.

You can always pause the turn timer with a command such as Zstats that has no side effects. This trainer makes that extra step unnecessary.

### Analysis
There are two places where the timeout has an automatic effect. We'll add a check when the trainer is active to ignore that timeout and keep waiting.

### Implementation
The code sections at `next_turn` and `combat_take_turn` are identical. The same patch is applied to each.

```src/patchedgame/program/ULT4.s

$40BA: 20 21 08            JSR j_primm
$40BD: 8D 1E 00            .BYTE ">"
$40C0: 20 00 08    :       JSR j_waitkey
$40C3: C9 00               CMP #char_none
$40C5: D0 08               BNE :+
---> : AD 90 9A            LDA trainer_pass
---> : D0 F4               BNE :-             ;back to j_waitkey
$40C7: 4C 45 41            JMP done_pass
$40CA: C9 A0       :       CMP #char_space    ;still allow deliberate pass
$40CC: D0 03               BNE :+
$40CE: 4C 45 41            JMP done_pass
[..]               :
```


***
## Trainer to ask confirmation before exiting a towne.

### Goal
One of the more frustrating aspects of exploring a towne can be accidentally walking beyond its boundaries and having to wait for disk access to load the world map, then wait again to re-enter the towne. It would be nice if the game asked you before leaving a towne so you have an opportunity to decline.

### Analysis
We can write a single new subroutine to prompt the player for confirmation, then call it from each of the directional movement commands. Each call site will need its own unique check to discover whether the intended movement would take the player beyond the towne boundaries. (Castles and villages are also covered by this change.)

### Implementation
The following patches are inserted, along with the new `askexit` routine.

```
src/patchedgame/program/ULT4.s

cmd_direction_up:
[...]
@towne:
>>	lda player_ypos
>>	bne @north
>>	jsr askexit
>>@north:
	dec player_ypos
	lda player_ypos
	bpl @done

cmd_direction_down:
[...]
@towne:
>>	lda player_ypos
>>	cmp #xy_last_towne - 1
>>	bne @south
>>	jsr askexit
>>@south:
	inc player_ypos
	lda player_ypos
	cmp #xy_last_towne
	bcc @done

cmd_direction_left:
[...]
@towne:
>>	lda player_xpos
>>	bne @west
>>	jsr askexit
>>@west:
	dec player_xpos
	lda player_xpos
	bpl @done

cmd_direction_right:
[...]
@towne:
>>	lda player_xpos
>>	cmp #xy_last_towne - 1
>>	bne @east
>>	jsr askexit
>>@east:
	inc player_xpos
	lda player_xpos
	cmp #xy_last_towne
	bcc @done


askexit:
	lda trainer_exit
	beq @exit
	jsr j_primm
	.byte "Exit? ", 0
	jsr input_char
	cmp #'Y'
	beq @exit
	pla    ;abort remainder of call, which would actually
	pla    ;change X,Y position then `jmp leave_to_world`
@exit:
	rts
```


***
## Buy-back weapon at half price doesn't carry the hundreds place.

### Symptom
Most things can be sold for half their buy value, but some sell for less. Maces in particular have no resale value at all. 

### Analysis
This is a debatable fix. The wording in the printed manual strongly suggests that the erratic values were discovered during testing, but rather than change the code to make the formula consistent, they instead embraced it as flavor for world-building and edited the lore to account for it:
> The weapon shops also offer liberal trade-ins on used equipment, although if thy axe is greatly notched from battle, do not expect much for it.
> — _The History of Britannia as told by Kyle the Younger_

I'm not entirely convinced it was intentional, though. Had the manual called attention to "mace" rather than "axe", or if maces were not reduced completely to zero, I'd probably have assumed it was deliberate and not bothered investigating at all; but as it stands it feels to me like a lazy mistake. So rather than taking a firm stance on whether this pricing scheme should be considered as canon or as a flaw, I implemented this modification as an optional trainer so the player may choose for themselves.

The inconsistency is caused by oversimplified math logic. Each byte of the 4-digit Binary-Coded-Decimal (BCD) price is halved independently without carry. Thus a 2500 value item will sell for 1200 rather than 1250. Since maces are bought for 100, this renders their sale price as 0.

```
$8AE9: B9 E0 8B            LDA price,Y
$8AEC: 20 28 8C            JSR decode_bcd_value
$8AEF: 4A                  LSR 
$8AF0: 20 10 8C            JSR encode_bcd_value
$8AF3: 8D 00 8A            STA payment
$8AF6: B9 E1 8B            LDA price + 1,Y
$8AF9: 20 28 8C            JSR decode_bcd_value
$8AFC: 4A                  LSR 
$8AFD: 20 10 8C            JSR encode_bcd_value
$8B00: 8D 01 8A            STA payment + 1
```

### Fix
Add a few instructions to honor the carry flag if the trainer option is enabled.

```
src/patchedgame/towne/SHP0.s
	lda price,y
	jsr decode_bcd_value
	lsr
	php                 ;PRICE_FIX preserve carry flag
	jsr encode_bcd_value
	sta payment
	lda price + 1,y
	jsr decode_bcd_value
	plp                 ;PRICE_FIX restore carry flag
	bcc :+              ;PRICE_FIX use carry flag ...
	ldx trainer_price   ;PRICE_FIX ... if option is enabled
	beq :+              ;PRICE_FIX
	adc #99             ;PRICE_FIX add 100 (bcc implies sec)
:	lsr
	jsr encode_bcd_value
	sta payment + 1
```
Fortuitously, all items in the armour shop have the same sale value for both variations of the formula. Since no other shops have a buy-back policy, only the weapons patch above is needed.


***
## Library shelf lettering makes one puzzle somewhat awkward.

*SPOILERS WITHIN*

### Symptom
An apparently off-hand quip by one character is actually a puzzle hint. If the player asks where to find Truth, he is told by a librarian to "look under 'T'." But in the visual layout of the library, the sought item appears to be actually filed under 'R'.

### Analysis
The lettering on the library shelves indicates the contents are stored alphabetically. Furthermore, the inventory is sparse, as not every letter is represented. Tomes spanning several letters are stored on each shelf. This is obviously a design concession to the limited real estate on the screen; there is only room to draw six shelves. However, this is credible for a small library, so the world immersion is not broken.

The letters chosen for display are reasonably spaced apart in the alphabet:

    -A- -E- -I- -N- -R- -V-

However, it's sort of ambiguous which space represents 'T'. Discovering that the target location is directly under 'R' feels inelegant.

I've chosen to replace the letters on the library shelves as follows:

    -A- -E- -J- -O- -T- -Z-

This retains plausible alphabetic spacing while making the puzzle more satisfyingly consistent.

Comparison of the gap count between letters:
```
A---E---I----N---R---V----
A---E----J----O----T-----Z
```

### Fix
A binary patch of four bytes can achieve this goal. Three-byte runs are used to provide context and help ensure the correct bytes are patched.

```
patches/towne/MAPB.prg.patch

offset(0067) match(7c 6d 7a) replace(7c 6e 7a)
offset(00a7) match(7c 71 7a) replace(7c 73 7a)
offset(00e3) match(7a 68 7b) replace(7a 69 7b)
offset(00e7) match(7c 75 7a) replace(7c 79 7a)
```


***
## Gender question did not support non-binary; add a neutral symbol.

### Goal
When asked "Art thou Male or Female?" you can answer 'N' (for "no" or "non-binary"). Your character's gender symbol will be a neutral circle in the "Ztats" screen.

### Analysis
The question is only posed once, and stores a single value to a known location, never modified again, only checked for display. It is fairly simple to add a third test for input and match it with a third symbol. There are no spare slots in the font table for a new glyph, but there is an existing circle at $1B that seems appropriate enough.

### Implementation
Only eight bytes are needed for this feature. A small price for a big inclusive win.

```
src/patchedgame/program/BOOT.s

$6BA9: 20 1E 08            JSR j_primm_xy
$6BAC: C1 F2 F4 A0 [...]   .BYTE "Art thou Male or Female?"
[...]
@input_sex
$6BD0: 20 F4 6A            JSR input_char
$6BD3: C9 CD               CMP #'M
$6BD5: F0 08               BEQ @male
$6BD7: C9 C6               CMP #'F'
$6BD9: F0 08               BEQ @female         ; ENHANCEMENT
$6BDB: C9 CE               CMP #'N'            ; ENHANCEMENT: for "no" or "non-binary"
$6BDD: D0 F1               BNE @input_sex
$6BDF: A9 1B               LDA #glyph_neutral  ; ENHANCEMENT
$6BE1: D0 06               BNE @run_newgame    ; ENHANCEMENT
$6BDB: A9 7B     @female   LDA #glyph_female
$6BDD: D0 02               BNE @run_newgame
$6BDF: A9 5C       @male   LDA #glyph_male
@run_newgame:
[...]

```


***
## Campfire behaves more sensibly in combat.

### Goal
There is a talking campfire in Yew. Like any other NPC, it can be attacked. It behaves like a generic NPC in combat, though; we can do better. Rather than having it walk up to you and punch you, let's make it stationary and spitting ranged fire.

### Analysis
We need to add two special cases to the code: first in the movement routine, and second in the ranged attack logic. Both of these are straightforward and simple.

### Fix
In the 'try_foe_move' routine, add a case next to 'tile_reaper'—which is immobile—that makes 'tile_camp_fire' behave the same.

```
src/patchedgame/program/ULT4.s

@try_foe_move:
[...]
:	cmp #tile_reaper
	bne :+
	jmp check_tile_effect

:	cmp #tile_camp_fire   ;ADDED
	bne :+                ;ADDED
	jmp check_tile_effect ;ADDED

:	lda #$02
	sta zp_foe_attempts
```

In the 'get_rangeattack_type' routine, add a case that maps 'tile_camp_fire' to 'tile_field_fire'. With the size optimizations I made, this is now implemented with a pair of lookup tables.

```
range_foe:
	.byte 0
	.byte tile_class_mage
	.byte tile_camp_fire    ;ADDED
	.byte tile_lord_british
[...]
range_sprite:
	.byte 0
	.byte tile_attack_blue
	.byte tile_field_fire   ;ADDED
	.byte tile_attack_blue
[...]
```

***
## Ctrl+V turns music on and off during play, if Mockingboard was activated in pre-game Options menu.

### Goal
The 'V' key only turns sound effects on and off. If music has been activated, there should be a way to turn it off during game play, as the C64 retail edition can do.

### Analysis
Just before setting the PSG (Programmable Sound Generator) volume register, we can 'AND' the accumulator with a simple mask of $00 or $ff. The new keybind can easily toggle that mask with EOR.

In the keyboard command handler, add a test for Ctrl+V. Refactor the 'cmd_volume' handler so we don't have to duplicate the code to print "ON" or "OFF".

### Implementation
Add the mask in the Mockingboard driver:
```
src/patchedgame/program/MBSM.s

	.segment "PRG_2"
[...]
mb_num_channels:
	.byte 0
;ADD
music_mute:
	.byte $ff   ;default ON


	.segment "MAIN"
[...]
@set_level:
	ldy chan_level_reg,x
	lda chan_level + 1,x
-->	and music_mute
	sta (next_values),y
```

Add the keybind and accompanying handler:

```
src/patchedgame/program/ULT4.s

:	cmp #char_right_arrow
	bne :+
	jmp cmd_direction_right

:	cmp #char_ctrl_V   ;ADDED
	bne :+             ;ADDED
	jmp cmd_music      ;ADDED

:	cmp #char_ctrl_S
	bne check_cmd_alpha

cmd_volume:
	jsr j_primm
	.byte "Volume ", 0
	lda sfx_volume
	eor #$ff          ;CHANGED
	sta sfx_volume    ;CHANGED
	beq print_off
print_on:
;	lda #volume_on    ;REMOVED
;	sta sfx_volume    ;REMOVED
	jsr j_primm
	.byte "ON", $8d
	.byte 0
	jmp cmd_done
print_off:
;	lda #volume_off   ;REMOVED
;	sta sfx_volume    ;REMOVED
	jsr j_primm
	.byte "OFF", $8d
	.byte 0
	jmp cmd_done

;ADDED
cmd_music:
	jsr j_primm
	.byte "Music ", 0
	lda music_mute
	eor #$ff
	sta music_mute
	bpl print_off
	bmi print_on
```

Note the use of BPL/BMI in the new handler, rather than BEQ/BNE. This allows the printed response to sensibly toggle back and forth even if the music driver is not loaded and the memory address for `music_mute` is uninitialized.

***
## Support IIgs with Mockingboard cards.

### Goal
When running on an Apple IIgs with a Mockingboard-compatible card installed, the game will hang upon attempting to Activate Mockingboard in the intro menu.

### Analysis
There exists a patch by Jeff Hurlburt (rubywand) from 1999 that lets the game work properly in this situation. Analysis of this patch should let us extract the vital code needed for direct integration with the Ultima IV Remastered source code.

#### 1. Download the patch file [U4MBonGSv22.SHK](http://mirrors.apple2.org.za/ground.icaen.uiowa.edu/upl1999/Feb99/U4MBonGSv22.SHK)

This is a Shrink-It compressed archive (a predecessor of .zip). Excerpt of the README within:

> version 2.2, 1997-1999
>
> ArchiveName: U4MBonGSv22.shk
>
> by Jeff Hurlburt
>
> This collection of files is named "U4MBonGS". It lets you play Ultima IV with Mockingboard music on a IIgs equipped with one or two Mockingboards.

#### 2. Extract the files from U4MBonGSv22.SHK

On Windows, [CiderPress](https://github.com/fadden/ciderpress/) is capable of doing the extraction. In the "Extract..." dialog, use the "Configure for easy access in Windows" button.

```
"U4MB.INST.SDK" 08-Feb-99 01:42
"U4DD.SDK"      07-Feb-99 23:51
```

Excerpt from the README file inside U4MB.INST:

> When you unpack U4MBonGSv22.shk you will get two .SDK files: U4MB.INST.SDK and U4DD.SDK. These are shrinked 5.25" disks which must be uncompressed to 5.25" disks using 8-bit ShrinkIt.
>
> U4MB.INST is the "Install Disk". It is the one with all of the U4MBonGS files. It boots a DOS 3.3-compatible DOS and starts a program selector.
>
> U4DD is an 'empty' disk initialized via David-DOS. It expects the Hello program to be named "U4SETUP". David-DOS does not include an INIT command. The U4DD diskette can be copied to another diskette using Disk.Muncher (included on U4MB.INST).

We can disregard U4DD for our purposes. Jeff's patcher uses it as a template for creating a replacement Ultima IV boot disk.

#### 3. Extract the files from U4MB.INST.SDK

CiderPress is also capable of extracting contents directly from this file. As before, use the "Configure for easy access in Windows" button. (I've re-ordered the file list here to flow with the descriptions that follow.)

```
"U4SETUP"           "BAS"
"HELLO"             "BAS"
"DISK.MUNCHER.ST"   "BAS"
"DISK.MUNCHER"      "BIN"
"U4COPIER"          "BAS"
"IOB.OBJ0"          "BIN"
"U4PATCHER.START"   "BAS"
"U4PATCHER.MAIN"    "BAS"
"U4SETUP.ST"        "BAS"
"DISPTEXT.RM"       "BAS"
"README.TXT"        "TXT"
```

Of these files, only **U4SETUP** is of interest for reconstructing this patch. It has everything we need. In fact, the bare minimum steps to run Ultima IV with Mockingboard support without even modifying any disks are to boot this disk, run U4SETUP, and choose "JOURNEY ON", which will prompt you to insert your original Ultima IV disks and launch the game.

The rest of the files are for creating your own pre-configured Ultima IV boot disk. I'll briefly explain them, for anyone curious.

HELLO is the BASIC program that automatically runs upon booting this disk image. These lines of the program define the selection menu shown to the user:
```
 1010  DATA "DISK.MUNCHER.ST, STEP ZERO"
 1020  DATA "U4COPIER,        STEP ONE"
 1030  DATA "U4PATCHER.START, STEP TWO"
 1040  DATA "U4SETUP.ST,      STEP THREE"
 1050  DATA "DISPTEXT.RM,     READ README"
 1060  DATA "U4SETUP"
```

The "ST" and "START" files print instructional text before launching their respective programs.

In step zero, use DISK.MUNCHER to:

> Copy U4DD to another disk. Label the new disk "New U4 Boot/ Side A: Program Disk".

In step one,

> follow prompts to copy the protected Ultima IV's Side A: Program Disk to the New U4 Boot disk.

U4COPIER uses IOB.OBJ0 to access the protected DOS 3.3 files on the original disk.

In step two, U4PATCHER.MAIN alters the copied U4 files to no longer require the protection scheme.

In step three, change the defaults in the U4SETUP menu to your Mockingboard slot numbers. Then it saves itself as the auto-run file on your new boot disk.

#### 4. Study the patch code in U4SETUP

The README describes it as follows:

> Most of this is done using CALLs to machine code routines POKEd-in starting at $0300. The main routine for connecting MB sound does Toolbox calls which turn OFF recognition of ADB interrupts and set the address of the interrupt handler to the address Ultima IV uses for dealing with MockingBoard music interrupts.
>
> Another routine modifies the Slot Register to, basically, set MB Slot(s) you select to "Your Card". Ultima IV also requires setting the IRQ interrupt address at $03FE, $03FF, accomplished here by a couple of BASIC POKEs.
>
> Speed and Border Color are modified via CALLs to short routines which do Read-Modify-Writes to the Speed and Border Color registers. Screen Background and Text colors are modified via POKEs to the Screen Color Register.

Most of the BASIC program is user interface code for friendly operation. The important parts that patch Ultima IV as described are these:

Install some machine code routines at $0300-$033F
```
 110  FOR A = 768 TO 831: READ Z: POKE A,Z: NEXT A

 1000  DATA 24,251,194,48,244,11,0,162,3,35,34,0,0,225,
 244,4,0,244,0,0,244,0,5,162,3,16,34,0,0,225,56,251,
 226,48,96,173,54,192,41,127,141,54,192,96,173,45,192,5,
 253,141,45,192,96,173,52,192,41,240,5,253,141,52,192,96
```

Set colors for main text area as BLACK (0) on WHITE (F), 15 == $0F
```
 110  C = 49186
 3  POKE C,15: GOSUB 58
```

Set border color:  $00FD = color, JSR set_border_color ($0335)
```
 58  POKE 253,P(5): CALL 821: RETURN 
```

Optional menu configuration to override IIgs Control Panel speed setting:  JSR set_speed_normal ($0323)
```
 960  IF  NOT P(2) THEN  CALL 803
```

Set interrupt vector ($03FE) to Ultima IV sound driver's IRQ handler ($0500)
```
 965  POKE 1022,0: POKE 1023,5
```

Set IIgs native interrupts appropriately for U4:  JSR set_iigs_interrupt
```
 965  CALL 768
```

Enable external slot for each Mockingboard installed: $00FD = 2 ^ slot, JSR enable_slot
```
 965                POKE 253,2 ^ P(4): CALL 812
 965  IF P(8) THEN  POKE 253,2 ^ P(8): CALL 812
```

#### 5. Reconstruct disassembly of the binary patch code

Here is a symbolicated listing of the patch routines. NOTE that this is 65816 assembly (IIgs CPU), a superset of 6502 (II+ CPU). Toolbox commands and their arguments are documented in [Apple IIGS Toolbox Reference Volume 1](https://archive.org/details/AppleIIGSToolboxReferenceVolume1/).

```
set_iigs_interrupt:

; 65816 processor flags:
;   e = 6502 emulation
;   m = bit width of direct memory + accumulator register
;   x = bit width of index registers

; Standard prologue: set cpu mode native, 16-bit
$0300: 18           clc             ;clear flag c
$0301: FB           xce             ;eXchange c and e flags
$0302: C2 30        rep #%00110000  ;clear flags m,x (REset P)

; Disable interrupts from ADB (Apple Desktop Bus)
$0304: F4 0B 00     pea $000b       ;arg1: adbDisable
$0307: A2 03 23     ldx ##$2303     ;cmd:  IntSource
$030A: 22 00 00 E1  jsl $e10000     ;Toolbox Dispatcher

; Set IIGS Interrupt Manager Vector to U4 mb_irq_handler
$030E: F4 04 00     pea $0004       ;arg1: Interrupt Manager
$0311: F4 00 00     pea $0000       ;arg2: pushlong ##mb_irq_handler
$0314: F4 00 05     pea $0500
$0317: A2 03 23     ldx ##$1003     ;cmd:  SetVector
$031A: 22 00 00 E1  jsl $e10000     ;Toolbox Dispatcher

; Standard epilogue: set cpu mode emulator, 8-bit
$031E: 38           sec             ;set flag c
$031F: FB           xce             ;eXchange c and e flags
$0320: E2 30        sep #%00110000  ;set flags m,x (SEt P)

$0322: 60           rts 


set_speed_normal:
$0323: AD 36 C0     LDA CYAREG
$0326: 29 7F        AND #$7F        ;clear bit 7
$0328: 8D 36 C0     STA CYAREG
$032B: 60           RTS 

enable_slot:
$032C: AD 2D C0     LDA SLTROMSEL
$032F: 05 FD        ORA basic_input ;set selected bit
$0331: 8D 2D C0     STA SLTROMSEL
$0334: 60           RTS 

set_border_color:
$0335: AD 34 C0     LDA CLOCKCTL
$0338: 29 F0        AND #$F0
$033A: 05 FD        ORA basic_input ;set low 4 bits
$033C: 8D 34 C0     STA CLOCKCTL
$033F: 60           RTS 
```

#### 6. Auto-detect machine model

If possible, I'd rather not require the player to manually activate these routines. Ideally the program itself should automatically detect if they are needed.

Luckily an automatic machine identification routine was published in [Apple II Miscellaneous Technical Note #2](https://prodos8.com/docs/technote/misc02/). Most of that routine is unnecessary for Ultima IV since we may assume the presence of DOS 3.3 and 64 KB RAM as required for the game to run at all.

Ultima IV already includes some code to identify the //c model in a manner completely consistent with the published Technical Note, by checking ROM for 2 signature bytes. It does this to exclude the //c from sound driver activation since that model could not possibly have a slotted Mockingboard installed in its day. (I've made a separate patch to support later products such as the Mockingboard 4C, documented elsewhere.)

```
@activate_mockingboard
$6887: A9 00        LDA #music_off
$6889: 20 74 6A     JSR load_music
$688C: AD 81 C0     LDA hw_ROMIN
$688F: AD B3 FB     LDA rom_signature
$6892: AE C0 FB     LDX rom_ZIDBYTE
$6895: 2C 8B C0     BIT hw_LCBANK1
$6898: 2C 8B C0     BIT hw_LCBANK1
$689B: C9 06        CMP #$06        ;Apple //e or greater
$689D: D0 04        BNE :+
$689F: E0 00        CPX #$00        ;Apple //c
$68A1: F0 91        BEQ @get_input  ;abort back to menu
$68A3: + [...]

$FBB3 = $38  Apple II
$FBB3 = $EA  Apple II+ or Apple ///
$FBB3 = $06  Apple //e or greater
$FBC0 = $E0  Apple //e
$FBC0 = $00  Apple //c
```

The only new piece we need from the Technical Note routine is a single ROM call to a subroutine that reliably distinguishes IIgs from other models, even when its emulation mode of older models is active.
```
SEC
JSR $FE1F

;IIgs will clear the carry flag.
;Other models leave it set.
```

That routine can be called again in 16-bit mode to learn more about the specific IIgs, but that's overkill for our purpose so we needn't bother.


### Implementation

First, relocate the hardware model detection routine from `activate_mockingboard` to early startup in INIT. We can store the detection results in a zero-page address reserved for game state, since we'll be done with it before the game loads PRTY and takes over usage of that address. I've chosen result values that make it simple to branch for the two models we care about: //c (Z flag) and IIgs (N flag).

```
src/patchedgame/program/INIT.s

zp_hw_model     = $06

hw_model_ii     = $01
hw_model_iic    = $00
hw_model_iigs   = $81

hw_ROMIN        = $c081
rom_signature   = $fbb3
rom_ZIDBYTE     = $fbc0
rom_IIgs_ID     = $fe1f

detect_hw_model:
	lda #$00
	bit hw_ROMIN

	ldx rom_signature
	cpx #$06     ;Apple //e or greater
	bne @support_mb

	ldx rom_ZIDBYTE
	beq @done    ;Apple //c

	sec
	jsr rom_IIgs_ID
	bcs @support_mb
	lda #$80     ;Apple IIgs

@support_mb:
	ora #$01
@done:
	sta zp_hw_model
	rts
```

Next, add a call to this detection as the very first thing the program does. While we're here, also set the IIgs colors to white-on-black with black border, matching the non-IIgs experience.

```
src/patchedgame/program/INIT.s

hw_TBCOLOR    = $c022
hw_CLOCKCTL   = $c034

	.segment "MAIN"

	jsr detect_hw_model ; ADDED
	bpl @title          ; ADDED
	jsr set_iigs_color  ; ADDED
@title:                 ; ADDED
	jsr rom_HOME
[...]

set_iigs_color:
	lda #$f0	; white on black
	sta hw_TBCOLOR

	lda hw_CLOCKCTL
	and #CLOCKCTL_border_color_mask
	ora #$00	; black
	sta hw_CLOCKCTL

	rts
```

Finally, add a call in the Mockingboard activation routine to set up the IIgs.

```
src/patchedgame/program/BOOT.s

@activate_mockingboard:
	lda #music_off
	jsr load_music
;REPLACEMENT BEGIN
	lda zp_hw_model
	beq @get_input   ;Apple //c has no Mockingboard, abort menu
	bmi :+
	lda #opcode_RTS  ;if not a IIgs, disable init subroutine
	sta init_mb_iigs
;REPLACEMENT END
:	lda #$00
[...]

load_sound_drivers:
	jsr j_primm_cout
	.byte $84,"BLOAD MBSM,A$F000", $8d
	.byte $84,"BLOAD MBSI,A$8000", $8d
	.byte 0
	jsr j_mbsi
	bcc @skip
	jsr init_mb_iigs ; <-- ADDED, immediately after driver is loaded and activated
	lda #opcode_JMP
	sta music_ctl
[...]
```

The new `init_mb_iigs` routine itself does three things, in the same order as the U4MBonGSv22 patch:
1. Set the IIgs interrupt vector ($03FE) to our `mb_irq_handler` ($0500)
2. Run the `set_iigs_interrupt` routine, pasted verbatim from U4MBonGSv22
3. Set the bits of SLTROMSEL ($c02d) corresponding to the Mockingboard slots chosen by the player.

```
init_mb_iigs:
	lda #<mb_irq_handler
	sta irq_IIgs
	lda #>mb_irq_handler
	sta irq_IIgs + 1
@set_iigs_interrupt:
	[paste here exactly as shown earlier]
@activate_slots:
	ldx mb_1_slot
	jsr enable_iigs_slot
	ldx mb_2_slot
	jsr enable_iigs_slot
	rts

enable_iigs_slot:
	lda #$01	; convert integer to bitflag (2 ^ N)
:	dex
	beq @set_slot_flag
	asl
	bne :-
@set_slot_flag:
	ora hw_SLTROMSEL
	sta hw_SLTROMSEL
	rts
```


***
## Support slotted Mockingboard model 4C on Apple //c

### Goal
On an Apple //c, choosing the "Activate Mockingboard" menu option in Ultima IV has no effect. It should work properly if a Mockingboard 4C expansion device is present.

### Analysis
Every model in the Apple II family has the same expansion slot architecture for optional hardware, except for the //c. For software compatibility it does respond to the expansion slot programming interfaces, routing each one to the appropriate built-in device (slot 1 for serial port, slot 6 for disk drive, etc.)

At the time Ultima IV was published, the only Mockingboard model that worked with the //c was the Mockingboard D. This device was external and connected through the serial port. It had a unique method for control and could not be controlled with slot programming, so Ultima IV simply checked whether it was running on a //c and aborted any attempts to "Activate Mockingboard" through the menu.

Since that time, hobbyist after-markets have introduced products such as Ian Kim's Mockingboard 4C and 4C+ that do allow a //c to run Mockingboard software via the traditional slot programming interface.

### Implementation
Simply disable the one line that causes the "Activate Mockingboard" menu to self-abort when //c model is detected. Let the player decide for themselves if activation is appropriate for their hardware, regardless of model.

```
src/patchedgame/program/BOOT.s

@activate_mockingboard:
[...]
	lda zp_hw_model
;	beq @get_input   ;Apple //c - disabling this branch supports Mockingboard 4C
	bmi :+
[...]
```


***
# Space Optimizations

On the Commodore 64, no DOS needs to be resident in memory so there was enough unused memory to place all trainer routines together. On Apple II, the largest connected region I could find was about 2 pages at the end of the area reserved for music data, unused because no actual tunes are that large.

I chose the two largest trainers to fit in the unused music region. The rest needed to be injected directly into the code, rather than patching with JMP calls as was done on C64. Doing it this way marginally reduces their size, not needing setup and cleanup code in many cases ... still there just wasn't enough memory in the main area to fit them all.

Fortunately, there were several opportunities for code reduction in both ULT4 and SUBS to make enough room. This section documents those optimizations. None of them are intended to change behavior; they all behave identically but with fewer bytes.

In total, I was able to reclaim 347 bytes in ULT4 and 42 bytes in SUBS. (Plus 75 bytes in LORD; not useful for trainers, but trivially easy so why not?)


***
## Duplicate code to calculate distance

44 bytes reclaimed in ULT4

### Analysis
There exists a general routine for calculating distance between a foe and the player. There is a separate routine called specifically for characters in a towne, but it is byte-wise identical to the general routine. It is even located next to it in memory.

### Implementation
The second routine may be completely removed. The one place that calls it may be patched to call the general routine instead.

```
mobs_act_towne:
[...]
@toward_player:
	jsr manhattan_dist
```


***
## Unused code to fetch tile from world cache

31 bytes reclaimed in SUBS

### Analysis
The world map is divided into 16x16 regions. Only the nearest four regions (2x2) are cached in memory. As the player crosses region boundaries, the two now-distant regions are purged from cache and replaced with two fresh ones from disk.

There is a general routine at $1378 that, given X and Y coordinates relative to this 2x2 cache, calculates the memory address for that coordinate.

Nothing ever calls this routine. Yet there is nearly-identical code in both the `update_britannia` and `gettile_britannia` routines. The only difference between the three is which coordinate variables are used as input:

| Routine | Input |
| - | - |
| update_britannia | $C4,$C5 = curr_x, curr_y |
| gettile_britannia | $06,$07 = dest_x, dest_y |
| unused | $02,$03 = tile_xpos, tile_ypos |

### Implementation
The unused routine may be completely removed.

To reclaim another approximately 28 bytes, `update_britannia` could possibly be refactored to call `gettile_britannia`. Careful analysis would need to be done to make sure the `dest_x|y` variables are safe to use instead of `curr_x|y`.


***
## Unused code for Lord British to revive dead player

75 bytes reclaimed in LORD

### Analysis
For details, see the section "Auto-resurrect the main player".


***
## Consolidate walk routines

24 bytes reclaimed in ULT4

### Analysis
Each of the four cardinal directions has its own routine to implement walking. They are quite similar in structure. Here's the one for "UP", which we'll then compare to "RIGHT":

```
cmd_direction_up:
[...]
    lda tile_north
    jsr check_slow_terrain
    beq :+
    jsr done_slow_progress
    jmp @done

:   lda #sound_footstep
    jsr j_playsfx
    lda game_mode
    cmp #mode_world
    bne @towne
    jsr j_move_north
    lda tile_north
    jmp check_enter_moongate

@towne:
    dec player_ypos
    lda player_ypos
    bpl @done
    pla 
    pla 
    jmp leave_to_world

@done:
    rts 
```

The only differences are the `tile_?` direction to check, the adjustment to the appropriate `player_?pos` variable, and which `j_move_?` routine to call.

```
cmd_direction_right:
[...]
    lda tile_east    ; DIFFERENT
    jsr check_slow_terrain
    beq :+
    jsr done_slow_progress
    jmp @done

+   lda #sound_footstep
    jsr j_playsfx
    lda game_mode
    cmp #mode_world
    bne @towne
    jsr j_move_east  ; DIFFERENT
    lda tile_east    ; DIFFERENT
    jmp check_enter_moongate

@towne:
    inc player_xpos  ; DIFFERENT
    lda player_xpos  ; DIFFERENT
    cmp #xy_last_towne
    bcc @done
    pla 
    pla 
    jmp leave_to_world

@done
    rts 
```

This takes a total of 4 x 36 bytes = 144. We can refactor these to use a common subroutine.

### Implementation
To make the subroutine more compact, we can take advantage of the 6502's ability to run self-modifying code and directly set the jump destination and x,y value tests each time we call the routine.

3 additional bytes can be saved by replacing the `done_slow_progress` call sequence of "JSR, then JMP to RTS" with a single "JMP".

Checking and adjusting x,y becomes a little more complex. Since there are four possible manipulations (-X, +X, -Y, +Y), putting that knowledge into the common routine would nullify the 4x size reduction. Yet the player position variables must only be updated upon successful towne motion (is not world, is not slowed), which is part of the logic we're trying to consolidate. To keep the four call sites as small as possible, I spend 5 bytes (x4) to pass the tentative new coordinate values in the X and Y registers. The common routine will need to commit them to memory if accepted, and it will need to process both rather than just the one that is changing, but these costs are offset by the 4x savings on the identical code for sound, moongate, and leaving towne.

As for the "ask to exit" trainer, it can now be injected in one location instead of the four original `jmp leave_to_world` calls.

The new routine looks like this:

```
; INPUT: A = dest tile  X,Y = dest location
try_walk:
	sta zp_save_reg1         ; CHANGED
	stx try_walk_x           ; ADDED
	sty try_walk_y           ; ADDED
	jsr check_slow_terrain
	bne :+
	jmp done_slow_progress

:	lda #sound_footstep
	jsr j_playsfx
	lda game_mode
	cmp #mode_world
	bne try_walk_towne
	jsr j_move_north         ; <-- try_walk_handler
	lda zp_save_reg1         ; CHANGED
	jmp check_enter_moongate

try_walk_towne:
	lda #0                   ; <-- try_walk_x
	cmp #xy_last_towne
	bcs try_walk_exit
	lda #0                   ; <-- try_walk_y
	cmp #xy_last_towne
	bcs try_walk_exit
@allow_move:
	sta player_ypos          ; ADDED
	lda try_walk_x           ; ADDED
	sta player_xpos          ; ADDED
	rts
try_walk_exit:
; TRAINER: ask first
	lda trainer_exit
	beq @exit
	jsr j_primm
	.byte "Exit? ", 0
	jsr input_char
	cmp #'Y'
	beq @exit
	sec  ; cancel
	rts
; TRAINER end
@exit:
	pla
	pla
	jmp leave_to_world
```

The calls to this routine are now suitably compact:

```
cmd_direction_up:
[...]
	lda #<j_move_north
	sta try_walk_handler
	lda tile_north
	ldx player_xpos
	ldy player_ypos
	dey
	jmp try_walk
```

The new total is 4 x 15 bytes plus 60 for the routine, for a total of 120 bytes. This makes room for the 24 bytes needed for the trainer.

Upon reflection for this write-up, we could recover an additional 3 bytes if there are two zero-page addresses idling unused during this brief context, which we could use for `try_walk_x/y`. The addresses in `zp_map_scroll.i` seem like good candidates.

***
## Duplicate "print digit" routine

3 bytes reclaimed in SUBS

### Analysis
There is a `printdigit` routine, used from many places, that takes a value in the range 0 .. 9 and sends the corresponding glyph '0' .. '9' to the display output routine, where $30 == '0' and $39 == '9'.

```
printdigit:
	clc
	adc #$30
	jsr console_out
	rts
```

The `printbcd` subroutine needs to do this twice; first for the upper 4 bits, then for the lower 4 bits.

```
printbcd:
	sta zp_number
	jsr div16

	clc
	adc #$30
	jsr console_out

	lda zp_number
	and #$0f

	clc
	adc #$30
	jsr console_out

	rts
```

I've slightly misled my readers here; the above samples are not the actual published game code. The original authors cleverly recognized that the tail of `printbcd` is identical to `printdigit` so they strategically located it just above in memory, so as to fall through instead of duplicating that code. They have also already made the optimization that "JSR then RTS" has the same effect as "JMP" at the very end.

```
; ACTUAL CODE

printbcd:
	sta zp_number
	jsr div16

	clc
	adc #$30
	jsr console_out

	lda zp_number
	and #$0f
printdigit:
	clc
	adc #$30
	jmp console_out
```

We can further reduce duplication by noting that the first half is ALSO identical, and can be replaced with a JSR call.

### Implementation

```
printbcd:
	sta zp_number
	jsr div16
	jsr printdigit    ; <--
	lda zp_number
	and #$0f
printdigit:
	clc
	adc #$30
	jmp console_out
```

Upon reflection for this write-up, I notice an additional byte could be saved by replacing `clc; adc #$30` with `ora #$30`.


***
## In-line "get sign" routine

6 bytes reclaimed in SUBS

_NOTE:_ This optimization was later _rolled back_! See section on "Math optimizations"

### Analysis
There is an internal subroutine to return -1, 0, or +1 based on the sign of the input value. Since it is only called in once place, and it is not exposed through the jump table external API, we can relocate that code to be in-line and remove the JSR call.

NOTE: I would not do this in living library code. Only while hacking a completed product.

```
	jsr rand
	jsr getsign
[...]
getsign:
	cmp #$00
	beq @zero
	bmi @negative
	lda #$01
	rts
@negative:
	lda #$ff
@zero:
	rts
```

When in-lining, the `cmp #$00` becomes redundant, as the Z and N flags will already be set by `jsr rand`.

To preserve the `rts` behavior in the case of +1, we can use a common 6502 assembly trick and replace it with a `bit` opcode. Since the 'BIT' instruction does not affect the A register, it can be used to skip any arbitrary two bytes—in effect it uses a single byte to unconditionally branch forward over the `lda #$ff` instruction. (Care must be taken when using this trick that the resulting memory access does not have side effects, such as polling a memory-mapped I/O port. Our situation here is safe because address $FFA9 is in ROM space.)

### Implementation

```
20 4A 15     jsr rand
F0 07        beq @zero
30 03        bmi @negative
A9 01        lda #$01
2C           .byte opcode_bit  ;"bit $ffa9"
  @negative:
A9 FF        lda #$ff
  @zero:
[...]
```


***
## Redundant zero check getting player number

2 bytes reclaimed in SUBS

### Analysis

The routine to input a player number from the user looks like this:

```
getplayernum:
	jsr waitkey
	beq @gotnum  ; [1]
	sec
	sbc #char_num_first
	cmp #$09
	bcc @gotnum
	lda #$00     ; [2]
@gotnum:
```

1. If `waitkey` times out, this routine ends with A = 0.

2. If the input key is not in the range '0' .. '9' ($B0 .. $B9), this routine sets A = 0.

Condition 1 is superfluous and may be removed. The range test alone will have the desired effect when given the timeout value of 0.


***
## Consolidate incrementers for gold and experience 

22 bytes reclaimed in ULT4

### Analysis

The two routines for incrementing the player's gold and experience values are nearly identical. Both are straightforward 4-digit adders. The only differences are the addresses for the 4-digit value and the zero-page input.

```
inc_party_gold:
	sta zp_amount
	ldy #party_stat_gold_lo
	sed
	clc
	lda party_stats,y
	adc zp_amount
	sta party_stats,y
	dey
	lda party_stats,y
	adc #$00
	sta party_stats,y
	cld
	bcc @no_overflow
	lda #$99
	sta party_stats,y
	iny
	sta party_stats,y
@no_overflow:
	rts


inc_player_exp:
	sta zp_number1
	jsr j_get_stats_ptr
	ldy #player_experience_lo
	sed
	clc
	lda (ptr1),y
	adc zp_number1
	sta (ptr1),y
	dey
	lda (ptr1),y
	adc #$00
	sta (ptr1),y
	cld
	bcc @no_overflow
	lda #$99
	sta (ptr1),y
	iny
	sta (ptr1),y
@no_overflow:
	rts
```

These can be refactored to share a single subroutine.

### Implementation

Since `inc_player_exp` already makes use of indirect addressing through the `ptr1` variable, we can modify the `inc_player_gold` routine to use that variable. We'll also modify it to use the same zero-page input. Then we'll split `inc_player_exp` into a prologue unique to it and a common entry point, simply by introducing a new label between the two.

```
inc_party_gold:
	sta zp_number1
	ldy #party_stat_gold_lo
	lda #<party_stats
	sta ptr1
	lda #>party_stats
	sta ptr1 + 1
	bne inc_4_digit   ; always

inc_player_exp:
	sta zp_number1
	jsr j_get_stats_ptr
	ldy #player_experience_lo
inc_4_digit:
	sed
	clc
	lda (ptr1),y
	adc zp_number1
[etc.]
```

This reduces `inc_party_gold` from 36 bytes to 14 bytes, reclaiming 22.

NOTE, we must also adjust `collect_gold`, which calls `inc_party_gold`, to check `zp_number1` ($D8) instead of `zp_amount` ($DA) upon its return.


***
## Convert terrain check from if/else-if series into table lookup

25 bytes reclaimed in ULT4

### Analysis

The original code tests for each possible terrain that slows movement, branching to a matching probability routine. The probability routines themselves are identical to each other except for one distinguishing operand.

```
check_slow_terrain:
	cmp #tile_swamp
	beq @chance_4
	cmp #tile_brush
	beq @chance_8
	cmp #tile_forest
	beq @chance_4
	cmp #tile_hills
	beq @chance_2
	cmp #tile_field_fire
	beq @chance_2
@allowed:
	lda #$00
	rts
@slowed:
	lda #$ff
	rts

@chance_8:
	jsr j_rand
	and #$07
	beq @slowed
	bne @allowed
@chance_4:
	jsr j_rand
	and #$03
	beq @slowed
	bne @allowed
@chance_2:
	jsr j_rand
	and #$01
	beq @allowed
	bne @slowed
```

This is essentially mixing game data with code. It's not an unreasonable approach for small amounts of data, but even in this small case we find that generic code with compactly-authored data in tables results in a smaller overall byte footprint.

Apart from the table optimization, we can further reduce this code by modifying the return value API. Instead of setting A=0,-1 we can pass the Z flag directly from the probability check.

### Implementation

For indexing the new tables, I've chosen to use the Y register instead of X. This will be useful later during the section "Simplify terrain check result".

The new routine looks like this:

```
; INPUT: A = tile type to check
; OUTPUT: Z = slow
; AFFECTS: A,Y
check_slow_terrain:
	ldy #4
@next:
	cmp @tile_type,y
	bne @skip
	jsr j_rand
	and @slow_chance,y
	rts  ; Z flag true means "slowed"
@skip:
	dey
	bpl @next
	rts  ; Z flag will be false, meaning "not slowed"
@tile_type:
	.byte tile_swamp
	.byte tile_brush
	.byte tile_forest
	.byte tile_hills
	.byte tile_field_fire
@slow_chance:
	.byte $03
	.byte $07
	.byte $03
	.byte $01
	.byte $01
```

Note that we must also update each place that calls this routine to check the Z flag instead of the A register upon return. Fortunately this does not affect bytes used, we only need replace the branch instruction types. (We can also take this opportunity to standardize the previous confusing inconsistency of which flag to check, Z or N.)

| Meaning | Old API | New API |
| - | - | - |
| allowed | A=0 : beq, bpl | Z=0 : bne |
| slowed | A=-1 : bne, bmi | Z=1 : beq |

```
try_walk:
	jsr check_slow_terrain
	beq ==> bne

try_move:
	jsr check_slow_terrain
	beq ==> bne

legal_move_world_twn:
	jsr check_slow_terrain
	bpl ==> bne

legal_move_combat:
	jsr check_slow_terrain
	bmi ==> beq
```


***
## Simplify water check result

8 bytes reclaimed in ULT4

### Analysis

Inspired by the previous optimization, I looked for other places where an `A = 0 | -1` result could be replaced with a status flag check.

The routine that checks for permissible ship movement was a fun one to revise. Here is a visualization (not to scale) of tile types $00-$FF where 'A' indicates movement is allowed (see also the Commodore file [tiles.png](https://raw.githubusercontent.com/sean-gugler/u4remastered/master/src/tiles/tiles.png))

```
| deep water | shallow water, various | whirlpool, twister | monsters |
|AAAAAAAAAAAA|------------------------|AAAAAAAAAAAAAAAAAAAA|----------|
```

The retail logic could be summarized thus:

1. if tile < shallow water, YES
2. else if tile < whirlpool, NO
3. else if tile < monster, YES
4. else NO

```
can_ship_move_here:
	cmp #tile_water_shallow
	bcc @yes
	cmp #tile_whirlpool
	bcc @no
	cmp #tile_monster
	bcs @no
@yes:
	lda #$00
	rts
@no:
	lda #$ff
	rts
```

While this is a sensible approach, it occurred to me that each "if" relies on checking the C (carry) flag after CMP ... so if I could re-order the checks in a way that CMP results themselves are the return value, I could not only eliminate the `lda #$00` and `lda #$ff` instructions, I might be able to avoid any explicit SEC or CLC.

This is achieved by first splitting the range in half. In both sub-ranges, the lower portion (C=0) is "allowed" and the upper portion (C=1) is "denied". The new logic looks like this:

```
if tile < whirlpool
    return (tile < shallow water)
else
    return (tile < monster)
```

### Implementation

```
; INPUT: A = tile type
; OUTPUT: C set = cannot move here
can_ship_move_here:
	cmp #tile_whirlpool
	bcs @high
	cmp #tile_water_shallow
	rts
@high:
	cmp #tile_monster
	rts
```

As with the previous optimization, we must also update each place that calls this routine to check the C flag instead of the A register upon return.

| Meaning | Old API | New API |
| - | - | - |
| allowed | A=0 : beq, bpl | C=0 : bcc |
| denied | A=-1 : bne, bmi | C=1 : bcs |

```
cmd_direction_up:  ; likewise for down, left, right
@move_ship:
	jsr can_ship_move_here
	bpl ==> bcc
```


***
## Redundant code in random-modulo

7 bytes reclaimed in ULT4

### Analysis

The basic `j_rand` routine returns a complete pseudo-random byte, producing a number in the range 0-255.

Many of the random numbers needed by the game are in a range that's a power of 2. In those situations the caller will just bit-mask the result from `j_rand` directly.

For other ranges, the following `rand_modulo` routine implements the "rand % N" formula to produce results in the range 0 through N-1. (The distribution is not uniform, but it's good enough.)

While studying this code, I found some unnecessary parts. I've marked them here with inline comments:

```
rand_modulo:
	cmp #$00
	beq @done
	sta modulus
	jsr j_rand
@subtract:
	cmp modulus
	bcc @clear_flags
	sec               ; C=1 anyway here; bcc above did not branch
	sbc modulus
	jmp @subtract

@clear_flags:
	cmp #$00          ; calling code never checks flags, only A register
@done:
	rts

modulus:
	.byte 0           ; we can use address $F1 in zero page instead
```

$F1 is a safe location for temporary use. The only other places that use it are the moongate sprite animation and the line-of-sight calculation. Both uses are scoped to their respective subroutines, not expected to persist, so none of them interfere with each other.

Using a zero-page address for `modulus` saves one additional byte each in the `sta`, `cmp`, and `sbc` instructions that refer to it.

### Implementation

Remove the lines marked above, and add this one line to the top of the file:

```
modulus = $f1
```


***
## Combine duplicate terrain checks

85 bytes reclaimed in ULT4

### Analysis

The `collide_terrain` section within `legal_move_world_twn` is nearly identical to the one within `legal_move_combat`. The differences are:

| | `legal_move_world_twn` | `legal_move_combat` |
| - | - | - |
| X register | given as input to subroutine | `ldx zp_cur_foe_index` |
| A register | `lda object_tile_type,x` | `lda combat_foe_tile_type,x` |
| ship check | present | absent |
| restore X | required | absent |

We can combine these into a single new subroutine by starting after the first two items, so that `A` is the sole input value, and incorporating the ship check and `X` restoration.

There is no harm in checking for a ship during combat even though there will never be one. There is no harm in "restoring" `X` for combat even if its previous value was never saved; the caller expects nothing of the `X` register on return so it can be anything, even garbage. For both of these, the extra cycles of runtime are worth the byte savings.

Even though the instance in `legal_move_world_twn` has all the features we want, it will be better to eliminate that one and replicate its unique features into the second instance for reasons of code compactness and `X` scope reduction in a later optimization.

### Implementation

The new subroutine and its two call sites look like this:

```
legal_move_world_twn:
	stx zp_save_reg2
	[...]
	lda object_tile_type,x
	jsr collide_terrain     ; [1] NEW, replaces in-line clone
	rts

legal_move_combat:
	[...]
	ldx zp_cur_foe_index
	lda combat_foe_tile,x
	; continue, since the new shared routine immediately follows

collide_terrain:
	bpl @land
	cmp #tile_twister
	bcc @water
	beq @fly
	cmp #tile_bat
	beq @fly
	cmp #tile_ghost
	beq @phase
	cmp #tile_insects
	beq @fly
	cmp #tile_zorn
	beq @phase
	cmp #tile_daemon
	beq @fly
	cmp #tile_dragon
	beq @fly
	cmp #tile_balron
	beq @fly
	bne @land
@phase:
	lda zp_tile_type
	cmp #tile_water_end
	bcc @deny
	cmp #tile_field_lightning
	bne @allow
	beq @deny
@land:
	lda zp_tile_type
	jsr j_blocked_tile
	bpl @allow
	bmi @deny
@water:
	cmp #tile_pirate
	bne @water_creature
	lda zp_tile_type
	cmp #tile_water_shallow
	bcc @allow
	bcs @deny
@water_creature:
	lda zp_tile_type
	cmp #tile_water_end
	bcc @allow
	bcs @deny
@fly:
	lda zp_tile_type
	cmp #tile_water_end
	bcc @allow
	jsr j_blocked_tile   ; [2] ONCE (see below)
	bpl @allow
	bmi @deny

@allow:
	ldx zp_save_reg2
	lda #$00
	rts
@deny:
	ldx zp_save_reg2
	lda #$ff
	rts
```

1. The new call is implemented as JSR+RTS instead of JMP because I need it this way for an "X preservation" improvement below.

2. At the line marked "ONCE" above, the retail edition had this call TWICE in a row for no apparent reason.


***
## Simplify terrain check result

There are several parts to this optimization. Each will get its own sub-section below.

Continuing the idea of using the Carry flag for yes/no results instead of the `A` register, there are 8 calls to `legal_move_world_twn`, 4 calls to `legal_move_combat`, and 3 calls to `legal_move_dungeon` that will need their branch type modified for testing the result:

| Meaning | Old API | New API |
| - | - | - |
| allowed | A=0 : beq, bpl | C=0 : bcc |
| denied | A=-1 : bne, bmi | C=1 : bcs |

We will also want to look at the new `collide_terrain` routine, introduced in the previous optimization section, as its return value is relayed directly by both `legal_move_world_twn` and `legal_move_combat` as their own return value.

Where possible, we will try to completely eliminate the finalizing blocks that return fixed "true/false" values, and instead directly return from the code that would otherwise branch to these blocks. The C flag is often already set the way we want it from the CMP instruction that those branches rely on.


### World and Towne

With the return value change there is opportunity—necessity, even—to tighten up the X register preservation for `legal_move_world_twn`.

We'd prefer that `collide_terrain` not have to care about that preservation. It would be both cleaner and more compact to do this:

```
legal_move_world_twn:
	stx zp_save_reg2
	[...]
	jsr collide_terrain
	ldx zp_save_reg2
	rts

collide_terrain:
	[...]
@allow:
	lda #$00
	rts
@deny:
	lda #$ff
	rts
```

We could not do this before, because doing `ldx` AFTER the `lda` will overwrite the Z flag that calling code needed to check:

```
	[...]
	jsr legal_move_world_twn
	bne @not_allowed    ; BNE - Z from ldx! oops!
	[...]
```

We can do it now though, because the C flag is not affected by `ldx`.

```
	[...]
	jsr legal_move_world_twn
	bcs @not_allowed    ; BCS - C unchanged by ldx. SAFE!
	[...]
```

2 bytes are saved by relocating the two `ldx zp_save_reg2` steps out of `collide_terrain` and into a single step upon its return.


### Collide Terrain

So why is the above edit "necessary" and not merely "desirable"? Because we're about to eliminate these return value blocks entirely:

```
@allow:
	lda #$00
	rts
@deny:
	lda #$ff
	rts
```

This saves us 6 bytes right away.

We can also compact the following code since we know that dragon and balron are the two highest numbered tiles that exist:

```
	cmp #tile_dragon
	beq @fly   ; if =
	cmp #tile_balron
	beq @fly   ; if =
	bne @land
```

Furthermore, by relocating the "@land" block to immediately follow this code, we can let it fall through and eliminate the BNE instruction.

```
	cmp #tile_dragon
	bcs @fly   ; if >=
@land:
```

Together this saves us another 6 bytes.

The following sub-sub-sections show changes to the various collision types within `collide_terrain`. It will help to know these symbolic values for Ultima IV's tile sprite sheet:

```
tile_water_deep = $00
tile_water_coast = $01
tile_water_shallow = $02
tile_water_end = tile_swamp = $03
```

By game design rules for Ultima IV, "swamp" does not count as "water". I use the "end" naming convention to indicate "one higher than last value in a range" (see [Stack Overflow](https://stackoverflow.com/questions/4504662/)).

#### Phase

For creatures that can "phase" through solid objects but not through water or lightning, the original logic simply tests the terrain for those two cases.

```
@phase:
	lda zp_tile_type
	cmp #tile_water_end  ; 3
	bcc @deny         ; anything < "end" is water
	cmp #tile_field_lightning
	bne @allow        ; everything else is allowed
	beq @deny         ; lightning denied
```

Since the water check already makes use of the C flag, we would like to return that result directly. So we will move it to the end and do the lighting check first. Conveniently, when BEQ is taken for lightning, we know that the CMP result will have also set the C flag to 1, which is what we want since that means "deny".

```
@phase:
	lda zp_tile_type
	cmp #tile_field_lightning
	beq @return        ; Z=1 implies C=1, jump to a known RTS
```

For water we will have to invert the value of the C flag. We need to deny (C=1) values below (<) "water_end" and allow (C=0) values above or equal (>=), which is the opposite of what CMP will give us. There is a simple trick that will only cost 2 extra bytes: by swapping the arguments to `lda` and `cmp`, we swap the polarity of C. That is, instead of "C=1 if tile >= $03" we have "C=1 if $02 >= tile".

```
	lda #tile_water_shallow  ; 2
	cmp zp_tile_type   ; inverted C
	rts
```

Despite the extra `lda`, this change still saves us 1 byte overall.

#### Water

For creatures that swim, a simple check is made that the target tile is water. Pirate ships are furthermore excluded from _shallow_ water.

```
@water:
	cmp #tile_pirate
	bne @water_creature

	lda zp_tile_type
	cmp #tile_water_shallow  ; 2
	bcc @allow
	bcs @deny

@water_creature:
	lda zp_tile_type
	cmp #tile_water_end      ; 3
	bcc @allow
	bcs @deny
```

In both cases, we would like to directly return the result of the CMP water check. We do not need to invert the C flag as we did with Phase, because we now want water to be allowed (C=0) and non-water denied (C=1) which is the ordinary result of our usual `lda, cmp` sequence.

To accommodate pirates, we'll make use of a different trick. Since the two comparison ranges differ only by 1 (tile >= 2 vs tile >= 3) we can use SBC ("subtract with carry") instead of CMP ("compare"). The two instructions affect the status flags the same way, but SBC conveniently subtracts an additional 1 when given C=0. So by making sure C is set up right beforehand, both cases can be represented by a single SBC instruction. (SBC also changes A while CMP does not, but this is fine since the original code expected A to change, not be preserved.)

After our CMP check to match #tile_pirate, apart from the Z value we're interested in we also observe that C=1 no matter what because no water-bound creatures have a lower number than pirate. This is the C we want for pirates (tile >= 2), so we'll `BEQ` directly to the SBC call, and have non-pirates fall through with a `CLC` (tile >= 3).

```
@water:
	cmp #tile_pirate    ; always set C, all water foes are >= pirate
	beq :+
	clc     ; make SBC behave like "CMP shallow + 1" (3)
:	lda zp_tile_type
	sbc #tile_water_shallow  ; all water foes except pirates allowed in shallow
	rts
```

This saves us 10 bytes.

#### Land-bound and Flying

Land creatures need to call `j_blocked_tile` to determine whether the tile is passable terrain (grass, forest, flagstone, brick, etc.) or not (mountain, wall, campire, etc.). Flying creatures make the same call, but also allow water.

```
@land:
	lda zp_tile_type
	jsr j_blocked_tile
	bpl @return_true
	bmi @return_false

@fly:
	lda zp_tile_type
	cmp #tile_water_end
	bcc @return_true
	jsr j_blocked_tile
	bpl @return_true
	bmi @return_false
```

The return value from `j_blocked_tile` is the N flag ("negative") where N=1 means blocked. This is a natural result of its internal looping logic; it will take extra code to move the N value into the C flag with the same parity. Rather than changing that function, which would mean changing the branch type for all the other places that call it, we may as well put the extra code here. It takes just 3 bytes of logic to do this: push the flags onto the stack (PHP), pull them into the A register (PLA), and rotate-left the high bit (N flag) into the C flag.

```
@land:
	lda zp_tile_type
	jmp @return_blocked

@fly:
	lda zp_tile_type
	cmp #tile_water_end
	bcc @return   ; jump to a known RTS
@return_blocked:
	jsr j_blocked_tile
	php    ; convert  bpl => bcc
	pla    ; and      bmi => bcs
	rol    ; via bit shifting
	rts
```

Fly ends up being the same size, but sharing its code with Land saves us 4 bytes.

### Blocked Tile

While we're here, I notice that `j_blocked_tile` results are only ever tested for "bpl" and "bmi". It is therefore redundant to explicitly set the N flag when we know it is already 1.

```
@next:
	dex
	bmi :+       ; N=1 when BMI branches
	cmp walkable_tiles,x
	bne @next
	rts          ; <<< return N=0 when CMP is EQ
:	lda #$ff     ; <<< set N=1
	rts
```

Removing the lines marked "<<<" saves us another 3 bytes in SUBS.


### World and Towne, again

Let's revisit `legal_move_world_twn` now that we've eliminated the @allow and @deny blocks. This causes a problem for three custom checks that rely on jumping directly into those blocks:

```
legal_move_world_twn:
	stx zp_save_reg2
	[...]
	jsr check_slow_terrain
	bne @collide_other_foe
	jmp @deny
@collide_other_foe:
	[...]
	cmp #tile_chest
	beq @skip
	jmp @deny
@skip:
	[...]
	cmp player_ypos
	bne @check_pirate
	jmp @deny
@check_pirate:
	[...]
	jsr collide_terrain
	ldx zp_save_reg2
	rts
```

We must append a new block to this routine to replace the one we lost. Since we cannot rely on the C flag having any consistent value across the three uses, we'll force a fixed value here with SEC.

We'll also change its label from local "@deny" to global "deny_move" so that we can re-use it from the combat routine later on.

```
deny_move:
	ldx zp_save_reg2
	sec
	rts
```

This costs us 4 bytes, but notice that we no longer need the "branch over JMP" structure for the three test cases. That was necessary when the "deny" block in the original code was too far away for branches to reach. Putting this one closer—as I hinted in the "Combine duplicate terrain checks" section above—lets us restructure them to recover more bytes than we spent. We'll invert BEQ/BNE and eliminate the JMP:

```
legal_move_world_twn:
	[...]
	jsr check_slow_terrain
	beq deny_move
@collide_other_foe:
	[...]
	cmp #tile_chest
	bne deny_move
@skip:
	[...]
	cmp player_ypos
	beq deny_move
@check_pirate:
	[...]
```

Incidentally, we can also shave a little execution time (not bytes, alas) by having the `player_ypos` check branch directly to an RTS instead of SEC,RTS. When CMP results in an exact match (Z=1), that always implies C=1 as well, which is the return value that means "deny".

Eliminating the 9 JMP bytes, adding back the cost of `deny_move`, gives us a net savings of 5 bytes.


#### X preservation

Can we take one step further, and eliminate `ldx zp_save_reg2` from the new `deny_move` block? Can we actually eliminate `X` preservation altogether?

None of the code within `legal_move_world_twn` changes `X` so we only need to examine the subroutines it calls. If `X` is never changed, there's no need to take special steps to preserve it with `stx / ldx` wrappers.

* `jsr check_slow_terrain` - *SAFE*. Examination of this function shows it does not affect X, neither before nor after my earlier refactor to "Convert terrain check from if/else-if series into table lookup".
* `jsr j_rand` - *SAFE*. This function also does not affect X.
* `jsr collide_terrain` - this is the new call; let's look inside it.
* `jsr j_blocked_tile` - *UNSAFE*. Since this is called from many places, we'd better not alter it.

Oh well, too bad we can't completely eliminate it. At least we learned that `collide_terrain` is the only call that needs protection.

```
legal_move_world_twn:
	[...]
	stx zp_save_reg2
	jsr collide_terrain
	ldx zp_save_reg2
	rts
deny_move:
	sec
	rts
```

This revision saves us another 2 bytes since we no longer need protection in `deny_move` at all.


### Combat

Getting back to replacing `A` register and N flag with C flag, our other client of the `collide_terrain` routine now needs fixing up.

The original authors of this routine took a different approach to "far jumps" than for its cousins in World and Towne. They still lead to the appropriate deny/allow blocks later in `collide_terrain`, but via local mini-blocks as follows:

```
legal_move_combat:
	[...]
	jsr check_slow_terrain
	beq @deny            ; local
	[...]
@is_fleeing:
	ldx zp_cur_foe_index
	lda combat_foe_hp,x
	cmp #hp_fleeing + 1
	bcc @allow           ; local
@deny:
	jmp @collide_deny    ; far jump
@allow:
	jmp @collide_allow   ; far jump
	[...]
	jsr j_rand
	and #chance_4
	bne @deny            ; local
```

We can patch the two "deny" branches to our new `deny_move` block above, since it is near enough for a branch.

In the case of `is_fleeing`, the result of CMP already yields the C value we want, 0 for Allow and 1 for Deny. So its handler can be replaced with a simple RTS.

There are two other checks for Z=1 a bit later, before `collide_terrain` is reached, that similarly can branch to a known RTS instead of `deny_move`, since Z=1 after CMP always implies C=1 as well.

Our final revision looks like this:

```
legal_move_combat:
	[...]
	jsr check_slow_terrain
	beq deny_move
	[...]
@is_fleeing:
	ldx zp_cur_foe_index
	lda combat_foe_hp,x
	cmp #hp_fleeing + 1  ;sec (deny) if HP > fleeing
@return:
	rts
	[...]
	jsr j_rand
	and #chance_4
	beq deny_move
	[...]
	lda combat_foe_cur_y,x
	cmp dest_y
	beq @return    ; Z=1 implies C=1
	[...]
	lda combat_player_ypos,x
	cmp dest_y
	beq @return    ; Z=1 implies C=1
```

Altering branch types has no effect on byte count, but eliminating the local mini-blocks saves us 5 more bytes.


### Dungeon

Like the others, `legal_move_dungeon` has some explicit return blocks that we can easily replace.

```
@allow:
	lda #$00
	rts
@pop_deny:
	pla
@deny:
	lda #$ff
	rts
```

Every branch to "deny" follows this pattern:

```
	cmp VALUE
	beq @deny
```

In all such cases, we can have the "deny" destination be a simple RTS because—as noted earlier—after CMP, Z=1 always imples C=1.

In the cases for "allow", we have no guarantee on the prior value of C so we must CLC and then RTS.

Our revised code looks like this, saving 5 bytes:

```
@allow:
	clc
@deny:    ; Z=1 implies C=1
	rts
```

There is only one case that uses "pop_deny", preserving `A` for re-use after masking:

```
	pha
	and #dng_tile_foe_mask
	bne @pop_deny
	pla
```

For this we need a SEC before RTS. Since it isn't re-used by anything else, it may as well live here, in-line, at a cost of 3 bytes.

```
	pha
	and #dng_tile_foe_mask
	beq @no_foe
	pla  ; NEW
	sec  ; NEW
	rts  ; NEW
@no_foe:
	pla
```

In total we save 2 bytes.


### Other

There are two other minor reductions we can make. One is effectivly a "JUMP here" that can be eliminated.

```
@facing_south:
	lda delta_y
	beq @turn_or_sail
	bpl @try_sail_n_s
	bmi @turn_or_sail   ; redundant
@turn_or_sail:
```

The other relies on internal knowledge of a subroutine's implementation:

```
foes_vanquished:
	[...]
	jsr j_blocked_tile
	bmi @done
	bcc @done   ; dormant
```

When `j_blocked_tile` matches a blocked tile, its final CMP instruction will have set both N=0 and C=1 flags. If bmi fails to branch, there's no way the bcc can branch.

This reclaims 4 more bytes.

### Summary

All together, 47 bytes are reclaimed in ULT4 and 3 in SUBS.


***
## Convert attack sprite from if/else-if series into table lookup

55 bytes reclaimed in ULT4

### Analysis

The original code tests for each possible foe that can launch a ranged attack, branching to its appropriate sprite assignment block.

```
get_rangeattack_type:
	cmp #tile_class_mage
	beq @attack_blue
	cmp #tile_lord_british
	beq @attack_blue
	cmp #tile_nixie
	beq @attack_small
	[...etc]
	cmp #tile_balron
	beq @rand_field
@default:
	lda #$00
	rts

@poison:
	lda #tile_field_poison
	rts
@lightning:
	lda #tile_field_lightning
	rts
[...etc]
@attack_small:
	lda #tile_attack_small
	rts
@rand_field:
	jsr j_rand
	and #$03
	clc
	adc #tile_field_first
	rts
```

This is essentially hard-coded game data. It's not an unreasonable approach for small amounts of data, but for 21 entries it's more compact to use tables.

### Implementation

For indexing the new tables, I've chosen to use the Y register because it is idle in the calling code, while X is allocated for a needed value.

The new routine looks like this:

```
get_rangeattack_type:
	ldy #range_table_size - 1
@next:
	cmp range_foe,y
	beq @found
	dey
	bne @next   ; loop ends when Y = 0
@found:
	lda range_sprite,y
	bpl @done   ; All attack sprites are < $80; $FF means "random field"
@rand_field:
	jsr j_rand
	and #$03
	clc
	adc #tile_field_first
@done:
	rts

range_foe:
	.byte 0
	.byte tile_class_mage
	.byte tile_lord_british
	.byte tile_nixie
	[...etc]
	.byte tile_balron
range_sprite:
	.byte 0   ; DEFAULT
	.byte tile_attack_blue
	.byte tile_attack_blue
	.byte tile_attack_small
	[...etc]
	.byte $ff
range_table_size = * - range_sprite
```


***
## Math optimizations

30 bytes reclaimed in ULT4, 3 bytes ADDED in SUBS

### Sign

Earlier I noted that `jsr getsign` only occurs once in SUBS. It turns out there is an identical routine in ULT4.

```
math_sign:
	cmp #$00
	beq @done
	bmi :+
	lda #$01
	rts

:	lda #$ff
@done:
	rts
```

We're better off rolling back the previous optimization and instead exposing the SUBS routine through its jump table API for external use, then replace every JSR `math_sign` in ULT4 with JSR `j_math_sign`.

```
j_math_sign:
	jmp getsign
```

This reclaims 12 bytes in ULT4, adding 3 bytes in SUBS.

### Absolute Value

The tail of the `math_abs` routine is identical to the independent `math_negate` routine.

```
math_abs:
	cmp #$00
	bmi @negate
	rts
@negate:
	eor #$ff
	clc
	adc #$01
	rts

math_negate:
	eor #$ff
	clc
	adc #$01
	rts
```

We can eliminate the duplicate section and branch directly to the existing routine. Better yet, we can invert the branch polarity and use BPL to jump to the RTS, letting N=1 fall through to `math_negate`.

Furthermore, we can eliminate the initial `cmp #$00` because the `A` register is always manipulated immediately before calling, which will already set the N flag for our BPL instruction to test.

```
math_abs:
	bpl math_done
math_negate:
	eor #$ff
	clc
	adc #$01
math_done:
	rts
```

This reclaims 9 bytes in ULT4.

### Move count

The game keeps track of how many moves the player has made in a 4-byte BCD counter. For example, after 12,345,678 moves the bytes at `move_counter` would look like this in hexadecimal: `12 34 56 78`.

The types of monsters that can spawn randomly get harder the longer you play.

```
; Set difficulty based on how long you've been playing
	lda move_counter
	bne @foes_hard      ;moves >= 1,000,000
	lda move_counter + 1
	cmp #$01
	bcc @foes_easy      ;moves < 10,000
	beq @foes_medium    ;moves < 20,000
	cmp #$03
	bcs @foes_hard      ;moves >= 30,000
@foes_medium:
	lda #$07     ;mask, orc - wisp
	jmp @choose_monster
@foes_easy:
	lda #$03     ;mask, orc - snake
	jmp @choose_monster
@foes_hard:
	lda #$0f     ;mask, orc - balron
@choose_monster:
```

The first check prevents "wrap around" back to easy every time the low 3 bytes overflow past `.. 99 99 99` to `.. 00 00 00`.

At first glance, the next three checks look sequential, easy -> medium -> hard. But there is a "fall through" case after hard, so we really have four code paths for values of `A`: $00 easy, $01 medium, $03+ hard, $02 medium. This can be tightened up as follows:

```
	lda move_counter + 1
	beq @foes_easy      ;moves < 10,000
	cmp #$03
	bcs @foes_hard      ;moves >= 30,000
@foes_medium:           ;moves >= 20,000 and < 30,000
```

This saves 4 bytes. We can save 2 more by replacing both 3-byte JMP `@choose_monster` with 2-byte BNE `@choose_monster`, since Z flag is  guaranteed 0 after the given LDA values. (Note however, BNE executes 1 cycle slower than JMP. This doesn't matter for Ultima IV but beware of adopting this technique in other projects where speed might matter.)

### Favorable Wind

By game design, sailing movement is allowed 1/4 of the time if the player sails upwind, 3/4 of the time sailing downwind, and always allowed when tacking across wind.

To calculate movement success, the game first compares whether the direction wind is blowing from matches the direction player is traveling toward (upwind). Then it inverts the wind direction value and compares again (downwind). If neither matches, then it doesn't matter whether it's coming from left or right relative to the travel direction, it is allowed (tacking).

```
is_wind_favorable:
	cmp wind_direction
	beq @upwind
	clc
	adc #$02     ;opposite
	and #$03     ;modulo
	cmp wind_direction
	bne @yes
@downwind:
```

Direction values are 0,1,2,3 for West, North, East, South, respectively. The retail code calculates "opposite direction" with the formula "(dir + 2) MOD 4". A simpler way is to consider these values in binary as b00,b01,b10,b11 and use the formula "dir ^ b10" to invert the upper bit.

```
is_wind_favorable:
	cmp wind_direction
	beq @upwind
	eor $02      ;opposite
	cmp wind_direction
	[...]
```

This reclaims 3 bytes in ULT4.


***
# Discarded Changes

***
## Auto-resurrect the main player

### Symptom
If you ask Lord British for health, and your main player (first slot) is dead, Lord British does not resurrect you. Yet there is code to suggest he should.

### Analysis
It is unclear whether this code was deliberately abandoned or accidentally neglected. Either way, it is dormant and impossible to reach.
```
src/patchedgame/britannia/LORD.s

$8810: A9 01               LDA #$01
$8812: 85 D4               STA curr_player
$8814: 20 2D 08            JSR j_get_stats_ptr
$8817: A0 45               LDY #$45     ;BUG: should be #$12
$8819: B1 FE               LDA (ptr1),Y
$881B: C9 C4               CMP #status_Dead
$881D: D0 3C               BNE @alive
$881F: A9 C7               LDA #status_Good
$8821: 91 FE               STA (ptr1),Y
$8823: 20 30 08            JSR j_printname
$8826: 20 21 08            JSR j_primm
$8829: D4 C8 CF D5 [...]   .BYTE "THOU SHALT LIVE AGAIN!"
```
The index value $45 makes no sense. It points to the 6th letter of the player name in the 3rd slot. It should instead be $12 to point to the health status of player 1. Imagination fails me to understand how $45 ended up there.

This code is unreachable without cheating because the name of player 3 can never coincidentally have a 'D' as the 6th letter. None of the recruitable characters have a 'D' there. The only name you have arbitrary control over is slot 1, and the game prohibits reordering to move that player out of that slot. If however you were to use a saved game editor and put a "RICARDO" in slot 3, asking Lord British for HEALING would change his name to "RICARGO" and display the above message using the player name from slot 1, without actually resurrecting anyone.

I'm inclined to believe this feature was deliberately abandoned. There is evidence of other abandoned or unfinished messages in the code, such as the unused "GO AWAY!" response when talking with a hostile or reluctant NPC. Since resurrection can be purchased at any healer for a reasonable price that can be earned with roughly six combat victories, it doesn't seem necessary to re-balance the game by reviving or repairing this feature.

### Fix
Declined. Observable behavior left unchanged. Dormant code removed to make room for other changes.

***
## Enforce limit on character-class foes

### Symptom
There is a flaw in some dormant code that attempts to enforce a limit on the number of foes that will appear in the combat arena. This was discovered while studying and symbolicating the code.

### Analysis
There are two sections of code that calculate the number of foes: one is general-purpose, the other is specific to townes (but not inns).

The general code has logic specific to NPC-type foes. There is a flaw lurking in this logic, but the entire code block is dormant and unreachable in practice because the game rules of Ultima IV have been designed such that character-class types are only encountered in townes. They are never spawned as wandering encounters in the world, dungeon, nor inn.

Here is where the decision is made whether to use the general 'set_foe_count' or the specific 'towne_arena' routine:
```
initialize_arena:
$707C: A5 0B               LDA game_mode
$707E: C9 82               CMP #mode_combat_inn
$7080: F0 06               BEQ :+
$7082: 85 E8               STA game_mode_pre_combat
$7084: A9 80               LDA #mode_combat_wandering
$7086: 85 0B               STA game_mode
$7088: A5 E8       +       LDA game_mode_pre_combat
$708A: C9 02               CMP #mode_towne
$708C: D0 1A               BNE set_foe_count     ;Not towne?  set_foe_count.
$708E: A5 0B               LDA game_mode
$7090: C9 82               CMP #mode_combat_inn
$7092: F0 14               BEQ set_foe_count     ;Inn combat?  set_foe_count.
@towne_arena:
$7094: A5 C0               LDA foe_type_encountered
$7096: C9 50               CMP #tile_guard
$7098: F0 05               BEQ @maximize_foes
$709A: A9 00               LDA #$00     ;# max index 0 = just one foe
$709C: 4C C2 70            JMP clamp_foe_count
```

The dormant code is from $70AC to $70B2:
```
set_foe_count:
$70A8: A5 E6               LDA foe_type_combat
$70AA: 30 07               BMI @lookup_max_foes  ;ALWAYS branches. No foe types < $80 ever reach 'set_foe_count'.
$70AC: 20 4E 08            JSR j_rand
$70AF: 29 07               AND #$07              ;1-8 character foes
$70B1: D0 0F               BNE clamp_foe_count   ;FLAW: should branch unconditionally!
@lookup_max_foes:
$70B3: 20 86 7E            JSR foe_index_from_tile
$70B6: AA                  TAX 
$70B7: BD 39 7E            LDA foe_max_count,X   ; <-- table size $24, PIRATE through BALRON
$70BA: 20 EE 7E            JSR rand_modulo
$70BD: 18                  CLC 
$70BE: 7D 39 7E            ADC foe_max_count,X
$70C1: 4A                  LSR 
clamp_foe_count:
$70C2: 85 EA               STA zp_cur_foe_index
$70C4: 8D 5D 7E            STA foe_count
$70C7: 4A                  LSR          ;Must be less than 2x party size
$70C8: C5 0F               CMP party_size
$70CA: 90 09               BCC @choose_foe_slot
$70CC: A5 0F               LDA party_size
$70CE: 0A                  ASL 
$70CF: 20 EE 7E            JSR rand_modulo
$70D2: 4C C2 70            JMP clamp_foe_count
```

The latent flaw would occur if the random number is $00. That should really mean "one foe". (The 'choose_foe_slot' routine loops until `foe_count < 0`). Instead, it skips the branch and looks up a max count for foe type $00.

The 'foe_index_from_tile' routine converts a tile type into a table index. Monsters (type $80 and above) are assigned the first $24 values, followed by $10 more for the NPC types. That's fine for the 'foe_power_table' which has $34 entries, but the 'foe_max_count' table only has $24. It was not written to expect any NPC lookups. The value fetched for type $00 will be the next byte after the end of the table ... which happens to be the location 'foe_count' is stored! The end result is fairly benign, it won't break anything in the game, but it does lead to occasionally inconsistent behavior. Or it would, if it weren't dormant.

### Fix
I decided to leave it alone since I can't really test it. If someone were to use this game engine to create a new experience with different game data, you'll probably want to patch that "BNE clamp_foe_count" to be "BPL clamp_foe_count" instead.

***
## Steed can be attacked in towne.

### Symptom
If you dismount in a towne from a horse you are riding, you can attack it and enter combat.

### Analysis
This seems unintentional, as you cannot do the same on the world map. Like the error of attackable chests, it's an artifact that all object slots are treated as NPCs in a towne, and a dismounted horse uses one of those slots.

### Fix
We could add a case for horses to the "not attackable" exemption check, alongside whirlpools and twisters. However, it sort of makes sense that a horse—as a creature—could be attacked. So I left it alone.
