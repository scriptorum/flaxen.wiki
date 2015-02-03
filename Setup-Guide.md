If you're installing Flaxen completely from scratch you should first download and install the latest version of [Haxe](http://haxe.org). This will set up the `haxelib` command, which you can use to install third party packages. Then you can install Flaxen by typing:

```bash
haxelib install flaxen
```

This should install Flaxen and all of its dependencies. It will install [Ash-Haxe](https://github.com/nadako/Ash-HaXe) and [HaxePunk](https://github.com/HaxePunk/HaxePunk) if they're not already installed. HaxePunk is further dependent on [OpenFL](http://www.openfl.org/documentation/setup/) and [Lime](https://github.com/openfl/lime). 

If you have not set up HaxePunk before, run its setup script which will also create the `lime` command for you.

```bash
haxelib run HaxePunk setup
```

Once done, you should also run `lime setup` on each platform you intend to target. This will install the necessary SDKs and compilers to build those targets. For example:

```bash
lime setup windows
lime setup linux
lime setup android
```

**Testing the installation**  
If everything installed correctly, you should be able to run the Flaxen demos. These commands run the WobbleDemo in Flash, but you can change *flash* to  *windows*, *mac*, or whichever platform you'd like to target. To access the demos, you can either clone flaxen into a local folder...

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