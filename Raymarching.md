Raymarching is a 3d rendering technique used in real-time graphical applications.
The technique goes as follow:
A ray is sent out of the camera's position in the direction of a pixel. 
The ray will then march forward in small steps, after each step it will calculate the distance to the surface of any object within the scene. 
If the ray hits something, it will return the color (with lighting) of the object that has been hit. 
If it does not hit a object before reaching the maximimum distance/steps, the color of the background/skybox will be returned instead.

Raymarching traces rays through a continuous function that defines the geometry of the scene. This allows for more complex shapes and surfaces to be represented, such as fractals, smooth curves, and other non-analytical objects that are difficulty to represent with traditional geometric primitives.