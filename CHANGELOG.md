# Changelog

## 1.0.15
- Talent data for game build 1.60.1.71619, the same as wow-4e.com. No talents changed, so your saved builds read the
  same; without this update the export box warns that the data is from an older game build.

## 1.0.14
- Talent data for game build 1.60.1.71542, the same as wow-4e.com:
  - Warrior Protection: changed: Iron Will.
- Builds for Warrior made before this update import with a warning that their talents have moved: open them in the
  Build Calculator on wow-4e.com, fix them and import them again.

## 1.0.13
- Talent data for game build 1.60.1.71346, the same as wow-4e.com. No talents changed, so your saved builds read the
  same; without this update the export box warns that the data is from an older game build.

## 1.0.12
- Talent data for game build 1.60.1.71309, the same as wow-4e.com:
  - Druid Balance: new: Starlight Wrath, Moon and Stars, Dreamstate; gone: Improved Wrath, Improved Moonfire,
    Moonfury; changed: Improved Starfire.
- Builds for Druid made before this update import with a warning that their talents have moved: open them in the
  Build Calculator on wow-4e.com, fix them and import them again.

## 1.0.11
- Talent data for game build 1.60.1.71139, the same as wow-4e.com. No talents changed, so your saved builds read the
  same; without this update the export box warns that the data is from an older game build.

## 1.0.10
- Talent data for game build 1.60.1.71091, the same as wow-4e.com. No talents changed, so your saved builds read the
  same; without this update the export box warns that the data is from an older game build.

## 1.0.9
- Talent data for game build 1.60.1.71037, the same as wow-4e.com. No talents changed, so your saved builds read the
  same; without this update the export box warns that the data is from an older game build.

## 1.0.8
- Talent data for game build 1.60.1.70959, the same as wow-4e.com. No talents changed, so your saved builds read the
  same; without this update the export box warns that the data is from an older game build.

## 1.0.7
- New plan and Edit now plan all the way to level 60, as the Build Calculator on wow-4e.com does, whatever your
  character's level. Before, a plan stopped at the points you had now.
- Talent tooltips in the planner show the rank you've planned and, below it, the next rank, as the game's talent
  window does (Wand Specialization: 13%, next rank 25%). Before, every talent showed one rank's words whatever you
  had planned. The order lists, in the planner and beside the talent window, show each step's own rank too.

## 1.0.6
- Talent data for game build 1.60.1.70938, the same as wow-4e.com. No talents changed, so your saved builds read the
  same; without this update the export box warns that the data is from an older game build.

## 1.0.5
- Talent data for game build 1.60.1.70888, the same as wow-4e.com. No talents changed, so your saved builds read the
  same; without this update the export box warns that the data is from an older game build.

## 1.0.4
- Talent data for the game patch of 8 November 2026 (build 1.60.1.70862), the same as wow-4e.com. No talents
  changed, so your saved builds read the same; without this update the export box warns that the data is from an
  older game build.
- The minimap button and the addon list show the Talents-4Everyone icon again (1.0.3 was missing it).

## 1.0.2
- The level numbers and the glow on the talent window now show on top of the talents. In 1.0.0 and 1.0.1 they
  were hidden behind the talent buttons, so only a sliver of the next talent's badge showed.
- The level number now sits on each talent's top-left corner, so it no longer covers the game's own rank count.

## 1.0.1
- Talent data for the game patch of 4 November 2026 (build 1.60.1.70790), the same as wow-4e.com. No talents
  changed, so builds from 1.0.0 still read the same; without this update the export box warns that the data is
  from an older game build, and builds made on wow-4e.com today are called "made for a newer game version".

## 1.0.0
- Talent data updated for the game patch to build 1.60.1.70755, the same as wow-4e.com:
  - Rogue: trees reworked. New: Blood Splatter, Boot Knife, Composure, Coup de Grace, Death Mark, Efficient
    Strikes, Flash of Steel, Quick Getaway. Gone: Cutthroat, Improved Distract, Improved Eviscerate, Improved
    Sinister Strike, Murder, Quietus, Thousand Cuts.
  - Warrior: Improved Whirlwind and Reckless Swings replace Raging Blows.
  - Shaman: Call of Thunder and Lightning Mastery replace Lava Burst and Elemental Mastery.
  - Other classes: talent details and requirements updated.
- Rogue, Warrior and Shaman builds made before the patch import with a warning that their talents have moved:
  open them in the Build Calculator on wow-4e.com, fix them and import them again.
- The minimap button and the AddOns list show the new wow-4e.com crest.

## 0.1.1
- Talent data updated to game build 1.60.1.70753, the same as wow-4e.com: Paladin loses One-Handed Weapon
  Specialization, so Paladin builds made on the site now import with every talent in the right place, and a few
  Druid talent requirements in the planner match the game again.
- Import warns about an old game version only when that class's talents really moved since (as the site does), so
  most builds made before this update import without a warning.
- Import warns when a build was made for a newer game version than the addon knows: update the addon.

## 0.1.0
- Main window, opened with `/t4e` or `/talents4e`: your saved builds, with buttons for everything else.
- Import: paste a wow-4e.com build link or code, see what it holds, name it and save it (up to 20). Warns when the
  build is for another class, made for an older game version, or has no talent order.
- Follow a saved build on a character of its class; rename and delete builds.
- Talent order on the talent window: the level each planned talent's next rank is due, a tick on taken talents, a
  glow on the next talent to take, and the order list beside the window (taken, next, coming, and points that
  aren't in your build). Talented's earlier first level counts.
- Level-up reminder naming the next talent; click it to open your talents.
- Talent planner (New plan, Edit): click talents in order, one point per level up to your level, with the site's
  talent rules and its wording when a click is refused. Start from my talents, Place the rest, Clear. Save it as a
  build (or over the one being edited), or copy its wow-4e.com link.
- Settings page in the game's Settings panel: minimap button, level numbers, order list and reminder on or off;
  reset the reminder's position.
- Minimap button: click for your builds, right-click for settings, drag to move it.
- Export my character: class, body type, race, level, talents, Legacy perks and gear as a wow-4e.com Build
  Calculator link to copy.
- Check talents: what the game's talent APIs return, in a box to copy.
