# Terminator Unity

Terminator Unity is an attempt to create a Unity wrapper around the game Terminator: Future Shock, that will allow the
original game to run cleanly on modern systems, with many quality-of-life upgrades. It is based directly on the
extraordinary work done by the Daggerfall Unity team, who already achieved this for The Elder Scrolls: Daggerfall.

Daggerfall Unity is an open source engine port/uplift of Daggerfall to the Unity engine created by
[Daggerfall Workshop](http://www.dfworkshop.net).

## Hello, Lawyers!

Terminator Unity is a game mod (an engine port) and requires a legal copy of Terminator: Future Shock to run. This 
provides all necessary game assets such as textures, 3D models, and sound effects. **Terminator Unity does not 
distribute any copyrighted material.** Unlike Daggerfall, Future Shock was never made available as freeware, and 
because of its movie licensing it will likely never be released again, so users will have to source an original copy of
the game.

There's nothing I can do about this. Do not try to circumnavigate this restriction. Any issues or discussions created
asking for a copy of the game will be deleted and the user banned.

This mod has nothing to do with the owners of the Terminator intellectual property, or Future Shock specifically, and
doesn't pretend otherwise. Obviously I don't own the "Terminator" name, or anything like that, and the people that do
haven't endorsed me. I just love this game and I want to restore it for the people that own it.

## No LLMs!

This project will contribute no code produced via an LLM, and gives no permission to be used in the training data of
any AI project. Aside from the laundry list of reasons why mass AI adoption is terrible for coding, for FOSS and for
society (which should not require further elucidation here), I personally despise these projects. These products are
designed to turn us into idiot serfs, wholly reliant on machines owned and promoted by billionaire psychopaths.

I've spent my whole life watching the working class self-harm at the behest of the wealthy, but that doesn't mean I
have to be a willing participant. No AI. Any issues or code reviews opened that are found to be using AI will be 
immediately deleted and the contributor banned from the project.

It's a _Terminator_ game, for Connor's sake!

## Future What?

A sadly overlooked achievement in gaming, Terminator: Future Shock was released in 1995 by Bethesda Softworks. A truly
revolutionary game, it was the first mouse-look FPS game released (no, that wasn't Quake!). As well as creating the 
basic control scheme of all future first-person games, it also featured 3D free-roaming levels, 3D enemies,
the ability to enter and explore buildings around the map at will, and driving/flying vehicle sections. 

None of that may sound particularly impressive today, but when you consider that Future Shock came out only one year
after Doom II, and one year __before__ both Duke Nukem 3D and Quake, it's far more so.

It was also just a pretty damn good FPS, if you ask me. Future Shock was moody, atmospheric, lonely, occasionally 
terrifying and mostly faithful to the world created by the films. For myself, Future Shock was a formative experience, 
directly contributing to a lifelong love of gaming. Unfortunately it sits forgotten in the annals of the medium, with
no digital release (owing to its status as a movie-licensed game), system requirements too archaic for modern machines,
and visuals/AI that - let's be honest - hold up as well as a chocolate teapot. I hope to help resolve some of these
issues and make the game more accessible to modern audiences.

## What about SkyNET?

Future Shock got a standalone expansion pack, SkyNET, in 1996. If possible, I would like to support that release as
well, but for the initial work I will focus on Future Shock (while leaving space to accommodate SkyNET where possible). I've also got my claws on the Future Shock demo disc, which would be fun to add support for.

## Goals

The primary goals of the project are:

* Seamless gameplay on modern Windows and Linux systems (I do not have Mac to test)
* Improved native resolution
* Widescreen support
* Controller support, for heathens
* Improved enemy AI/pathfinding (the original's is pretty rubbish, let's be honest)
* Accessibility enhancements where appropriate
* Translation support
* Improved audio balancing, perhaps even a replacement SFX pack
* Integration with RetroAchievements or similar
* Autosave and mission-select functionality
* Some form of cloud save integration, if possible

There are also several prominent bugs I would like to patch:

* Enemy AI & animations are deactivated at a range slightly less than the draw distance, allowing them to be killed and
freeze mid-explosion.
* Some level edges have incorrectly placed invisible walls that allow the player to get permanently stuck.
* (If SkyNET is integrated) The "Twisted Ankle" bug, where sliding down even small slopes can result in massive health
loss when reaching the end.
* (If SkyNET is integrated) Game-breaking bug where a mission-critical human target cannot be killed if running Future 
Shock in SkyNET's enhanced mode.

## Progress

### Assets

Most file formats line up pretty well between the '95 and '96 versions of the engine, but there are some files in 
Future Shock that don't appear in Daggerfall, and other formats that have had minor changes made.

Formats in this list with a :white_check_mark: symbol are ones that I have successfully parsed out and documented
where appropriate.

* Archives :white_check_mark:
* Colour Translation
* Fonts :white_check_mark:
* Height Maps
* Images (Static) :white_check_mark:
* Images (Animated) :white_check_mark:
* Maps
* Models (Enemies)
* Models (Level)
* Music - Validated, not loaded in code
* Palettes :white_check_mark:
* Sounds :white_check_mark:
* Text :white_check_mark:
* Textures :white_check_mark:
* Video

### Unity Upgrade

After validating the main asset formats in Future Shock against those in Daggerfall, and cracking the game's text 
storage, I'm analysing DFU's runtime code and working on a Future shock equivalent in a different scene. However, due
to its age DFU is using a number of Unity tools that range from legacy to "no longer available". I am also not able
to re-use as much of the DFU code as I had hoped, partly due to the two games featuring very different mechanics,
and partly due to many in-game objects being tightly coupled to each other via singleton dependencies.

I'm reluctant to implement new code using legacy features that will need replacing anyway, and honestly I much prefer
some of the newer replacements for those features. UI Toolkit in particular is a problem, only being available within
the editor in Unity 2019. This leaves me considering a Unity upgrade for the project earlier than planned, or even
restarting in Unity 6, using the DFU code as a direct reference.

Update 2026-07-19: Updated to 2021 LTS without major issues, will pause here for now.

## Development Notes

Linked here are some development notes from my initial work on the project. These will be uplifted into a wiki in
future.

* [File Types](./Docs/FILETYPES.md) - The files in the `GAMEDATA` folder and their technical specs
(where they differ from Daggerfall)

## Installation (TBC)

Can't confirm how this will work yet, but I can confirm you'll need a copy of the original install disc.

## Requirements

Cloned from Daggerfall Unity, will re-assess later on in development.

### Minimum
* Operating system: Windows, Linux, MacOS
* Processor: Intel i3 (Skylake) equivalent
* Graphics: DirectX 11 capable with 1GB video memory and up-to-date drivers
* Memory: 2GB system RAM

### Recommended
* Operating system: Windows, Linux, MacOS
* Processor: Intel i5 (Skylake) equivalent
* Graphics: GTX 660 with 2GB video memory and up-to-date drivers
* Memory: 4GB system RAM
