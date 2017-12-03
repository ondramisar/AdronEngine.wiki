If you wanna use a camera system in your game you need to Engine know when you are setting it up.
```
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        AdrGlSurfaceView adrGlSurfaceView = findViewById(R.id.my_view);

        Engine engine = new Engine(this, new TextureLibrary(), true); // Third parametr lets the engine know that you are going to be using came ra system

        setUpEngine(engine, this, adrGlSurfaceView);
    }
```
Then you need to create you camera in setUpScene and added it to scene.
```
@Override
    public Scene setUpScene() {
        Scene scene = new Scene();

        Camera camera = new Camera(0, 0, 1, getWidth() / 2, getHeight() / 2, getEngine());
        // Parametrs are X, Y, CamZoom, AnchorX, AnchorY, Engine
        // You can use contructor without AnchorX, AnchorY but they need to be than seted up seperetly
        scene.addComponent(camera);
        return scene;
    }
```

Right now you can use these methods with your camera. 
```
  public double getCamX() {
        return camX;
    }

    public void setCamX(float camX) {
        this.camX = camX;
    }

    public double getCamY() {
        return camY;
    }

    public void setCamY(float camY) {
        this.camY = camY;
    }

    public void setCameraAnchor(int x, int y) {
        cAnchorX = x;
        cAnchorY = y;
    }
```