### Overview
By default, FontStashSharp uses [StbTrueTypeSharp](https://github.com/StbSharp/StbTrueTypeSharp) for the font loading & rasterization.

Additional rasterizers are available in the separate assemblies: [FontStashSharp.Rasterizers.FreeType](https://www.nuget.org/packages/FontStashSharp.Rasterizers.FreeType/) and [FontStashSharp.Rasterizers.SixLabors.Fonts](https://www.nuget.org/packages/FontStashSharp.Rasterizers.SixLabors.Fonts/).

### Using FontStashSharp.Rasterizers.FreeType
1. Add reference to [FontStashSharp.Rasterizers.FreeType](https://www.nuget.org/packages/FontStashSharp.Rasterizers.FreeType/)
2. Update the FontSystem creation code like this:
```c#
  FontSystemSettings fontSettings = new FontSystemSettings
  {
    FontLoader = new FreeTypeLoader()
  };

  FontSystem fontSystem = new FontSystem(fontSettings);
```
3. You might also need to explicitly specify the platform bitness, since the rasterizer uses the native lib.

### Using FontStashSharp.Rasterizers.SixLabors.Fonts
1. Add reference to [FontStashSharp.Rasterizers.SixLabors.Fonts](https://www.nuget.org/packages/FontStashSharp.Rasterizers.SixLabors.Fonts/)
2. Update the FontSystem creation code like this:
```c#
  FontSystemSettings fontSettings = new FontSystemSettings
  {
    FontLoader = new SixLaborsFontLoader()
  };

  FontSystem fontSystem = new FontSystem(fontSettings);
```

### Using Custom Font Rasterizers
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