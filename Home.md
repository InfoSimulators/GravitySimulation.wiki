Welcome to the GravitySimulation wiki!

# How to run a simulation

1. Call new Simulation(). For possible parameters see inline documetation.
2. Call update() on the new instance.
3. (Optional) Get and handle events.
4. (Optional) Render the content. Call getContent(). This retunrs an array of PhysicsObjects. Only 2 variables are important: .getPosition() The Position of this Object is retuned as an Vector2. This can be converted into a processingvector (PVector) by calling .toPVector() on it. The secound variable is .collider. It returns a Polygon object, that stores the shape of the object. To get all verticies call .getVerticies() onto it. It returns all verticies relative to the origin of the world and sized as provided by .getSize().
