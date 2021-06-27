`FontSystemSettings` contains 3 parameters that could be used to make fonts shaper and better at scaling: `FontResolutionFactor`, `KernelWidth` and `KernelHeight`.

`FontResolutionFactor`(default value 1.0f) contains scale at which glyphs are rendered to the texture atlas. So setting it to i.e. 2.0f will make the font better at scaling. However such approach has a downside as well - font glyphs would occupy more space at the texture atlas and thus it'll be out of space faster.

`KernelWidth`/`KernelHeight`(default value is 0) are passed to stb_truetype methods `stbtt__h_prefilter`/`stbtt__v_prefilter`.

Following image demonstrates difference in rendering of 4x scaled text with the different parameters set.
[[images/Scaling.png]]

Link to the sample source: https://github.com/rds1983/FontStashSharp/tree/main/samples/FontStashSharp.Samples.Scaling

