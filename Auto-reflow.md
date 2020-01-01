Pen and paper works very quickly, but as soon as you need to change something, you need to redo a lot of things. This can stifle creativity and quick explorations. 

**Existing implementations:**
* CSS Constraint based layouts like [CSS grids](https://css-tricks.com/snippets/css/complete-guide-grid/) or [flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
* [Figma’s autolayout](https://www.figma.com/blog/announcing-auto-layout/) ([autolayout video](https://www.youtube.com/watch?v=NrKX46DzkGQ)) as well as their ["smart selections"](https://help.figma.com/article/189-smart-selection) for reordering elements

**Notes**

Usecases are, e.g.:

* rearrange the order of elements in a list <br> ![rearrange list items](https://user-images.githubusercontent.com/3416487/71646396-2996b980-2ce8-11ea-94cb-f99c6e53afda.png)
* Put a sidebar from the left side to the right (which would leave an empty space and overlap elements at the new position) <br> ![rearrange sidebar](https://user-images.githubusercontent.com/3416487/71646458-467fbc80-2ce9-11ea-96d9-43152fac8e89.png)
* remove a header image (which would leave an empty space) <br>![deleting header image ](https://user-images.githubusercontent.com/3416487/71646499-f3f2d000-2ce9-11ea-8ec4-5d9eafc5893a.png)

The notion of things-in-a-container is important for adjusting positions. Such containers can be 
* explicit (in a DOM like hierarchy) 

How the resizing or repositioning of an element is 
* based on selection (the elements which are currently selection are in an "implicit" container)

**Ways to achieve automatic reflows:**

Assume that a reflow is triggered as soon as elements do overlap (needs refinement!)

Assume that elements have a direction to go in their container, e.g. "upper left corner"

All Examples I can think of currently would only reflow in one direction, horizontal or vertical. 

 Vertical reflow:<br>
![deleting header image ](https://user-images.githubusercontent.com/3416487/71646499-f3f2d000-2ce9-11ea-8ec4-5d9eafc5893a.png) 

Horizontal Reflow:<br> ![rearrange sidebar](https://user-images.githubusercontent.com/3416487/71646458-467fbc80-2ce9-11ea-96d9-43152fac8e89.png)

If the elements which movement triggers the reflow take up the whole space in their container either vertically or horizontally, the direction for the reflow is clear. 

For elements that do not take up the whole space in one direction it could be assumed that they fill up empty space in the container, thus implicitly determining direction: <br> ![determine direction via implicit expansion](https://user-images.githubusercontent.com/3416487/71646804-f0147d00-2cec-11ea-9f17-72d6d1d508cb.png) 
