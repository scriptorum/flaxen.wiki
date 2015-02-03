###Showing an Image
To put up a simple HaxePunk [Image](http://haxepunk.com/documentation/api/com/haxepunk/graphics/Image.html), you need to add Image and Position components to the entity. Here's one, which is centered on the screen:

```haxe
var e:Entity = newEntity()
	.add(new Image("art/flaxen.png"))
	.add(Position.center())
	.add(Offset.center());
```

An image is normally placed with the upper-left corner matching the position. In this case, the entity is given a center offset, which the RenderingSystem takes into account when drawing the Image. Offset is an optional component.

To show part of an image, say a sprite on a sprite sheet, you could add a [clipping region](http://haxepunk.com/documentation/api/com/haxepunk/graphics/Image.html#new) to the image:

```haxe
var image = new Image("art/flaxen.png", new Rectangle(0,0,50,50));
e.add(image);
```

Or you could define an ImageGrid and specify a Tile. An ImageGrid represents the size of an individual tile in pixels. The number of tiles across and down are calculated at run-time based on the image dimensions. The Tile tells us which tile to use, with 0 the tile in the upper left, 1 the next tile to the right, and so on.

Yes, ImageGrid should really be called TileSize or something. Don't you think I know it's poorly named? I'm the one who named it! Hmph! Uh ... where was I? Oh yes:

```haxe
var e:Entity = newEntity()
	.add(new Image("art/tiles.png"))
	.add(Position.center())
	.add(Offset.center())
	.add(new ImageGrid(50, 50))
	.add(new Tile(0));
```

###Showing a Grid of Images

Under the hood, we use a HaxePunk [Tilemap](http://haxepunk.com/documentation/api/com/haxepunk/graphics/Tilemap.html) to show a rectangular grid with each tile containing an image. This usage requires Image, Position, ImageGrid, and Grid components. *Don't get me started on ImageGrid again.* 

Grid is a general purpose 2D array of Ints that corresponds to the tile numbers you want to show at any given tile position. For example, if you have four tiles in tiles.png and want to show a 3x3 grid of tiles, this might very well do that:

```haxe
var e:Entity = newEntity()
	.add(new Image("art/tiles.png"))
	.add(Position.topLeft());
	.add(new ImageGrid(50, 50));
var grid = new Grid(3, 3);
grid.load("1,3,1;2,0,2;1,3,1");
e.add(grid);
```

Such high confidence.

###Playing an Animation

A HaxePunk [Spritemap](http://haxepunk.com/documentation/api/com/haxepunk/graphics/Spritemap.html) will be created if you put together an entity with Image, Position, ImageGrid, and Animation components.

Animations can be looped. In this instance, the animation plays forwards and backwards. After the animation completes, the the entity holding it is removed from Ash.

```haxe
var anim = new Animation("2,4-7,9", 30, LoopType.Both);
anim.destroyEntity = true; // when animation completes
var e:Entity = new Entity()
	.add(new Image("art/anim.png"))
	.add(Position.zero())
	.add(new ImageGrid(50, 50));
	.add(anim);
```

###Repeating an Image Over the Screen

In HaxePunk this is a [Backdrop](http://haxepunk.com/documentation/api/com/haxepunk/graphics/Backdrop.html) object that covers the whole screen, tiling the same image. It requires Image and Repeating components. Since Repeating has no data, it is defined as a static singleton component.

```haxe
var e:Entity = newEntity()
	.add(new Image("art/tiles.png"))
	.add(Repeating.instance);
```


###Adding Text

For TrueType [Text](http://haxepunk.com/documentation/api/com/haxepunk/graphics/Text.html), you need Position and Text components. By default, it will use the [default HaxePunk font](http://haxepunk.com/documentation/api/com/haxepunk/HXP.html#defaultFont).

```haxe
var textEntity:Entity = newEntity()
	.add(new Position(10,10))
	.add(new Text("I have something to say"));
```

This could be styled using a TextStyle object. Style options include word wrapping, justification, an optional drop shadow, etc.

```haxe
var style = TextStyle.createTTF(0xFFFF00, 40, "myfont.ttf", Center);
textEntity.add(style);
```

Flaxen has its own bitmapped text. This requires an additional Image component, and can also be styled with a TextStyle:

```haxe
var e:Entity = new Entity()
	.add(new Image("art/myfont.png"))
	.add(Size.screen().scale(.8)) // resize to 80% of screen size for no good reason
	.add(Position.center())
	.add(new Text("I have nothing to say"))
	.add(TextStyle.createBitmap(true, Center, Center, -4, -2));
```

Note that a bitmap font image must contain the characters of the BitmapText.ASCII_CHAR_SET, from left to right, with a clean and non-overlapping gap between letters. It will scan the character widths when the font is first used. You can also supply an alternate character set, to specify which characters are in the image. 

The folowing gives a numeric character set, and defines the width of the space to be equal one-third the width of the "2" character. Normally, a character set uses the "M" as a space guide, but this set lacks the "M," so pthbth...

```haxe
TextStyle.createBitmap(false, Right, Top, 0, -2, 0, "2", false, "0123456789")
```

###Adding a Particle Emitter

The particle system is based off of HaxePunk's [Emitter](http://haxepunk.com/documentation/api/com/haxepunk/graphics/Emitter.html). It requires Position and Emitter components. Emitter is unusual in that it does not use an Image, but rather the path to the image asset is supplied to the Emitter object itself. Anyhow here's a puff of smoke effect:

```haxe
var emitter = new Emitter("art/particle-smoke.png");
emitter.destroyEntity = true;
emitter.maxParticles = Math.floor(radius * radius / 15);
emitter.lifespan = 1.0;
emitter.lifespanRand = 0.1;
emitter.distance = radius * 1.5;
emitter.rotationRand = new Rotation(360);
emitter.stopAfterSeconds = 0.3;
emitter.emitRadiusRand = radius / 10;
emitter.alphaStart = 0.2;

newSingleton("emitter")
	.add(Position.center())
	.add(emitter);
```

###Layers

HaxePunk organizes its visual elements onto [layers](http://haxepunk.com/documentation/api/com/haxepunk/Entity.html#layer), so you can put things in front or behind other things. Exciting. To alter the default layer (0), add a Layer component to your entity.

```haxe
var e:Entity = newEntity()
	.add(new Image("art/flaxen.png"))
	.add(Position.topLeft())
	.add(new Layer(5));
```

###Working the Camera

You can move the camera directly in HaxePunk, by simply altering [HXP.camera](http://haxepunk.com/documentation/api/com/haxepunk/HXP.html#camera). 

```haxe
HXP.setCamera(10, 10);
```

For smoother camera movement, employ the CameraService:

```haxe
CameraService.animCameraTo(10, 10, 1.0); // one second camera movement
```

Entities have a default scroll factor of 0, which means these objects move with the camera (such as a HUD element). To create a parallax effect when you move the camera, you can add a ScrollFactor component, which affects the Graphic's [scrollx](http://haxepunk.com/documentation/api/com/haxepunk/Graphic.html#scrollX)/[scrolly](http://haxepunk.com/documentation/api/com/haxepunk/Graphic.html#scrolly) attributes. This entity will move 50 pixels for every 100 pixels the camera moves:

```haxe
e.add(new ScrollFactor(0.5, 0.5));
```

To have the camera follow an entity as it moves, add the built-in CameraSystem:

```haxe
addSystem(new CameraSystem());
changeCameraFocus(e);
```
