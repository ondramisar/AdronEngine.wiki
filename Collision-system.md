Collision system setup.
```
 @Override
    public Scene setUpScene() {
        Scene scene = new Scene();

       // Two version of constructor right now there si no difference when using with engine or without 
        CollisionSystem collisionSystem = new CollisionSystem(getEngine());

        CollisionSystem collisionSystem = new CollisionSystem();

        // adding body to collision system
        collisionSystem.addEntity(yourPlayer);
        scene.addComponent(collisionSystem);

        return scene;
```
To add body to your collision system. You need to implement CollisionBox and CollisionHandler. You will need to correct the returns from implemented methods. In method onCollision you can get when the body collides. In your constructor, you  can pase your collisionSystem and add your entity to it, but it's better to add it to collision System in your scene creating
```
public class YourPlayer extends Sprite implements CollisionBox,CollisionHandler{

    public YourPlayer (float x, float y, float width, float height, Engine engine, Texture texture, CollisionSystem collisionSystem) {
        super(x, y, width, height, engine, texture);
        collisionSystem.addEntity(this);
    }


    @Override
    public void onCollision(CollisionBox c) {
    // here you can get when the body collides
    // from collision box you can get the entity and than get the information about the body of the other box
    }

    @Override
    public EntityComponents getEntityComponentsForColision() {
        return getEntityComponents();
    }

    @Override
    public CollisionHandler getCollisionHandler() {
        return this;
    }

    @Override
    public Entity getEntity() {
        return getOwner();
    }
}
```

For debugging simply add this to your setUpScene.
```
 @Override
    public Scene setUpScene() {
        Scene scene = new Scene();

        collisionSystem.showBoxes(true, scene);

        return scene;
    }
```
