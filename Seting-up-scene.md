Scene is the main component that will render your objects like [Sprites](https://github.com/ondramisar/AdronEngine/wiki/Creating-Sprites), [Camera](https://github.com/ondramisar/AdronEngine/wiki/Camera)

```
public class YourActivity extends BasicAdrClass{
  @Override
    public Scene setUpScene() {
        Scene scene = new Scene();
        
        // Adding you components and obejcts here 
        
        return scene;
    }
}
```