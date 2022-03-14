In order to have your vegetation automatically respawn, you need to add "**XFoliageManager**" to the level. You can add as many of these objects per level as you like. Usually they are added for a specific group of foliage. For example, you can create a small area with foliage and add a separate **XFoliageManager** for it

![line](https://user-images.githubusercontent.com/33525453/158242629-69ab28df-d3a4-42e9-a0b5-f4907a3efc3f.png)

So, find "**XFoliageManager**" in the "**PlaceActors**" panel. Afterwards, drag and drop "**XFoliageManager**" to the level.

![1s](https://user-images.githubusercontent.com/33525453/158243070-41e0dfa5-d2d5-4e48-82eb-78d307fff9c7.png)

![line](https://user-images.githubusercontent.com/33525453/158243108-775688bd-d039-46c2-a0eb-bf7630dbaf83.png)

You can now see the settings in the "Detailts" panel.

![2ss](https://user-images.githubusercontent.com/33525453/158243363-13f90764-fd69-494d-8b30-a7fc7f59bb02.png)

![line](https://user-images.githubusercontent.com/33525453/158243510-d7cab14a-f930-4721-b8ff-1ca0c5f8b73a.png)

Now let's take a closer look at the respawn settings!

![image](https://user-images.githubusercontent.com/33525453/158243534-1d924d88-e80d-418d-a3fa-b847dcc010bd.png)

> * [float] **RespawnInterval** - This is the time after which the respawn will be triggered (in seconds). It is desirable to specify different times for different "**XFoliageManager**". This value is usually greater than 100.
> * [array] **FoliageActors** - Specify here which "**XFoliageActor**" will automatically respawn.
> * [uint8] **PerFoliageRespawnCount** - Specify the maximum amount that can be respawned for one "**XFoliageActor**".
> * [uint8] **MaxRespawnCount** - Specify the maximum amount that can be respawned for all "**XFoliageActors**". Respawn will automatically stop if the amount of respawned foliage exceeds this number. By adjusting the "**PerFoliageRespawnCount**" and "**MaxRespawnCount**" values, you will get the best performance when respawning foliage.

