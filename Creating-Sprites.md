You can create your graphic that will be rendered easily by using Graphic class.
***
Or you can extend Sprite into your own class and customized.
```
public class YourObject extends Sprite {
...
}
```

There are four types of a constructor that you can use now.
```
    public Sprite(float x, float y, Engine engine, Texture texture) {
       //Uses width and height from texture
    }

    public Sprite(float x, float y, float width, float height, Engine engine, Texture texture) {
       //Uses your width and height  
    }

    public Sprite(float x, float y, int rows, int cols, Engine engine, Texture texture) {
      //Animation with width and height of texture 
    }

    public Sprite(float x, float y, float width, float height, int rows, int cols, Engine engine, Texture texture) {
     //Animation with your width and height
    }
```

Then you can use draw(Gl10 gl) method if you wanna do update outside of the mainActivity
```
 @Override
    public void draw(GL10 gl) {
...
 }
```
For more complex working with [sprites and animataion](https://github.com/ondramisar/AdronEngine/wiki/Wroking-with-Sprites-and-animation)