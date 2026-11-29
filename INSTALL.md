## About install guide
Here is described how to add the blobulator code to your mod using two Source engines as examples (Alien Swarm and SDK 2013).

## Basic actions
Clone this repository and move all files from the "Source 2013 SDK" directory into your codebase if you are using Source SDK 2013 (or from "Alien Swarm SDK" if you are using Alien Swarm). Next, follow the steps from the "codebase specific changes" section.

## Codebase specific changes
Here are presented the changes relating to specific codebases; I will cover here the official Source SDK 2013 (TF2 branch) and my own unofficial [Alien Swarm SDK](https://github.com/dreadcraftteam/Swarm-SDK).

**Source SDK 2013:**
1. After completing the steps from the "Basic actions" section, go to the `src/vpc_scripts` directory and open `projects.vgc`. At the end of this file, add this:
```
$Project "blobulator"
{
	"blobulator\blobulator.vpc"
}
```
2. After that, in the same directory, open the `groups.vgc` file and at the end of `$Group "everything"` add this: 
```
"blobulator"
```
3. Now save the changes and create the .sln file via `createallprojects.bat`
4. Well done!

**Alien Swarm SDK:**
1. After completing the steps from the "Basic actions" section, go to the `src/vpc_scripts` directory and open `projects.vgc`. At the end of this file, add this:
```
$Project "blobulator"
{
	"blobulator\blobulator.vpc"
}
```
2. After that, in the same directory, open the `groups.vgc` file and at the end of `$Group "everything"` add this: 
```
"blobulator"
```
3. Now save the changes and create the .sln file via `everything.bat`
4. Awesome!

## NOTES
This repository contains only the library with the blobulator code and the basic implementation of this technology via c_surfacerender.cpp!