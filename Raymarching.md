## Introduction

Raymarching is a technique used in computer graphics for rendering 3D scenes. It involves casting rays from the camera through each pixel of the screen and marching along the ray until it hits an objects or reaches its distance treshold.
The basic idea behind raymarching is to represent the scene as a mathematical function that takes a point in 3D space as input and returns a distance to the closest surface of the surface. This is done using signed distance functions (SDF), and it can be defined in various ways depending on the geometry of the scene.

The key advantage of raymarching over other rendering techniques such as rasterization or ray tracing is its ability to handle complex geometry and lighting in a more efficient and flexible way. In particular, raymarching can be used to render scenes that are not easily represented by traditional 3D geometry, such as fractals, volumetric objects and smooth curves. However, it can be more computationally expensive than other techniques, especially for scenes with many objects or complex lighting.


## Raymarching explained
In raymarching we "march" along the ray until we find the point that intersects with an object. Once the distance to the surface of the object is below zero we have intersected with the object.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233776731-4a889f44-54d8-42db-96cd-839653783070.png">

As you can see in the image, the point that intersects with an object is a bit inaccurate, to make it more accurate we can use SDF. Instead of moving the same amount of distance for each point, we use a SDF to get the distance to the closest objects in the scene. This will return a safe distance we can use to march further along the ray without intersecting an object for the next point.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233776671-82fd17d1-8bc1-4dcf-bb33-f78c81addcb2.png">

Using a SDF you are able to get a way more accurate result and as you can see by the red dots, it required less points as well. The accuracy can be set manually by setting the min distance required of what is considered an intersection with the object. Do note that a higher accuracy will make a lot of poitns once it gets close to the intersection.




Raymarching is a 3d rendering technique used in real-time graphical applications.
The technique goes as follow:
A ray is sent out of the camera's position in the direction of a pixel. 
The ray will then march forward in small steps, after each step it will calculate the distance to the surface of any object within the scene. 
If the ray hits something, it will return the color (with lighting) of the object that has been hit. 
If it does not hit a object before reaching the maximimum distance/steps, the color of the background/skybox will be returned instead.

Raymarching traces rays through a continuous function that defines the geometry of the scene. This allows for more complex shapes and surfaces to be represented, such as fractals, smooth curves, and other non-analytical objects that are difficulty to represent with traditional geometric primitives.