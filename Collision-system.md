Collision system setup.
```
 @Override
    public Scene setUpScene() {
        Scene scene = new Scene();

       // Two version of constructor right now there si no difference when using with engine or without 
        CollisionSystem collisionSystem = new CollisionSystem(getEngine());

        CollisionSystem collisionSystem = new CollisionSystem();

        scene.addComponent(collisionSystem);

        return scene;
```
