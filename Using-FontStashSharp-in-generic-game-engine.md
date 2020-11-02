# Installation
https://www.nuget.org/packages/FontStashSharp/

# Usage
In order to use FontStashSharp you need to provide implementations of 2 interfaces: 
1. [ITexture2DCreator](https://github.com/rds1983/FontStashSharp/blob/main/src/FontStashSharp/Interfaces/ITexture2DCreator.cs)
2. [IFontStashRenderer](https://github.com/rds1983/FontStashSharp/blob/main/src/FontStashSharp/Interfaces/IFontStashRenderer.cs). 

First one(ITexture2DCreator) is provided during creation of [FontSystem](https://github.com/rds1983/FontStashSharp/blob/main/src/FontStashSharp/FontSystem.cs) and second one(IFontStashRenderer) - for every DrawText call.

# Sample
[FontStashSharp.Samples.MonoGameBackend](https://github.com/rds1983/FontStashSharp/tree/main/samples/FontStashSharp.Samples.MonoGameBackend) is full example of the FontStashSharp usage in the [MonoGame](https://www.monogame.net/).