Welcome to the XFoliageDemo wiki!

![line](https://user-images.githubusercontent.com/33525453/158078441-46de09e3-d649-4bcd-ad3d-21fc7679c2e0.png)

There are 4 types of XFoliage in total:
1. **XFoliageActor** - This is a basic class of foliage, usually used for foliage that has no health, and contains only basic functions.
2. **XFoliageMiningActor** and **XFoliageBreakingActor** - There are child classes that is created from the "**XFoliageActor**". This class has health, which will allow you to make the mined or breaked foliage! You can write your own health system by creating a child blueprint from the "**XFoliageActor**". But usually you don't need to do that, since the "**XFoliageMiningActor**" and "**XFoliageBreakingActor** are done well. :)
3.  **XFoliagePickingActor** - This foliage contains no health, but replicates the visibility of instances. Usually used for vegetation that can be picked up (e.g. branches).
4. **XFoliageManager** - This is the base class that is responsible for the automatic respawn of foliage.

