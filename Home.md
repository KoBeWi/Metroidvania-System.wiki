<img src="Media/Icon.png" width="64" height="64"> wiki

The purpose of this wiki is to provide comprehensive guide on how to use Metroidvania System addon for Godot Engine. For more information about the addon itself, see the [README](https://github.com/KoBeWi/Metroidvania-System#readme).

**This wiki is under construction. I'll update README once it's finished.**

## Getting started

MetSys is an addon and you install it normally - by copying the `addons/MetroidvaniaSystem` folder from this repository to the `addons/` directory in your project (create it if it doesn't exists). Once you copy the folder, go to `Project -> Project Settings -> Plugins` and tick the checkbox next to MetSys. Note that when the plugin is enabled for the first time, the editor will restart to properly setup the singleton. Once the plugin is activated, you will see MetSys button at the top of the Godot editor, next to 2D/3D views.

![](Media/IntroductionButton.png)

### Terminology

This section explains the terminology used on this wiki and in the addon itself.
- Cell: The smallest unit of the game's world, represented by a square or rectangle on the game's map.
- Map: All of the placed cells, composing the game's world.
- Coords: Position of a Cell on the map, expressed as Vector3i(x, y, layer). In some cases the layer is omitted.
- Border: Edge of a cell. There are 2 types of borders:
	- Wall: Solid border with no holes.
	- Passage: A border with hole or another feature that signifies passage (e.g. a door).
- Corner: Connecting point of 2 or more non-parallel borders.
- Room: A collection of multiple cells enclosed by borders on every side. In game they are tied to a scene.
- Mapped Cell: An unvisited cell. Usually discovered via a mapping item and appears grayed-out.
- Explored Cell: A cell visited by the player that appears normally.
- Discovered Cell: A cell either mapped or explored.

## Guides

[[Quick Start|Quick-Start]]

### Editor Guide

- [[Map Editor|Map-Editor]]

- [[Map Viewer|Map-Viewer]]

- [[Manage|Manage]]

- [[Godot editor integration|Godot-editor-integration]]

#### Runtime Guide
#### System Template
#### Map Theme
#### Sample Project