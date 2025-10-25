HarfBuzz text shaping is required to properly render some languages such as Hindi or Arabic.

In order to enable it, add reference to the following package:
https://www.nuget.org/packages/FontStashSharp.TextShapers.HarfBuzz

Then create the FontSystem using following code:
```c#
var settings = new FontSystemSettings();
settings.TextShaper = new HarfBuzzTextShaper();

fontSystem = new FontSystem(settings);
```c#
Now, that `fontSystem` will render HarfBuzz shaped text.
```

If you want to enable HarfBuzz text shaping for all the text rendering, add following line somewhere in the beginning of the application:
```c#
FontSystemDefaults.TextShaper = new HarfBuzzTextShaper();
```

Following samples demonstrate the feature:

[MonoGame/FNA sample](https://github.com/FontStashSharp/FontStashSharp/tree/main/samples/FontStashSharp.Samples.HarfBuzz)

[Silk.NET sample](https://github.com/FontStashSharp/FontStashSharp/tree/main/samples/FontStashSharp.Samples.Silk.NET.HarfBuzz)

<img width="1920" height="832" alt="image" src="https://github.com/user-attachments/assets/15eca92e-7e4e-45f9-a743-a3a093b14222" />