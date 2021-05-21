# PROGRAMMERS
## Engine Tests
* Test all engine settings that your branch includes. Test them in combination also. I.E: ComponentTransform should be tested with (Transform, Rotation, Scale, then rotate and modify the transform, scale and rotate, etc).
* Test if your functionality is affected by GameObject hierarchy. (Move a parent, change the property on a child, etc).
* Always check if serialization is complete.
* If editing Filesystems: 
  * Test importing/reimporting/saving the assets
  * Removing library
## Gameplay Tests
* Control any uninitialized members and other nullptrs.
* When testing in GAME, use a scene with all other scripts included (Level1?) and check for wrong interactions
* Test as a Release -> For this use the Package script that generates the .exe with the game (copy the assets folder into the Package generated folder)
## General Tests
* Fix all Warnings that appear in your branch. If it is impossible, ask to add that warning to the ignore list with the leads.
* Fix all Leaks.
* Create a scene and test the functionality in GAME. The scene loaded on execution is declared in ModuleScene (ln.97). Include any necessary Elements in the scene to see all the different new properties of your branch.
* Include this scene or a prefab in the Pull Request.

# ARTISTS
* Test the assets in the engine and check its correct visualization.
* Test engine performance when importing that asset, or multiple instances of it.
