## Introduction

Raymarching is a technique used in computer graphics for rendering 3D scenes. It involves casting rays from the camera through each pixel of the screen and marching along the ray until it hits an objects or reaches its distance treshold.
The basic idea behind raymarching is to represent the scene as a mathematical function that takes a point in 3D space as input and returns a distance to the closest surface of the surface. This is done using signed distance functions (SDF), and it can be defined in various ways depending on the geometry of the scene.

The key advantage of raymarching over other rendering techniques such as rasterization or ray tracing is its ability to handle complex geometry and lighting in a more efficient and flexible way. In particular, raymarching can be used to render scenes that are not easily represented by traditional 3D geometry, such as fractals, volumetric objects and smooth curves. However, it can be more computationally expensive than other techniques, especially for scenes with many objects or complex lighting.


## Raymarching explained
In raymarching we "march" along the ray until we find the point that intersects with an object. Once the distance to the surface of the object is below zero we have intersected with the object.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233776731-4a889f44-54d8-42db-96cd-839653783070.png">

### Sphere tracing
As you can see in the image, the point that intersects with an object is a bit inaccurate, to make it more accurate we can use sphere tracing. Instead of moving the same amount of distance for each point, we use a SDF to get the distance to the closest objects in the scene. This will return a safe distance we can use to march further along the ray without intersecting an object for the next point.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233776671-82fd17d1-8bc1-4dcf-bb33-f78c81addcb2.png">

With sphere tracing we are able to get a way more accurate result and as you can see by the red dots, it required less calculations as well. The accuracy can be set manually by setting the min distance required of what is considered an intersection with the object. Do note that a higher accuracy will make a lot of steps once it gets close to the intersection. 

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



## Testing

I'll be testing different geometries rendered with the raymarching shader. Now ofcourse, just one geometry wouldn't provide much of a result, therefore I'll be rendering them multiple times at once.
I'll slowly increase the amount of iterations the raymarching shader is allowed and calculate the average fps during that iteration.


The testing will be performed on my laptop, with a 4k screen attached to it.<br>
--Specs<br>
-NVIDIA GeForce RTX 3070 Laptop GPU (Driver Version 528.24)<br>
-12th gen intel i7-12700H<br>
-32GB Ram<br>
-3840 x 2160 (119Hz)<br>

## Testing tools
To test this I've made a raymarching shader in unity following [this tutorial](https://www.youtube.com/watch?v=oPnft4z9iJs&list=PL3POsQzaCw53iK_EhOYR39h1J9Lvg-m-g) and have these variables changeable through the inspector.<br><img width="400" alt="image" src="https://user-images.githubusercontent.com/49477924/233801767-60dd4edc-7030-4a2c-86d9-a052dfef8a26.png"><br> I've setup a fps recorder that will be able to track the average fps, which can be tweened to be more accurate based on the amount of seconds each iteration should take.
To make the graphs, I've imported a unity package from [here](https://github.com/codemaker2015/Line-Graph) and made a bunch of adjustments to make it fit for my needs.
<br>
Example of how the one test generate:<br>
![graphshowcase](https://user-images.githubusercontent.com/49477924/233801705-ca583e90-c6fe-4413-9b70-5880168cea37.gif)<br>
Note that the graph is incorrect and sped up just for showcasing the tool!



# Results
### The first test was done on the hollowed cube.
```
float distanceField(float3 p) {
    float sphere = sdSphere(p - _sphere.xyz,_sphere.w);
    float box1 = sdBox(p - _box1.xyz, _box1.w);
    float result = opSS(sphere,box1,_sphereSmooth);				
    return result;
}
```
The camera is placed in the direct center of all of them, and we are slowly increases the raymarching iterations treshold by one.
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233786329-cf6f9df0-082a-4a70-9882-f604746fa4ca.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233787808-c72c5542-b046-4708-aa13-57758a6f637f.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233787945-1bde60b9-4afe-400a-a843-35cf097414aa.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233799283-e46b8110-1a66-4efa-8807-59ccdcccc03b.png">


### Next up, a smooth HexagonalPrism
```
float distanceField(float3 p) {
        //Using _sphere so I don't need to make a new variable just to change the name...
     	float prism = sdHexPrism(p - _sphere.xyz, float2(1, _sphere.w));
	float box1 = sdBox(p - _box1.xyz, _box1.w);
	float result = opIS(prism,box1,_sphereSmooth);
	return result; 
}
```


<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233790718-60a1cc2a-cf21-4246-a577-2ff4df318c17.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233790907-7e586492-21d6-4cd4-ad08-28f89bf7dd69.png"><br>
Let's do one more by making them extremely long and see if the performance changes.<br>
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233791105-f234a71f-498f-4154-b940-95f27f429397.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233791097-b28e4e78-40ec-4982-b445-63a639ac9110.png"><br>
Here's the second graph again, zoomed in at 19 and 40<br>
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233792495-3db06e4d-fd91-49e0-a507-b2841092e931.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233792596-afd6f9be-ff34-4bbe-92d6-22951410a9f1.png">

### Next up, thin torus
```
float distanceField(float3 p) {
        float result = sdTorus(p - _sphere.xyz, float2(_sphere.w, 0.1));
	return result; 
}
```
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233793075-5f0cd9e0-a1fb-4d65-8295-0b916a7a7dbc.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233793188-5a968536-2518-48a6-9754-b11afc9dd8bc.png">
<br>
Here's the graph zoomed in at 19 and 40<br>
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233793212-91353fe6-a09f-4bb2-82de-c4eaeee1c3d4.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233793225-d73ef921-2768-4f82-bafb-d6e103221e02.png">

### One more with just a box
```
float distanceField(float3 p){
    float result = sdBox(p - _box1.xyz, _box1.w);
    return result;
}
```
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233793790-4a471d11-007d-49de-b604-ebf08fa04b66.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233793740-311ae925-1b1c-4573-b683-e8e433e90b56.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233793752-142aaee2-9485-4539-b8a5-9bfdd7f2eda1.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233793768-ee0f2482-bf64-49bd-84f5-908aeb2eaa0d.png">


# Analysing the results
At first glance when comparing the graphs, it's quite obvious that there is a heavy drop in fps up till around iteration 20, after that it becomes more stable, yet it still slowly drops in fps for each iteration that comes after.
When comparing the zoomed in graph (at 40) from the box with the thin torus it becomes quite clear that the box has a solid 80 frames per second more at 100 iterations. The thin torus is a lot heavier.
I decided to do the hollowed box again but this time instead of doing 100 iterations, it goes up to 500.

### Hollowed cube, at 500 iterations

<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233799975-84a39c9f-f5f8-4fb9-b62c-ae64684069e6.png"><br>

This graph has been zoomed in by around 50 iterations, and it becomes quite clear that after 90 iterations it stabilizes at a solid 96fps.
I decided to do one last test to see how where the limit of raymarching is, Instead of a 10x10x10 surrounding box, I made it infinite.<br>
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233800126-fb8bbd92-cff6-4137-8cd5-664caf98abc9.png"><br>
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233800615-cf7b7638-e76e-4c42-a9e4-680b99c764e1.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233800648-323ec529-2570-4aac-b9fa-27cfc891482a.png"><br>
Based on these graphs it becomes really clear where the limit is, in the zoomed in graph you can see at itteration 130 it becomes almost a straight line running smooth 65fps.

### One final test
After making the hollowed cube infinite, I accidently tweaked the ball a little too much resultin in diamon shapes instead of a hollowed box and noticed a huge frame drop. I decided to do one more test based on this geometry which I can already tell, won't get far in iterations while maintaining high fps...<br>
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233803908-21e6a0a7-678b-4325-b6cf-3b223cea0175.png">
<img width="420" alt="image" src="https://user-images.githubusercontent.com/49477924/233804064-b97f24de-072e-4731-816a-1664c9b5f39d.png"><br>
I've zoomed in the graph to iteration 20, and it becomes very clear very fast that the framerate drops rapidly, on iteration 80it's already on 37fps and it's still dropping...

# Conclusion
The goal of this project was to learn about raymarching shader and how effectively it can render geometries on different itteratation tresholds.
After testing the raymarching shader and observing the FPS based on the geometry and iteration treshold, I can conclude that the treshold does not matter that much for simple shapes, such as torus, hollowed cubes and boxes themselves. However in the last example it becomes very clear how much the treshold can affect the framerate, why this is the case is shown below in another beautiful example drawing.<br>
<img width="1154" alt="image" src="https://user-images.githubusercontent.com/49477924/233805491-ff9f12e9-b4de-46b3-8200-a12a2008cfd8.png"><br>
In this drawing, it becomes quite clear that whenever a ray goes past a diamond, a lot of small steps are made causing a whole lot of small calculations. It might be possible that this ray doesn't hit a diamond for a very long distance, or not at all. For this you could tweak the accuracy a bit or shorten the maximum distance of the ray.

# Future work?
In the future I would love to get fractals to work within the raymarching shader (I tried, but deadline got close) such as the mandelbulb. The raymarching technique seems to not be that popular yet but it's slowly getting more attention. In the future I would like to add collisions to the raymarching shader [(and make a game with it)](https://www.youtube.com/watch?v=9U0XVdvQwAI) as it's something I found very interesting to play around with.

# Resources
To help understand the raymarching technique I made use of the following resources:<br>
[Ray Marching for Dummies!](https://www.youtube.com/watch?v=PGtv-dBi2wE)<br>
[GPU Ray Marching of Distance Fields](http://www2.imm.dtu.dk/pubdb/edoc/imm6392.pdf)<br>
[Coding Adventure: Ray Marching](https://www.youtube.com/watch?v=Cp5WWtMoeKg)<br>
[Ray Marching Simple Shapes](https://www.youtube.com/watch?v=Ff0jJyyiVyw)<br>
[Raymarching Shader - Unity CG/C# Tutorial](https://www.youtube.com/watch?v=oPnft4z9iJs&list=PL3POsQzaCw53iK_EhOYR39h1J9Lvg-m-g)<br>
[How to Make 3D Fractals](https://www.youtube.com/watch?v=svLzmFuSBhk)<br>
[Marble Marcher - A Fractal Physics Game](https://www.youtube.com/watch?v=9U0XVdvQwAI)<br>
[Ray Marching, and making 3D Worlds with Math](https://www.youtube.com/watch?v=BNZtUB7yhX4)<br>
[iquilezles.org - Distfunctions](https://iquilezles.org/articles/distfunctions/)<br>
[jamie-wong.com - Ray Marching signed Distance function](https://jamie-wong.com/2016/07/15/ray-marching-signed-distance-functions/)<br>
[adrianb.io - Raymarching](https://adrianb.io/2016/10/01/raymarching.html)<br>

Did these resources help me create the raymarching shader? Yes and no. While some of it helped me create a raymarching shader (see other shader in project). Others helped me actually understand the concept behind it.

### Mandelbulb
Oh, and here is a mandelbulb, it crashes my gpu almost instantly when I get any closer to it, but still fascinating to look at!
![image](https://user-images.githubusercontent.com/49477924/233784679-68c49a2d-abc0-4d56-9669-f88af18c18af.png)

