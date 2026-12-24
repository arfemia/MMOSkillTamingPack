# MMO Skill Tree - Taming Pack

A content pack for the MMO Skill Tree mod that adds the **Taming** skill's
quests, achievements, and level rewards.

## Requirements

- A Hytale Update 8 (0.8.x) server. The pack won't load on Update 7.
- MMO Skill Tree (the main mod), 2.0.0 or newer, with Ziggfreed's CommonLib 3.0.0
  or newer, the library it already requires.
- Alec's Animal Husbandry (the companion mod), for this pack's quests and
  achievements: they count its companions' feeding, harvesting, breeding and
  fighting, and stay hidden without it. The Taming skill itself levels on every
  server, from feeding, taming, milking and shearing the game's own animals.

## Install

1. Drop `MMOSkillTamingPack-1.3.0.zip` into your server's `Mods/` folder
   (alongside the MMO Skill Tree jar and Alec's Animal Husbandry).
2. Restart the server.

Singleplayer is different for a world you already made: Hytale leaves a newly added mod off there, so
enable it in that world's Mods tab. A dedicated server enables it without asking.

## Build (from source)

```powershell
.\build.ps1                  # build the zip, and install it if a Mods folder is known
.\build.ps1 -Install:$false  # build only, no copy
```

The script is self-contained and cross-platform (`pwsh ./build.ps1` works on macOS/Linux). It zips with the forward-slash plus directory entries Hytale needs; never use `Compress-Archive`. The built zip is named `MMOSkillTamingPack-<version>.zip` from the manifest version. To auto-install on build, set `HYTALE_MODS_DIR` once to your Hytale `UserData/Mods` folder (or pass `-ModsDir <path>`); without it the script just builds the zip.

## What it adds

- Progression quests (First Bond, Companion Keeper, Beastmaster) that grant
  Taming XP.
- Repeatable daily and weekly quests: a daily breeding goal, a daily companion-care
  goal (feeding and harvesting), and a weekly husbandry goal, each paying Taming XP
  that grows with your Taming level.
- Achievements for every companion activity: a four-tier "Tamer" level chain (to
  Grandmaster at Taming 100), a five-tier breeding chain (to 25,000 bred) plus a
  1,000,000 lifetime-XP "Bloodline" milestone, and three-tier chains for feeding
  (Caretaker), harvesting (Forager), and companion combat (War Beasts).
- XP-boost rewards at Taming levels 15, 50, and 100, waiting on the Taming skill's
  Rewards page for you to collect.

## Tuning

What feeding, taming, harvesting, breeding and a companion's combat pay Taming ships
with MMO Skill Tree itself, as its `Mmo_Taming_Xp` XP source: retune a row on the
XP Sources screen of `/zigadmin`, and set it to `0` to turn it off. What this
pack's quests and achievements pay is minutes of play, priced by a row of the XP
price table: retune those on the XP Prices screen.
