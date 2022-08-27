### Basic Usage
FontStashSharp supports simple rich text functionality through special class RichTextLayout.

The following code demonstrates it's basic usage with text that has one simple command '/n'(line break):
```c#
  var rtl = new RichTextLayout
  {
    Font = fontSystem.GetFont(32), // fontSystem is default Arial
    Text = "First line./nSecond line.",
  };
```
Now it could be rendered using following code:
```c#
  _formattedText.Draw(_spriteBatch, position, Color.White);
```
Which would result in this:

![image](https://user-images.githubusercontent.com/1057289/186985999-97502ff8-f848-48bc-87ce-7dff45ba15f6.png)

Use property RichTextLayout.Size to find out the size in pixels of the rendered rich text.

### Commands
Following chapter lists all supported commands. Later chapters would describe each in the detail.
Name|Description|Examples
----|-----------|--------
//|Symbol '/'|
/c[_color_]|Changes the current color|/c[red] or /c[#ff123456]
/cd|Changes the current color back to default(one that is passed to the RichTextLayout.Draw method)|
/f[_fontString_]|Changes the current font|/f[arialbd.ttf,32]
/fd|Changes the current font to default(to RichTextLayout.Font)|
/i[_imageString_]|Inserts an image|/i[image.png]
/n|Line break|
/s[_size_]|Insert a space with size specified in pixels|/s[100]
/v[_offset_]|Sets the vertical offset in pixels|/v[-10]
/vd|Sets the vertical offset to zero|

### Commands '/c' and '/cd'
Command '/c[_color_]' changes the current color. The '_color_' could be either color name or its hex code(in RGB or RGBA format). In latter case, it should be preceded by symbol '#'. 

Command '/cd' changes the color back to the default, one that is passed to the RichTextLayout.Draw method.

I.e. if we pass the following text to RichTextLayout: 
```
  This is /c[red]colored /c[#00f0fa]ext, /cdcolor could be set either /c[lightGreen]by name or /c[#fa9000ff]by hex code.
```

It would render this(if the default color passed to RichTextLayout.Draw is white):

![image](https://user-images.githubusercontent.com/1057289/187017865-5f61bd6c-6686-4970-9975-b07a9940df81.png)


