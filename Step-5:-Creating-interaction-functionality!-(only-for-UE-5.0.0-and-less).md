"**`In UE-5.1.0 this interface was removed because most users can create their own interaction functionality using their own interfaces or functions.`**"

"**XFoliageActor**" includes by default the "**XFoliageInterface**" interface, with which you can interact with foliage.

![line](https://user-images.githubusercontent.com/33525453/158081452-bec16874-84e4-49f5-a4e0-e4b875dc6176.png)

To interact with foliage using the "**XFoliageInterface**" you need to call the "**XFoliageInteract**" function inside your character. Here's an example of how I used this function in a demo project. You can download the demo project to learn more!

![image](https://user-images.githubusercontent.com/33525453/158081498-6365d15f-603d-4cb1-8048-e43c5f6cf587.png)


![line](https://user-images.githubusercontent.com/33525453/158081452-bec16874-84e4-49f5-a4e0-e4b875dc6176.png)

If you want to damage foliage, you must call "**XFoliageDamage**". Here's an example of how I used this function in a demo project. You can download the demo project to learn more!

![image](https://user-images.githubusercontent.com/33525453/158081618-baaa6e85-01c5-4901-975d-e1c4940c06bc.png)

![line](https://user-images.githubusercontent.com/33525453/158081452-bec16874-84e4-49f5-a4e0-e4b875dc6176.png)

You don't have to use these functions and interface, you can create your own interface or your own functions inside the "**XFoliageActor**".

Here is an example of how you can modify or create your own functions. This snippet is taken from a demo project. Find "**BP_XFoliagePlantsActor**" and open it to see more!

![image](https://user-images.githubusercontent.com/33525453/158081705-6b53a309-d5cf-4def-8c86-0a2c5dce37dc.png)


![line](https://user-images.githubusercontent.com/33525453/158081452-bec16874-84e4-49f5-a4e0-e4b875dc6176.png)

You can also overwrite events that are triggered when foliage disappear or appear!

> * Event **OnShowInstance** - The event is triggered when foliage should appear! Be sure to call the Parent "OnShowInstance" function if you want foliage to appear. You can also write your own appearance of foliage if you want to improve the system (for example, to make it disappear or appear smoothly)! By default, "**WithEffects**" will be equal to "**EnableEffects**", which is in the "**XFoliageActor**" setting. You can also disable "**WithEffects**" when calling the Parent (OnShowInstance) function, in which case the effects will not appear if "**WithEffects = false**" and will appear if "**WithEffects = true**"!

> * Event **OnHideInstance** - This function is identical to "**OnShowInstance**", but is triggered when the foliage disappears!
![image](https://user-images.githubusercontent.com/33525453/158081797-f438a62c-31da-4c22-a7f3-d6e82bc1a32a.png)

![line](https://user-images.githubusercontent.com/33525453/158246187-b84d5562-d582-4a5b-83d0-cf522c35d138.png)

Here's a list of basic functions you can use to show or hide foliage. These functions already contain the network part, so they have to be called on the server side.

![image](https://user-images.githubusercontent.com/33525453/158246193-2dbe36ad-feb1-47f7-adb2-d77835c4a0bf.png)


