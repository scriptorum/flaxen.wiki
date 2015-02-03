Sorry, Flaxen is not currently in the haxelib library! To install it from github:

```bash
haxelib git flaxen https://github.com/scriptorum/flaxen
```

It requires Haxe 3 and has dependencies on [OpenFL](http://www.openfl.org/documentation/getting-started/installing-openfl/), [HaxePunk](https://github.com/HaxePunk/HaxePunk) and [Ash-Haxe](https://github.com/nadako/Ash-HaXe). These depencies must be installed for Flaxen to compile. The last time I installed them I had to do the following magickery which may be out of date:

```bash
#Install openfl
haxelib install openfl
haxelib run openfl setup

# Install HaxePunk
haxelib install HaxePunk
haxelib run HaxePunk setup

#Install Ash
haxelib install ash

# Some targets require additional set up
lime setup windows
lime setup linux
lime setup android
```

**Testing the installation**  
If everything installed correctly, you should be able to run the Flaxen demos. These commands run the WobbleDemo in Flash, but you can change *flash* to  *windows*, *mac*, or whichever platform you'd like to target. To access the demos, you can either clone flaxen into any folder...

```bash
cd ~/MyRepos
git clone https://github.com/scriptorum/flaxen
cd flaxen
lime test WobbleDemo.xml flash
```

Or sneak into the flaxen install inside the haxelib folder. You can use `haxelib config` to determine the location of your haxelib folder:

```bash
cd /usr/lib/haxe/lib/flaxen
lime test WobbleDemo.xml flash
```