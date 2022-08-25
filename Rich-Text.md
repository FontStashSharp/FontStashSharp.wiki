### Basic Usage
FontStashSharp supports simple rich text functionality through special class RichTextLayout.
The following code demonstrates it's basic usage:
```c#
  var rtl = new RichTextLayout
  {
    Font = fontSystem.GetFont(32), // fontSystem is default Arial
    Text = "This text is split into 3 lines.\nFirst break is explicit through command '\\n'. Second break is automatic since Width is set.",
    Width = 300
  };
```
### Commands
Name|Description|Examples
----|-----------|--------
\c[color]|Changes the current color|\c[red] or \c[#ff123456]