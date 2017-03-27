# A quick overview about vectors.

There are 2 types of vectors. Cartesian and polar ones.

In this project Cartesian ones are used prioritize and in all but the following cases:
* The vertices of polygons as they are stored internally. This allows for quick ordering counterclockwise.
* The initial configuration.


# Simulation usage WIP

## How to create a simulation?
There are several options to create a simulation.

### Load a stored one

Load a simulation from a previously created file.
To do this call Simualtion.loadSimulation(name) with name being a string containing the name of a previously stored simulation. If there is no simulation with such a name an empty simulation is returned.

### Create a new one.

Call the constructor with 'config' as parameter, with config being a two dimensional float array.

Every dimension stands for an object to populate the space with.

This is how every dimension should look like
* configuration[n][0] The distance from the origin.
* configuration[n][1] The angle from the origin.
* configuration[n][2] The mass of the object.
* configuration[n][3] The magnitude of the velocity.
* configuration[n][4] The angle of the velocity.
* configuration[n][5] The size of the object.
* configuration[n][6] The number of vertices of the object. Can be omitted. If so the shape is a sphere.
* configuration[n][6+] If more then 7 parameters are given, an irregular Polygon is created from that.
Here the syntax is as follows: Alternately two factors are given. The first is the type of polygon to add and the second one is the angle in which this Polygon will unite with the resulting object of all previous unitys.
## How to run a simulation?

After creation a simulation is run by calling update() repetitively on it.

To get a ArrayList with all objects in the simulation call getContent().

To get the initially provided configuration call getInitialConfig().

To add objects to the simulation call addObject and provide a position as Vector2, a velocity as Vector2, a mass as float and a collider as Polygon. Another way of adding an initialized PhysicsObject is to call simulation.space.registerPhysicsObject(object) with object being an initialized PhysicsObject.

## What to do with a simulation

Once you have simulation running, you might want to render it to some kind of screen.
This is what the method getContent() is for. It returns an ArrayList with all objects in the simulation.

These are PhysicsObjects, which can be interacted with in a verity of ways (there are even more ways, but these are ignored as these are the most important methods):

* `getMass()`: Returns the mass of the object.
* `setMass(float)`: Sets the mass.
* `getPosition()`: Returns the position of the object.
* `setPosition(Vector2)`: Sets the position of the object.

Additional in case of rendering:
* `getVertices()`: returns all vertices of the attached polygon.


## Settings

Limit the size of the space: `simulation.space.observableRange = (float) maxRadius;`

Set the simulated time between calls of update. Be cautious, as this number is highly influencing the accuracy of the simulation. Numbers should not surpass 60 or undercut 0.001, to get a comparable result

`simulation.space.setDeltaTime((float) deltatime)`;

## Events

If certain things happen, events are fired, which can be handled with EventRegistry.getEvents().
These are:
* An object leaves the space.
* An object collides with another.
* An object unites with another.
* An object moves.
* The simulation ends.





