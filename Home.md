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

# Signed Distance Functions (SDF)

# Signed Distance Functions (SDF)
Distance functions are mathematical functions that can be used to get the distance between a point in 3D space and a surface or object in that space.
In raymarching distance functions are used to render the 3D scenes. After a march a SDF is used to determine the distance with the objects within the scene.

SDF can be used to represent a wide variety of objects, a few examples are shown below:
### Sphere 
```
float sdSphere( float3 p, float s )
{
  return length(p)-s;
}
```
### Box
```
float sdBox( float3 p, float3 b )
{
  float3 q = abs(p) - b;
  return length(max(q,0.0)) + min(max(q.x,max(q.y,q.z)),0.0);
}
```
### Capsule
```
float sdCapsule( float3 p, float3 a, float3 b, float r )
{
  float3 pa = p - a, ba = b - a;
  float h = clamp( dot(pa,ba)/dot(ba,ba), 0.0, 1.0 );
  return length( pa - ba*h ) - r;
}
```

### Vertical Capsule 
```
float sdVerticalCapsule( float3 p, float h, float r )
{
  p.y -= clamp( p.y, 0.0, h );
  return length( p ) - r;
}
```
### Hexagonal Prism
```
float sdHexPrism(float3 p, float2 h)
{
	const float3 k = float3(-0.8660254, 0.5, 0.57735);
	p = abs(p);
	p.xy -= 2.0 * min(dot(k.xy, p.xy), 0.0) * k.xy;
	float2 d = float2(
		length(p.xy - float2(clamp(p.x, -k.z * h.x, k.z * h.x), h.x)) * sign(p.y - h.x),
		p.z - h.y);
	return min(max(d.x, d.y), 0.0) + length(max(d, 0.0));
}
```
## Distance Function Operators
It's possible to combine multiple SDF together using distance function operators.
These Distance function operators are used to measure the distance or similarity between two objects.
In the following examples, I showcase my scene which has a box (d1) and a sphere (d2) where the sphere is one unit higher on the Y axis.


### Union
Union operator, which returns the minimum distance between two objects. It can be used to show two objects.
```
float opU(float d1, float d2)
{
	return min(d1, d2);
}
```
<img width="189" alt="image" src="https://user-images.githubusercontent.com/49477924/233609171-fa6655e9-7ce6-45eb-807d-7df774a125cc.png">

Both, the box and the sphere are visible here.


### Subtraction
Substraction operator, which returns the maximum distance between the first object and the negated distance of the second object.
```
float opS(float d1, float d2)
{
	return max(-d1, d2);
}
```
![boxsphereSubstraction](https://user-images.githubusercontent.com/49477924/233610181-e57c4ebc-5e50-45e0-810a-58b1706f826d.gif)

The sphere dissapears when it enters the box, the surface gets substracted

### Intersection
Intersection operator, which returns the maximum distance between two objects
```
float opI(float d1, float d2)
{
	return max(d1, d2);
}
```
![boxsphereIntersection](https://user-images.githubusercontent.com/49477924/233610640-e9393547-7607-4864-a154-ee901c3f24e5.gif)

The sphere becomes visible when it intersects with the box.


## Smooth Distance Function operators
A new factor, K, is added to add smooth transition.

### Smooth Union operator
```
float opUS(float d1, float d2, float k) {
	float h = clamp(0.5 + 0.5 * (d2 - d1) / k, 0.0, 1.0);
	return lerp(d2, d1, h) - k * h * (1.0 - h);
}
```
![boxspheresmoothUnion](https://user-images.githubusercontent.com/49477924/233612731-7b6b0e29-4413-49b6-86ec-a6217a36ba12.gif)

Here the sphere smoothly transitions with the cube.

### Smooth Substraction operator
```
float opSS(float d1, float d2, float k) {
	float h = clamp(0.5 - 0.5 * (d2 + d1) / k, 0.0, 1.0);
	return lerp(d2, -d1, h) + k * h * (1.0 - h);
}
```
![boxspheresmoothSubstraction](https://user-images.githubusercontent.com/49477924/233613851-f7f35830-4686-43cd-8f38-bf67ad23a9a1.gif)

Here the sphere smoothly dissapears in the cube.

### Smooth intersection operator
```
float opIS(float d1, float d2, float k) {
	float h = clamp(0.5 - 0.5 * (d2 - d1) / k, 0.0, 1.0);
	return lerp(d2, d1, h) + k * h * (1.0 - h);
}
```
![boxspheresmoothIntersection](https://user-images.githubusercontent.com/49477924/233614548-53b8631e-77f2-4ac3-8ab0-c51178e798ed.gif)

Here the sphere smoothly appears when it intersects with the cube.



There are a whole lot more distance function available. However, those are beyond my scope.