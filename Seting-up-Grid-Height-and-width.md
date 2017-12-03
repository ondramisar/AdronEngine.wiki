Is best to set up your grid Height and with so your game can look same on all devices

```
public class YourActivity extends BasicAdrClass{
  @Override
    public void onSurfaceChanged(GL10 gl10, int pWidth, int pHeight) {
        super.onSurfaceChanged(gl10, pWidth, pHeight);
        getEngine().setGridHeight(200);                         // Firstly set grid height --> set ups GridUnitY too
        getEngine().setGridUnitX(getEngine().getGridUnitY());   // setGridUnitX from existing Y
    }
}
```