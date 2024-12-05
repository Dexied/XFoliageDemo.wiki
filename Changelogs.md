# **5.4.0**

**RUNTIME GENERATION ADDED, EXAMPLE: **

![image](https://github.com/user-attachments/assets/762149bc-f2a2-43d8-a9b6-045c63a948b2)


***

**For effects, you must now specify EffectsData:**

![image](https://github.com/user-attachments/assets/ba617492-0b86-4059-8202-0c73efa82a6f)

![image](https://github.com/user-attachments/assets/7034e314-0ff4-4714-8387-ad2ca5a0ace5)

![image](https://github.com/user-attachments/assets/e6e1a781-78ae-4193-908f-bac8d8db1d47)

***

**Now there are only two classes, XFoliageActor and XFoliageMiningActor!**

![image](https://github.com/user-attachments/assets/877f9b02-4f9d-4ac2-972a-7484e0089862)

* XFoliageActor - usually used for objects that can be picked up! For example for flowers, mushrooms, etc.!
* XFoliageMiningActor - is usually used for mined objects, such as trees or rocks!

Example how to check is it XFoliageActor or XFoliageMiningActor

![image](https://github.com/user-attachments/assets/13d5f53e-a9cb-49d4-aab7-f86967cc7e7d)

***

Instances no longer disappear automatically during ApplyInstanceDamage. You must manually hide or show the instance!
You can use ShowInstance/HideInstance to show/hide the instance only to the local player or Multicast_ShowInstance/Multicast_HideInstance to hide to all players! Multicast_ShowInstance/Multicast_HideInstance must be called on the server!

![image](https://github.com/user-attachments/assets/4d54914f-9d1d-4a91-be81-d05963301264)

