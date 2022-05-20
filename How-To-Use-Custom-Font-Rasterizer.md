By default, FontStashSharp uses [StbTrueTypeSharp](https://github.com/StbSharp/StbTrueTypeSharp) for the font rasterization. 

It's possible to use custom rasterizer instead by implementing [IFontLoader](https://github.com/rds1983/FontStashSharp/blob/main/src/FontStashSharp/Interfaces/IFontLoader.cs) interface.

The implementation should be passed to the FontSystemSettings then using following code:
```c#
  FontSystemSettings fontSettings = new FontSystemSettings
  {
    FontLoader = new MyFontLoader()
  };

  FontSystem fontSystem = new FontSystem(fontSettings);
```

The [FontStashSharp.Samples.CustomRasterizers sample](https://github.com/rds1983/FontStashSharp/tree/main/samples/FontStashSharp.Samples.CustomRasterizers) demonstrates usage of 3 font rasterizers: StbTrueTypeSharp(default), FreeType and SixLabors.Fonts.
[[images/CustomRasterizers.png]]