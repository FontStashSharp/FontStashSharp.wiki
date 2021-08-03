By default, FontStashSharp uses [StbTrueTypeSharp](https://github.com/StbSharp/StbTrueTypeSharp) for the font rasterizaton. It's possible to use freetype 2.6 instead.
Two things are required for that:
1. Native freetype6.dll. win64 version of it could be acquired here: https://github.com/rds1983/FontStashSharp/tree/main/samples/FontStashSharp.Samples.CustomRasterizers
  
  Add freetype6 to the project and set "Copy to Output Directory" to "Copy if newer".

2. Following initialization code:
```c#
  FontSystemSettings fontSettings = new FontSystemSettings
  {
    FontLoader = new FreeTypeLoader()
  };

  FontSystem fontSystem = new FontSystem(fontSettings);
```

See also [FontStashSharp.Samples.CustomRasterizers sample](https://github.com/rds1983/FontStashSharp/tree/main/samples/FontStashSharp.Samples.CustomRasterizers)

It demonstrates usage of 3 types of font rasterizers:
[[images/CustomRasterizers.png]]