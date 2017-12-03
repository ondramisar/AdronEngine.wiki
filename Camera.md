If you wanna use a camera system in your game you need to Engine know when you are setting it up.
```
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        textureLibrary = new TextureLibrary();

        AdrGlSurfaceView adrGlSurfaceView = findViewById(R.id.my_view);

        Engine engine = new Engine(this, textureLibrary, true); // Third parametr lets the engine know that you are going to be using came ra system

        setUpEngine(engine, this, adrGlSurfaceView);
        
    }

```