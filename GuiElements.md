# Menu
1. [Introduction](https://github.com/LesCop1/projet-ad/wiki/GuiElements#introduction)
2. [GuiElements](https://github.com/LesCop1/projet-ad/wiki/GuiElements#guielements)
3. [Request](https://github.com/LesCop1/projet-ad/wiki/GuiElements#request)

# Introduction
A GuiElement it's what you see on your screen. Every `State` has some GuiElements.
Before showing you how which one are availables and how to use them, you need to you the following stuff :

* The coordinate system is the following one :

![](https://puu.sh/EDrNG/d3185c2a65.png)

* Every GuiElement has an id. The ID needs to be unique within the `State`
* A color is represented by a Vec4 where parameters are `new Vec4(r, g, b, a)`. `a` stand for alpha.

Here's the GuiElements availables how to use it : 
* [Button](https://github.com/LesCop1/projet-ad/wiki/GuiElements#button)
* [CircleButton](https://github.com/LesCop1/projet-ad/wiki/GuiElements#circlebutton)
* [Image](https://github.com/LesCop1/projet-ad/wiki/GuiElements#image)
* [CircleImage](https://github.com/LesCop1/projet-ad/wiki/GuiElements#circleimage)
* [Text](https://github.com/LesCop1/projet-ad/wiki/GuiElements#text)
* [Line](https://github.com/LesCop1/projet-ad/wiki/GuiElements#line)
* More to come..

# GuiElements
## Button
Possible constructors :

`Button(int id, float x, float y, float width, float height)`

`Button(int id, float x, float y, float width, float height, boolean centered)`

`Button(int id, float x, float y, float width, float height, String title)`

`Button(int id, float x, float y, float width, float height, String title, float titleScale)`

`Button(int id, float x, float y, float width, float height, ResourceHandle<Texture> texture)`

`Button(int id, float x, float y, float width, float height, boolean centered, String title)`

`Button(int id, float x, float y, float width, float height, boolean centered, String title, float titleScale)`

`Button(int id, float x, float y, float width, float height, boolean centered, ResourceHandle<Texture> texture)`

`Button(int id, float x, float y, float width, float height, boolean centered, String title, ResourceHandle<Texture> texture)`

`Button(int id, float x, float y, float width, float height, boolean centered, String title, ResourceHandle<Texture> texture)`

`Button(int id, float x, float y, float width, float height, boolean centered, String title, float titleScale, ResourceHandle<Texture> texture)`

`Button(int id, float x, float y, float width, float height, boolean centered, String title, float titleScale, ResourceHandle<Texture> texture, ResourceHandle<Texture> onHoverTexture)`

## CircleButton
**This class extends Button**

`CircleButton(int id, float x, float y, float radius)`

`CircleButton(int id, float x, float y, float radius, boolean centered)`

`CircleButton(int id, float x, float y, float radius, ResourceHandle<Texture> textureResourceHandle)`

`CircleButton(int id, float x, float y, float radius, boolean centered, ResourceHandle<Texture> textureResourceHandle)`

## Image

`Image(int id, ResourceHandle<Texture> image, float x, float y, float maxX, float maxY, boolean keepRatio)`

`Image(int id, ResourceHandle<Texture> image, float x, float y, float maxX, float maxY, boolean keepRatio, boolean centered)`

## CircleImage
**This class extends Image**

`CircleImage(int id, ResourceHandle<Texture> image, float x, float y, float radius)`

## Text

`Text(int id, float x, float y, String text, boolean centered)`

`Text(int id, float x, float y, String text, Vector4f color, boolean centered)`

`Text(int id, float x, float y, String text, float scale, boolean centered)`

`Text(int id, float x, float y, String text, float scale, Vector4f color, boolean centered)`

## Line

`Line(int id, float x, float y, float width, float height)`

`Line(int id, float x, float y, float width, float height, Vector4f color)`

## More soon..

# Request
If you needs other GuiElements, submit them on the Trello