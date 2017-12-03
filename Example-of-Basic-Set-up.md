1. use AdrGlSurface from your android layout
2. let the Engine create his own AdrGlSurface

```
public class YourActivity extends BasicAdrClass{
  @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_dodge);

        // FIRST WAY

        // with AdrGlSurfaceView from layout --> in layout you can create it the same way
        AdrGlSurfaceView adrGlSurfaceView = findViewById(R.id.your_layout_surface_view);
        
        // First Parametr is your Activity 
        // Second is the texture library that will be used
        // Third parametr is optional if you want a camera in you engine
        Engine engine = new Engine(this, new TextureLibrary(), true);
        
        // First Parametr is the Engine
        // Second Touch Listener
        // Your AdrGlSurcafeView
        setUpEngine(engine, this, adrGlSurfaceView);
        
        
        // SECOND WAY
        
        setUpEngine(engine,getApplicationContext, this);
    }
}
```