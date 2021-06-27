## Adding Reference
There are two ways of referencing FontStashSharp in the project:
1. Through nuget(works only for MonoGame and Stride): 
    * https://www.nuget.org/packages/FontStashSharp.MonoGame/
    * https://www.nuget.org/packages/FontStashSharp.Stride/
2. As source code(works for all supported engines):
    
    a. Clone this repo.
    
    b. Execute `git submodule update --init --recursive` within the folder the repo was cloned to.
    
    c. Add src/XNA/FontStashSharp.{Engine}.csproj to the solution.

      * If FNA is used, then the folder structure is expected to be following: [[images/FolderStructure.png]]
      
## Basic Usage
Following code creates FontSystem from 3 different ttfs and sets atlas size to 1024x1024:
```c#
    private SpriteBatch _spriteBatch; 
    private FontSystem _fontSystem;

    /// <summary>
    /// LoadContent will be called once per game and is the place to load
    /// all of your content.
    /// </summary>
    protected override void LoadContent()
    {
        // Create a new SpriteBatch, which can be used to draw textures.
        _spriteBatch = new SpriteBatch(GraphicsDevice);

        _fontSystem = new FontSystem();
        _fontSystem.AddFont(File.ReadAllBytes(@"Fonts/DroidSans.ttf"));
        _fontSystem.AddFont(File.ReadAllBytes(@"Fonts/DroidSansJapanese.ttf"));
        _fontSystem.AddFont(File.ReadAllBytes(@"Fonts/Symbola-Emoji.ttf"));
    }
```

Now the text could be drawn from the characters of all these ttfs using following code:
```c#
    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.CornflowerBlue);

        // Render some text
        _spriteBatch.Begin();

        SpriteFontBase font18 = _fontSystem.GetFont(18);
        _spriteBatch.DrawString(font18, "The quick いろは brown\nfox にほへ jumps over\nt🙌h📦e l👏a👏zy dog", new Vector2(0, 0), Color.White);

        SpriteFontBase font30 = _fontSystem.GetFont(30);
        _spriteBatch.DrawString(font30, "The quick いろは brown\nfox にほへ jumps over\nt🙌h📦e l👏a👏zy dog", new Vector2(0, 80), Color.Yellow);

        _spriteBatch.End();

        base.Draw(gameTime);
    }
```
It would render following:
[[images/screenshot1.png]]

## Colored Text
If you want to draw a colored text, then pass array of colors(a color for every rendered character).
I.e.
```c#
    private static readonly Color[] ColoredTextColors = new Color[]
    {
        Color.Red,
        Color.Blue,
        Color.Green,
        Color.Aquamarine,
        Color.Azure,
        Color.Chartreuse,
        Color.Lavender,
        Color.OldLace,
        Color.PaleGreen,
        Color.SaddleBrown,
        Color.IndianRed,
        Color.ForestGreen,
        Color.Khaki
    };

    /// <summary>
    /// This is called when the game should draw itself.
    /// </summary>
    /// <param name="gameTime">Provides a snapshot of timing values.</param>
    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.CornflowerBlue);

        // Render some text
        _spriteBatch.Begin();

        SpriteFontBase font30 = _fontSystem.GetFont(30);
        _spriteBatch.DrawString(font30, "Colored Text", Vector2.Zero, ColoredTextColors);

        _spriteBatch.End();

        base.Draw(gameTime);
    }
```
It would render following:
[[images/screenshot2.png]]

## Blurry and Stroked Text
If you want to draw blurry text, specify blur amount during the creation of the font system:
```c#
    var settings = new FontSystemSettings
    {
      Effect = FontSystemEffect.Blurry,
      EffectAmount = 1,
    };
    _fontSystem = new FontSystem(settings);
```
It would render following:
[[images/screenshot3.png]]

Similarly stroke amount could be specified:
```c#
    var settings = new FontSystemSettings
    {
      Effect = FontSystemEffect.Stroked,
      EffectAmount = 1,
    };
    _fontSystem = new FontSystem(settings);
```
It would render following:
[[images/screenshot4.png]]

## Custom Renderer
It is possible to provide custom renderer by implementing interface [IFontStashRenderer](https://github.com/rds1983/FontStashSharp/blob/main/src/FontStashSharp/Interfaces/IFontStashRenderer.cs) and providing the implementation to DynamicSpriteFont.DrawText.

## StaticSpriteFont
FontStashSharp also supports prerendered fonts loaded from [AngelCode BMFont format](https://www.angelcode.com/products/bmfont/).

Example initialization code:
```c#
var fntData = File.ReadAllText("font.fnt");
SpriteFontBase font = StaticSpriteFont.FromBMFont(fntData,
	fileName => File.OpenRead(fileName),
	GraphicsDevice);
```

Second parameter is function that opens stream of the image file(that is specified in the loaded fnt) by its name. 