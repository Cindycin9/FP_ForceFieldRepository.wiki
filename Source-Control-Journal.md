**Welcome to the FP_ForceFieldRepository wiki!**

This project was made using Unreal Engine 5.6.
The goal of this project was to develop prototypes of the responsiveness in SFX shields. For each sprint, I want at least 1 prototype to showcase and gather feedback to iterate and improve my approach/prototype. 


* **Week 1**
_**Development research + resources**_

https://www.youtube.com/watch?v=8QI6WLbrFEY
https://www.youtube.com/watch?v=jsPI6nRn1_I

To start the development, I researched and gathered Youtube videos and previous sources I found for my case study about how force fields were implemented by games like Halo 3, (& Halo 4), Dune awakening and Overwatch. For the first prototype, I want to implement a shield with very basic effects and how efficiently I can adjust the maintenance of the effects.





* **Week 2**
_**Developing Prototype 1**_

Following the tutorial "Advanced Reactive Force Fields - with Niagara in UE5" by UnrealCG, I started the basic layout of the force field using a Sphere and applying a Material and Blueprint to it. For the texture of the force field I needed 4 main areas of each texture to give it that 'futuristic' look. 
An issue I came across was not having the matching textures as the tutorial. This threw me off for a while, until i fixed the 'placeholder' textures I added by importing the Engine content.





* **Week 3**
_**Finishing Prototype 1**_

Going off of last weeks development, I added a basic animation to showcase the Force field appearing and disappearing using a Timeline in the Force Field Blueprint. I like the option to have the Force Field have an indication of it activating and deactivating / If it isn't broken first. Finally doing the first SFX, I added a timeline for the 'Bounce' effect. Adjusting the duration and scale of the value, I attached the Bounce timeline to the Spawn System at Location node. Creating a Set Scalar Parameter Value On Materials I conjoined the Bounce Alpha to the Bounce timeline, enabling me to adjust the value of the Bounce. 
An issue I've now realized is I have no projectile in the scene to play test the actual force field. When creating the project, I accidentally made it third-person instead of first person (With the Variant shooter content). I tried troubleshooting by attempting to add a simple weapon into the project. However, I couldn't find any tutorials online on how to import a weapon into a third person project. My last resort was to create a new first person project with the Variant Shooter content turned on so I could manually shoot the force field. Therefore, I had to create a new repository and re-added the content. The bounce VFX seemed to be working, now I can continue with adding the Niagara system to finish the force field. 






* **Week 4 **
**_Presentation_**

Onto the main SFX of the Force Field, I added a Niagara system for the Impact effect and a Niagara system for the ground of the object. Each system needed to be adjusted to imitate the 'impact' effect. The basic force field was completed. 

The main issues I've faced were missing textures and the play testing of the prototype. Other than that, the force field was very applicable and easy to replicate. Although there are limitations with the force fields realism, like how there is no cracking effect, its on a timer instead of reacting to the projectiles, it was a nice introduction to the resources I've gathered. 

The feedback I got from my presentation was how far I could take the SFX. If I could make the Niagara system applicable with a Chaos destruction function, how realistic I could make the effects using free assets online. 

For future prototypes, I would like to experiment with the SFX of a breaking effect and a health system that will make the force field shatter once destroyed.





* **Week 5 **
_**Prototype 2 Resources + development**_

https://www.youtube.com/watch?v=kdltrn5ArbA
https://www.youtube.com/watch?v=EmvCTtYhHCg
https://www.youtube.com/watch?v=ThZPXbEtNsE

Despite the variety of Chaos Destruction tutorials + examples, none of them go into enough detail to make something advanced like a health related fracturing system i could implement into my game. I did look into creating a glass material that has adjustable values for the weight and thickness of the glass, I had alot of issues with the projectile I imported into the game which wasn't adjusting to the 'damage' I needed for the material to work. Therefore, I focused on adding the Health system instead. i wasn't too sure on where to start with this feature, there were no tutorials online that were useful. Since they all focused on Player health and pickups. 



* **Week 6 **
**_Prototype 2 Development + Finished_**



Going back to the project after a break, I looked more into how I could use the Fracturing Geometry Collections.

Looking at different VFX outcomes of projectile impact on the forcefield, I want to attempt to have a health system applied to the shield so it will fracture or break when health is 0. Before that, I tested out the Fracture feature of unreal. Selecting a new shpere and applying the ForceField Inst to it. Then, I apply a Uniform Fracture (Min and Max set to 80) and changed the mass to 100. ( So the destruction physics is aligned with the power of the Projectile) For the projectile to break the object, I needed to scale up the BP_ShooterProjectile sphere up from 0.5 to 1.5. ( The physics of the fracture is only applied to a certain amount of force )

Although I got it to work, It wasn't the look of the effect I wanted. For my next prototype, I'll look more into how to add the health system to the shattering of the Chaos Destruction.





* **Week 7 **
_**Prototype 3 Development**_



To imitate the sturdy glass effect, I experimented with AnchorField and MasterField so that the shattering is more sturdy on the sides on the force field. 

Although this prototype had worked, I couldn't see myself using it again in the finished prototype. Its not an efficient feature and wouldn't be applicable for moving object, since the force field would probably be an accessory to the player, or deployed as an object, which would be the end goal. 


* **Week 8 **
_**Prototype 4 Development **_

https://github.com/techarthub/impact-decals

For my final prototype, I wanted to experiment with the Decal texture. For the force field to have fracturing, as well as a health system and SFX effects at the same time, the decal texture is the best option. Adding three texture samples 






* **Week 9 **
_**Prototype 2-4 Finished + Presentation**_


