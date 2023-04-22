## Testing, what and how?

I'll be testing different geometries rendered with the raymarching shader. Now ofcourse, just one geometry wouldn't give an accurate result, therefore I'll be rendering a whole lot of them at once.
There will be two different types of test, one where there is an infinite of them and the max iterations the raymarching is allowed to do will slowly increase.
In the second test I will be slowly increase the amount of geometries that will be rendered.
In both tests, I'll record the average fps and turn it in to a graph.

## testing tools
To test this I've made a raymarching shader following [this tutorial](https://www.youtube.com/watch?v=oPnft4z9iJs&list=PL3POsQzaCw53iK_EhOYR39h1J9Lvg-m-g). I've setup a fps recorder that will be able to track an average fps, which can be tweened to be more accurate based on the amount of seconds each iteration should take.
To make the graphs, I've imported a unity packagege from [here](https://github.com/codemaker2015/Line-Graph) and made a bunch of adjustments to make it fit for my needs.