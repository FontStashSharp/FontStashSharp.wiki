FontStashSharp can render fonts loaded from [AngelCode BMFont format](https://www.angelcode.com/products/bmfont/) using class StaticSpriteFont.

Example usage code:

```c#
var fntData = File.ReadAllText("font.fnt");
SpriteFontBase font = StaticSpriteFont.FromBMFont(fntData,
	fileName => File.OpenRead(fileName),
	GraphicsDevice);
```

Second parameter is function that opens stream of the image file(that is specified in the loaded fnt) by its name.