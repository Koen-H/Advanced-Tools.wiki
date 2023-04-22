## Testing

I'll be testing different geometries rendered with the raymarching shader. Now ofcourse, just one geometry wouldn't provide much of a result, therefore I'll be rendering a whole lot of them at once.
I'll slowly increase the amount of iterations the raymarching shader is allowed.


The testing will be performed on my laptop, with a 4k screen attached to it.<br>
--Specs<br>
-NVIDIA GeForce RTX 3070 Laptop GPU (Driver Version 528.24)<br>
-12th gen intel i7-12700H<br>
-32GB Ram<br>
-3840 x 2160 (119Hz)<br>

## Testing tools
To test this I've made a raymarching shader following [this tutorial](https://www.youtube.com/watch?v=oPnft4z9iJs&list=PL3POsQzaCw53iK_EhOYR39h1J9Lvg-m-g). I've setup a fps recorder that will be able to track the average fps, which can be tweened to be more accurate based on the amount of seconds each iteration should take.
To make the graphs, I've imported a unity package from [here](https://github.com/codemaker2015/Line-Graph) and made a bunch of adjustments to make it fit for my needs.


#Results
The first test was done on the hollowed cube.
```
float distanceField(float3 p) {
    float sphere = sdSphere(p - _sphere.xyz,_sphere.w);
    float box1 = sdBox(p - _box1.xyz, _box1.w);
    result = opSS(sphere,box1,_sphereSmooth);				
    return result;
}
```
The camera is placed in the direct center of the all of them, and we are slowly increases the raymarching iterations treshold by one.
<img width="321" alt="image" src="https://user-images.githubusercontent.com/49477924/233786329-cf6f9df0-082a-4a70-9882-f604746fa4ca.png">
<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233787808-c72c5542-b046-4708-aa13-57758a6f637f.png">
<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233787945-1bde60b9-4afe-400a-a843-35cf097414aa.png">

Next up, a smooth HexagonalPrism
```
float distanceField(float3 p) {
        //Using _sphere so I don't need to make a new variable just to change the name...
     	float prism = sdHexPrism(p - _sphere.xyz, float2(1, _sphere.w));
	float box1 = sdBox(p - _box1.xyz, _box1.w);
	result = opIS(prism,box1,_sphereSmooth);
	return result; 
}
```


<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233790718-60a1cc2a-cf21-4246-a577-2ff4df318c17.png">
<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233790907-7e586492-21d6-4cd4-ad08-28f89bf7dd69.png"><br>
Let's do one more by making them extremely long and see if the performance changes.<br>
<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233791105-f234a71f-498f-4154-b940-95f27f429397.png">
<img width="500" alt="image" src="https://user-images.githubusercontent.com/49477924/233791097-b28e4e78-40ec-4982-b445-63a639ac9110.png">


#Conclusion


Oh, and here is a mandelbulb, which crashes my gpu almost instantly when changing perspectives around it!
![image](https://user-images.githubusercontent.com/49477924/233784679-68c49a2d-abc0-4d56-9669-f88af18c18af.png)
