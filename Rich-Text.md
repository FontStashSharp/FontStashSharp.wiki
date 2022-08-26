### Basic Usage
FontStashSharp supports simple rich text functionality through special class RichTextLayout.
The following code demonstrates it's creation with text that has one simple command '/n'(line break):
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
![image](https://user-images.githubusercontent.com/1057289/186985902-ee055131-d88e-47db-8562-0f32dc2a847d.png)

### Commands
Name|Description|Examples
----|-----------|--------
\c[color]|Changes the current color|\c[red] or \c[#ff123456]