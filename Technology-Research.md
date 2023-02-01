# What is my end-goal?

## Cross-platform

I want to make a game which utilises some of the opportunities that Unity provides.
One of them is cross-platform. Within Unity it is possible to develop a game on multiple devices at the same time. This is very interesting and something I want to include in this project

## Unique game-mechanic

I don't want it to be another 2D-platformer. That's why I want to have a unique game-mechanic. Preferably something that Unity is good at. I want to use my chosen technology's (Unity) advantages as much as possible.

## Experiments

I prefer experimenting and perfecting one level. This way I can really focus on a unique experience and unique mechanics. When I have some time left, I do want to expand the game into multiple levels.

## Stylising the game

I love when games have a unique and recognisable style. This is something I want to experiment with as well. Unity has a lot of different shading options and ways to stylise your game. I want to learn these methods and use them effectively 


# Research

## Cross-platform

I want my game to work on a laptop/desktop and mobile. I use an iPhone so I have to find a way to test this without a developer account.

[Source cross-platform](https://betterprogramming.pub/test-your-unity-game-on-an-ios-device-without-a-developer-account-ac256fb00a1)

The above article explains how to do that.


Controls are obviously different on mobile and desktop.
To fix this problem I used this forum post as a source.

[Forum Post](https://answers.unity.com/questions/972368/create-only-script-to-control-my-2d-person-in-pc-a.html)

In this forum post they use conditional compilation. Which is a way of writing your script. The code it uses changes based on the build settings. It uses the desktop controls when the build is for desktop and vice versa. 

I tested this with basic movement controls and made it work with a little demo.


## Unique Mechanic

As said, the game needed some original idea. A mechanic that stands out from other games. The basic idea of playing with color is nice but I need to find a way to make this more interactive? 

I found an article with 5 tips on how to come up with such a mechanic.

[Article](https://www.masterclass.com/articles/will-wrights-tips-for-writing-game-mechanics)

1. Work backwards.

I will go more in depth on what I think is the most helpful tip.
Think of the feeling and experience you want the player to have. Work backwards trying to find a mechanic that might reach that goal.

I want my game to become harder the further you progress. I wanted to do this by adding color along the way which limits the possibilities of the player as the player is not able to touch color. This is unique but requires no interaction from the player. I could implement a puzzle-like style to overcome the colors. Pushing things on top of color? Painting them black and white again (limited?).

It's also a possibility to change the concept a little bit. What if instead of unlocking 'a' color, you unlock 'one' color. This color can than change during the game. For example, you have unlocked one color. In the next level one color will be shown but it is possible for the player to change which color is being shown. Later in the game when you unlock two colors, you can switch between which two colors are shown. This way it gives the player more control about the level and creates countless possibilities for puzzles.

Another possibility is to play with brightness of the screen. When the screen brightness is turned down or even off, colors go away, as your screen turns towards black. This way the player can touch certain objects as they aren't color at that moment.

Another possibility is the concept of "acquiring" colors. When the player unlocks the color blue, the next level will have some blue elements, like water. Once this level is completed, the player is still not able to touch those colors but he can use them. For example. He can use a blue beam to put out fires, grow trees, etc.

I like this second idea a lot. So I decided to research the possibilities. 

[Forum post](https://stackoverflow.com/questions/596216/formula-to-determine-perceived-brightness-of-rgb-color)

unfortunately it is not possible to acces brightness changes from the hardware. I won't be able to implement this in my game.

I also liked the last idea  lot. "Acquiring" colors and using them in puzzles later.

It was advised that I focused more on the idea of changing the brightness and playing with different blending modes. So I came up with multiple ideas to implement these.

[Youtube video](https://www.youtube.com/watch?v=XiJ-kb-NvV4)

This video shows how it is possible to change in-game brightness using Post Processing from the package manager. I will implement this in my current project.

After deleting my current Unity editor and installing a newer version, I discovered a lot of problems. I wasn't able to open any of my projects or even create a new one. 

The package manager couldn't be located. So I decided to troubleshoot myself. Turns out that in order to update a project to the new editor version, Unity has to make a new package manager and add stuff to the libraries. Apple has a good file protection system which prevented this from working. Turns out my firewall was blocking a lot of this installation, turning it off fixed the problem. I also completely deleted Unity Hub, Unity and all the libraries. I wanted to reinstall everything from scratch in the newest version. This way I could be sure that I wouldn't encounter any more problems.

This is also the point where I decided to start over. You can find my further research under "Research 2"

## Not touching colors

A big mechanic in the game is that the player is unable to touch colors. I made a demo in which I checked which block the player was touching and the color of this block. If the color wasn't black, the player dies and gets teleported to the last checkpoint.

This doesn't work when I want to use tilemapping. As tilemapping uses spritesheets and there isn't a color component to check. I had to find another way. One of the ways I found was to check which tile the player is touching and get an 'average' color of the pixels inside that tile. If the tile is black then the average color would return (0.001, 0.001, 0.001). So I made a script that if the average color r,g or b is higher than 0.001, the player dies, as it isn't black. 

I used OnCollisionStay as this keeps checking the squares. I lose a bit of performance doing this but it is worth it as it checks the collisions all the time and gives more accurate feedback.

I use this in my second concept as well. See Research 2

## Stylising the game

First of all I researched different ways to create a level and stumbled upon Tilemapping. A way to use spritesheets to design levels. You take elements from the spritesheets in the Tile palette and add them to the grid. This is a quick way to design levels.

I made a spritesheet with basic building blocks and made a simple level design. Also adding obstacles like water which I used to test the touching color part.

After putting some work in I got this look.

<img width="1680" alt="One" src="https://user-images.githubusercontent.com/71765753/214864158-e903b6cf-dd4a-41ac-ac0d-73014aad7634.png">



# Research 2

**This is where I decided to start over as I was stuck and nothing was working.**

I decided to start over, kinda. The reasons for this are available in my blog.


I needed to put this project on github as well, something I didn't think of before. I used the following tutorial to do that.

[Github Unity tutorial](https://unityatscale.com/unity-version-control-guide/how-to-setup-unity-project-on-github/)

## New idea

The new idea is way more 'simple' to explain. I liked the idea of not being able to touch colors, so that is something I want to keep. The blending modes and the manipulation of the environment still is a great idea, I want to incorporate this as well.

I won't be focusing on the story or solving puzzles. I will focus more on the learning curve of the game and the cool combinations. The game's flow is similar to that of "Geometry Dash". The player moves automatically at a constant speed which increases over time. The player can jump to avoid obstacles or prevent falling down. The basic idea is to make it to the end of the level.

This in itself would be pretty boring and not much of a challenge to develop. That's where the environment manipulation comes in.

By using different filters, the player can avoid certain objects as well. 

The player can't touch color, but he/she can make the screen black, technically, the player is not touching colors and will survive going over them as long as the screen is black. Don't forget to turn it back on before you miss the next obstacle of course.

The player can't touch te spikes, but he/she can make the screen blurry, technically, the spikes aren't 'sharp' anymore because of the blurry screen, so now the player can touch them and jump on top of them.

The player will also be able to slow down time sometimes, this could make it easier to complete certain parts in the level. This obviously has a cool down.

It won't be easy to finish everything immediately. I like the concept of 'learning' a level, using muscle-memory to remember certain key combinations and to finish the level.

The game will consist of a tutorial and 3 levels, each level will be harder than the previous one. 


## Cross platform

The cross-platforming part doesn't change. I can use the same tactics and research from my previous concept.

### WebGL

[WebGL upload](https://learn.unity.com/tutorial/how-to-publish-for-webgl#)

I followed this tutorial to publish my game using WebGL. I decided on Simmer.io because this let's me embed the game in my portfolio later.


## Filters

I wanted to research this part well. As in my previous project this is where everything fell apart and I have my own research to blame.

I researched different ways to add effects to the camera. One of the most common ways was making use of the Post Processing package. The same one I wanted to use previously. This didn't work previously because of the older version. So I wanted to make sure that I didn't forget something this time.

[Post Processing Package](https://medium.com/geekculture/getting-started-with-post-processing-in-unity-67e7dfb4cab8)

After some more research I found out that the Universal Render Pipeline (URP) had a built-in post processing v2. Which meant I wouldn't need to install any packages anymore. This seemed promising.

[Post Processing in Universal Render Pipeline](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/integration-with-post-processing.html)

I decided to have a look into the Universal Render Pipeline (URP). This is their own description:

_The Universal Render Pipeline (URP) is a prebuilt Scriptable Render Pipeline, made by Unity. URP provides artist-friendly workflows that let you quickly and easily create optimized graphics across a range of platforms, from mobile to high-end consoles and PCs._

This proves that it works cross-platform and that it is artist friendly. It allows the artist to easily adjust colors and lightning. Just what we needed!

[Universal Render Pipeline (URP)](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@15.0/manual/index.html)

**Filter implementation**

By adding the volume component to the main camera I'm able to manipulate the end-result. I started by creating a script that turns the exposure to -10 when the player presses 'E' and turn it back to normal when it's pressed again.

I had some struggles to implement the blur feature. There was no blur feature inside of the Volume component. None of the effects seemed to do it. 

[Depth of field](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.1/manual/post-processing-depth-of-field.html)

After some more researched I discovered that I needed the Depth Of Field effect. This effect let's you change all types of stuff which a real camera has. This had a mode 'Gaussian' which is Gaussian blur. Exactly what I needed.

By adding this effect I was able to make the blurriness-effect toggle when the player presses 'R'.

My first two filters worked perfectly!


## Fail/Death

The player has multiple ways to die and restart the level.

1. Touching color

2. Touching spikes

3. Falling down a whole

4. ?


The first one, not touching color. I implemented the same technique that I used in my previous project. Whenever the player is touching something which is not black, the level starts over. 
Unless the screen is black by pressing E, than the player will just go over them instead of dying.

The second one, not touching spikes. I used tags for this one. Every spike element has the tag "Spike". OnCollision I test if the item the player has collided with has that tag. If it does, the level starts over.
Unless the screen is blurred by pressing R, than the player is able to stand on top or against the spikes. When the screen is blurred they can use the spikes as blocks to jump on.

The last one, falling down. I solved this one fairly simple. As soon as the players y position is less than a certain treshold, the level resets. There is no filter which can save you from falling down. You will always have to jump.


## Jumping

The player only has one 'movement' control, jumping. This is very easy to implement. On mobile I chose for a simple tap on the screen, on desktop I chose the spacebar.

This works perfectly, however, the player should not be able to jump when he/she is already in the air. So I decided to research how to prevent that.

I found 3 major ways:

1. [Raycasting](https://answers.unity.com/questions/563361/using-raycast-to-determine-if-player-is-grounded.html)

One option is to use raycasting. Raycasting is sending a 'line' from a point into a certain direction with a certain length. If the line hits a collider, in this case the ground, it will return true. So we can set our isGrounded to whatever the raycast returns. This is a valid option but seemed a bit overkill for my game.

2. Tags

Another option is to check the tag of the object the player is colliding with. If the player is colliding with something, you check the tag, if the tag is "ground", the player is grounded. This seemed like a better option but still to much work. I would have to manually give tags to everything I consider as ground.


3. [OnCollisionStay & OnCollisionExit](https://forum.unity.com/threads/detect-jump-only-if-isgrounded-true.472144/)

After researching even further I stumbled upon this thread. In this thread there is an answer suggesting I could use CollisionEnter and CollisionExit. When the players enters a collision, it is most likely touching the ground. So isGrounded = true. I already have my collisions and colliders set up for my game, so this would be the most efficient way to tackle this problem.

I will be using OnCollisionStay instead of Enter as this fits the rest of my project more. As long as the player is colliding with something the isGrounded value will return true. As soon as the player is not colliding (OnCollisionExit) the isGrounded will return false.

Now all that was left to do was check the isGrounded before allowing the player to jump.


## Particle Effects / Death Animation

I wanted to incorporate something I hadn't used before, particle effects.

[Unity Docs Particle Effect](https://docs.unity3d.com/Manual/ParticleSystems.html)

I knew this would be a challenge but worth the while, because it does add a lot of character to a game. I decided to experiment making a "Death Animation" for my player, the cube. When the player dies I wanted it to look like the cube got destroyed into little pieces. This would give the player feedback that he/she has died and will obviously look cool.

I started to play around using the Particle Effect but didn't get the result I wanted. I tweaked some of the properties and when the player dies I let those particles "Play" at the position of the player when dead. But the particles were a constant stream of meshes coming out of that position. I wanted it to be a fixed amount of particles that fell down. 

[Particle Bursts](https://docs.unity3d.com/ScriptReference/ParticleSystem.Burst.html)

That's when I stumbled upon Particle Bursts. This would allow me to create a burst, with a fixed or random number of particles, that emits them all at the same time. Instead of the constant stream of particles I had previously. This worked very well. 

I wanted it to feel and look natural, the particles shouldn't be too bouncy, not too fast, not too slow. So I sat down and played with the different settings and properties until it looked good to me.

Now, when the player dies, the sprite renderer gets disabled, hiding the player. It emits the particle burst, giving the illusion that the cube broke down in to little pieces. After 2 seconds, allowing for the player to see the particle effect, the current scene gets reload and the player can try again.

I chose for this instead of a restart button as it fits the project. I want the player to learn the levels and create muscle-memory. By restarting the level by itself, it provides a fast-paced play experience that fits my game.


## Slowing down time 

As said before I want to allow the player to manipulate time as well. I want to add a mechanic which slows down time for a certain amount of time.

I did this by using the Time.timeScale from Unity.

[Time.timeScale](https://docs.unity3d.com/ScriptReference/Time-timeScale.html)

By changing this value we can change how fast time passes by, with 1.0 being the normal time scale. To make the game go slower I change this value to 0.5 at the moment. Which is twice slower than the normal time. 

I added this to the "T"-key. Every time the player presses T, the time will slow down for x amount of seconds. 

I don't want the player to abuse this mechanic, so I decided to have a cooldown feature. The player will only be able to use the mechanic once every x seconds. I did this by adding a boolean called coolDown. When the coolDown is false, the player is able to slow down time. After that the cooldown is set to true, making sure the player can't press it again. I use an invoke to put the boolean value back to false after x amount of time.

At the moment the player is unaware of this cooldown. So I needed to add a visual representation for it.

[Tutorial loading bar](https://www.youtube.com/watch?v=UCAo-uyb94c)

I used this loading bar tutorial as a base for this visual cooldown. I adjusted the code and implemented it into my project. It starts with the slider filled, no cooldown. When the player uses the slow down mechanic, the slider is set back to zero and starts filling up again. When the slider is full, the cooldown is set to false.

[Styling of slider](https://www.youtube.com/watch?v=djpQVauAeDQ)

I used this tutorial to style my slider.


## SFX & Music

Every game needs sound, it adds a lot to the experience and otherwise it would feel akward. So I decided to add a different track to every level and add sound effects to jumping and dying.

[Unity Audio](https://docs.unity3d.com/ScriptReference/AudioSource.html)

Adding sounds in Unity is fairly easy. Adding an AudioSource to your scene. For the background music you can choose to play on awake and make it loop. 

In regard to the SFX, it's pretty simple as well. The AudioSources are easily accessible via script, all I had to do was to add "SoundX.Play()" in the jump and die functions.


## Mobile build kept failing

After adding all these improvements, I wanted to test them out on my IOS/Mobile build. Unfortunately this didn't go as expected. I kept getting this error.

`Exception: Unity.IL2CPP.Building.BuilderFailedException: Build failed with 0 successful nodes and 0 failed ones
Error: Internal build system error. Backend exited with code 2.`

This was confusing to me at first. I had some untracked meta files for one of my packages. I decided to delete this package, post processing v2, as I used the build-in version from the URP (Universal Render Pipeline). This fixed the meta files issue but still threw the previous error.

[Solution thread](https://issuetracker.unity3d.com/issues/il2cpp-ios-build-fails-when-building-on-a-different-machine-slash-user-due-to-il2cppbuildcache-caching)

After researching the problem, I found the solution. Deleting the Il2cppBuildCache folder in Library directory in the Unity project worked for me. After doing that I built the application and was able to open it.

## Mobile controls

Adding mobile controls is obviously necessary. As there are no E, R or T keys on touchscreen. Preferably we would use the devices capabilities, being touch screen and gestures, to it's advantages.

I started by checking the best and most used practise to check which functions to use depending on the build. If it's a mobile build it should use the mobile controls and vice versa.

`        if (Application.platform == RuntimePlatform.Android || Application.platform == RuntimePlatform.IPhonePlayer)
        {
            //Code for mobile here
        }
`

This is what I found being a way of achieving this. The if-statement checks if it's mobile and uses the corresponding controls. If it's not, it uses the other available controls which is PC.

[Application.platform](https://docs.unity3d.com/ScriptReference/Application-platform.html)

However there is an other option that is worth looking at.

[Conditional Compilation](https://docs.unity3d.com/Manual/PlatformDependentCompilation.html)

Unity’s support for the C# language includes the use of directives, which allow you to selectively include or exclude code from compilation, based on whether certain scripting symbols are defined or not defined.

This is a better solution because this only compiles the code necessary, which Application.platform doesn't do. This protects the code from throwing errors in code that is not even needed on that platform.

[Application.platform vs Conditional](https://answers.unity.com/questions/286810/applicationplatform-vs-if-.html)

[Recommended way](https://answers.unity.com/questions/238667/detect-if-running-on-mobile-vs-desktop.html)

This would look like this in my code: 

`#if UNITY_EDITOR || UNITY_STANDALONE || UNITY_WEBPLAYER

//Code for desktop

#elif UNITY_IOS || UNITY_ANDROID
         
//Code for mobile
         
#endif`

Creating the jumping for mobile was fairly easy. As the player moves by itself I decided to detect any touch as a jump, so the player can touch anywhere on the screen to touch, also eliminating the problem of left-handed vs right-handed people.

I just check if the TouchCount, which tracks how much fingers are touching the screen, is more than one. If so, and the player isGrounded, the player is allowed to jump!