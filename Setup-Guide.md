Sorry, Flaxen is not currently in the haxelib library! To install it from github:

```bash
haxelib git flaxen https://github.com/scriptorum/flaxen
```

It requires Haxe 3 and has dependencies on [OpenFL](http://www.openfl.org/documentation/getting-started/installing-openfl/), [HaxePunk](https://github.com/HaxePunk/HaxePunk) and [Ash-Haxe](https://github.com/nadako/Ash-HaXe). These depencies must be installed for Flaxen to compile. The last time I installed them I had to do the following magickery which may be out of date:

```bash
haxelib install openfl
haxelib run openfl setup
haxelib install HaxePunk
haxelib run HaxePunk setup
haxelib install ash
```