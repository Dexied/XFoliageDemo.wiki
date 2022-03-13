As you have noticed, there are many other settings. You can find out more about them all here!


All the settings look like this:

![image](https://user-images.githubusercontent.com/33525453/158076395-07e15424-9a8c-4ef4-b403-158313c30ddd.png)


> * [Button] **FixFoliage** - This is an optional button. It is needed to correct the position of instance if it was not executed automatically for some reason.
> * [Button] **RecreateFoliage** - After clicking this button, your foliage will be generated anew. 
> * [uint8] **MaxInstanceCount** - Specify the maximum number of instances to be generated after clicking RecreateFoliage.
> * [float] **MaxSpawnRadius** - Specify the maximum distance for generating instances.
> * [int32] **InitialSeed** - You can specify any number here. By changing it, you will get different positions of instances when generating foliage.
> * [float] **MinScale** - Minimum size of the instance during generation foliage.
> * [float] **MaxScale** - Maximum size of the instance during generation foliage.
> * [bool] **AlignToNormal** - If enabled, the instance will be rotated relative to the surface during generation foliage.
> * [bool] **RandomPitch** - If enabled, the rotation of the instance along the Pitch axis will be random. If "**AlignToNormal**" is enabled, this option will not work.
> * [bool] **RandomYaw** - If enabled, the rotation of the instance along the Yaw axis will be random. If "**AlignToNormal**" is enabled, this option will not work.
> * [bool] **RandomRoll** - If enabled, the rotation of the instance along the Roll axis will be random. If "**AlignToNormal**" is enabled, this option will not work.
> * [float] **StartCullDistance** - Specify the distance at which the cull distance will start.
> * [float] **EndCullDistance** - Specify the distance at which the cull distance will end.

![line](https://user-images.githubusercontent.com/33525453/158077071-aaa31077-7840-4d8c-a788-699cbb20b05e.png)

Category "Rules"

![image](https://user-images.githubusercontent.com/33525453/158077136-7c3c6542-d1ee-4378-ade6-062b36b45f47.png)

> * [Array] **FindPlaceObjectTypes** - Specify on which object channels the foliage will be generated after clicking RecreateFoliage.
> * [bool] **IgnoreLandscape** - If enabled, foliage will not be generated on the landscape.
> * [bool] **IgnoreStaticMesh** - If enabled, foliage will not be generated on the static mesh.
> * [bool] **IgnoreSkeletalMesh** - If enabled, foliage will not be generated on the skeletal mesh.

![line](https://user-images.githubusercontent.com/33525453/158077297-58d3780f-e1e3-4246-b991-7a9ead32c3f6.png)

Category "Rules"

![image](https://user-images.githubusercontent.com/33525453/158077302-6bef948a-ebb7-4650-aaa2-a14ae2af43c2.png)

> * [float] **BlockDetectRadius** - Radius in which to check for "**BlockRespawnActorClasses**" objects. If there are objects from the "**BlockRespawnActorClasses**" list in this radius, the foliage will not respawn in this place.
> * [float] **BlockRespawnActorClasses** - Specify which classes will block foliage respawn.

![line](https://user-images.githubusercontent.com/33525453/158077643-39594f0b-7ff3-4ba5-8acf-ea3017556927.png)

Category "Effects"

![image](https://user-images.githubusercontent.com/33525453/158077652-03962caf-228c-4083-9cfb-6fbd291a08b0.png)

> * [bool] **EnableEffects** - If enabled, the selected effects will automatically spawn at the location of the instance when it appears or disappears! 
> * [float] **FXSystemScaleMultiplier** - Effects size multiplier.
> * [FXSystemAsset] **ShowFXSystemAsset** - Select the effect that will be spawned during the appearance of the instance. (Niagara Support).
> * [SoundBase] **ShowSoundBase** - Specify the sound that will be played at the location of the instance when it appears.
> * [FXSystemAsset] **HideFXSystemAsset** - Select the effect that will spawn when the instance disappears. (Niagara Support).
> * [SoundBase] **HideSoundBase** - Specify the sound that will be played at the location of the instance when it disappears.

![line](https://user-images.githubusercontent.com/33525453/158077643-39594f0b-7ff3-4ba5-8acf-ea3017556927.png)

Category "Interface"

This category is optional because you can rewrite any of these interfaces. To do this, create a blueprint class from the "**XFoliageActor**". Alternatively, you can choose not to use this interface at all and use your interface instead or create your own functions or events

![image](https://user-images.githubusercontent.com/33525453/158077937-65f9702c-7815-4b47-8068-70d4df300b02.png)

> * [bool] **EnableDefaultXFoliageInteract** - If enabled, the object will disappear by default if it is interacted with via an interface (the "XFoliageInteract" function).
> * [bool] **EnableDefaultXFoliageDamage** - If enabled, the object will disappear by default if it takes damage with the interface (the "XFoliageDamage" function). If you use "**XFoliageMiningActor**" instead of "**XFoliageActor**", the foliage will disappear only if the health of the instance is less than or equal to 0.
> * [Text] **DefaultXFoliageName** - Specify the default name you get if you call "GetXFoliageName".


![line](https://user-images.githubusercontent.com/33525453/158077643-39594f0b-7ff3-4ba5-8acf-ea3017556927.png)

Category "Instances"

![image](https://user-images.githubusercontent.com/33525453/158078336-a9da17bf-a8e2-484b-8c20-57f4c1fc5c10.png)

> * [Array] **FoliageInstancesTransforms** - This is where the generated instances positions are stored. The array must contain no more than 255 elements. If you want to add a new instance to your "**XFoliageActor**", simply add a new value to this array!

