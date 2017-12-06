These are all methods you can use with basic sprite
```
       YourPlayer yourPlayer= new YourPlayer(getWidth() /2 - 10, getHeight() - 10, 20,20,getEngine(),texture);

        yourPlayer.setAlpha(100);
        yourPlayer.setAngle(10);
        yourPlayer.setHeight(10);
        yourPlayer.setWidth(10);
        yourPlayer.setX(100);
        yourPlayer.setY(100);
        yourPlayer.setPosition(100,100);
        yourPlayer.setRGB();
```

To start using animation you need to use one of these constructors
```
   // uses texture width and height
    public Sprite(float x, float y, int rows, int cols, Engine engine, Texture texture) {
        super(x, y, rows, cols, engine, texture);
    }

   // uses your width and height
    public Sprite(float x, float y, float width, float height, int rows, int cols, Engine engine, Texture texture) {
         super(x, y, width, height, rows, cols, engine, texture);
    }
```

Then you can use animation like this.
```
 yourPlayer.animate(15,1,5); // number of frames per second to be done (more means faster), Starting frame, End frame 
 yourPlayer.stopAnimation(); // stops animation
```