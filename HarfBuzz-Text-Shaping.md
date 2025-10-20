In order to enable the HarfBuzz Text Shaping, add reference to the following package:
https://www.nuget.org/packages/FontStashSharp.TextShapers.HarfBuzz

Then create the FontSystem using following code:
```c#
var settings = new FontSystemSettings();
settings.TextShaper = new HarfBuzzTextShaper();

fontSystem = new FontSystem(settings);
```
Now, it'll render HarfBuzz shaped text.
Following samples demonstrate this feature:
[MonoGame/FNA sample](https://github.com/FontStashSharp/FontStashSharp/tree/main/samples/FontStashSharp.Samples.HarfBuzz)
[Silk.NET sample](https://github.com/FontStashSharp/FontStashSharp/tree/main/samples/FontStashSharp.Samples.Silk.NET.HarfBuzz)

<img width="2102" height="932" alt="image" src="https://github.com/user-attachments/assets/bc5a69b8-7f4f-438e-a35f-53de80b55722" />
