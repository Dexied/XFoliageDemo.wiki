Welcome to the XFoliageDemo wiki!

![line](https://user-images.githubusercontent.com/33525453/158078441-46de09e3-d649-4bcd-ad3d-21fc7679c2e0.png)

There are 3 types of XFoliage in total:
1. **XFoliageActor** - This is a basic class of foliage, usually used for foliage that has no health and can only be picked up (For example, for flowers, mushrooms, berries, branches). 
2. **XFoliageMiningActor** - This is a child class that is created from the "**XFoliageActor**". This class has health, which will allow you to make the mined foliage! You can write your own health system by creating a child blueprint from the "**XFoliageActor**". But usually you don't need to do that, since the "**XFoliageMiningActor**" is done well. :)
3. **XFoliageManager** - This is the base class that is responsible for the automatic respawn of foliage.

