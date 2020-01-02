Pen and paper works very quickly, but as soon as you need to change something, you need to redo a lot of things. This can stifle creativity and quick explorations. 

**Existing implementations:**
* CSS Constraint based layouts like [CSS grids](https://css-tricks.com/snippets/css/complete-guide-grid/) or [flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
* [Figma’s autolayout](https://www.figma.com/blog/announcing-auto-layout/) ([autolayout video](https://www.youtube.com/watch?v=NrKX46DzkGQ)) as well as their ["smart selections"](https://help.figma.com/article/189-smart-selection) for reordering elements

**Notes**

Usecases are, e.g.:

* rearrange the order of elements in a list <br> ![rearrange list items](https://user-images.githubusercontent.com/3416487/71646396-2996b980-2ce8-11ea-94cb-f99c6e53afda.png)
* Put a sidebar from the left side to the right (which would leave an empty space and overlap elements at the new position) <br> ![rearrange sidebar](https://user-images.githubusercontent.com/3416487/71646458-467fbc80-2ce9-11ea-96d9-43152fac8e89.png)
* remove a header image (which would leave an empty space) <br>![deleting header image ](https://user-images.githubusercontent.com/3416487/71646499-f3f2d000-2ce9-11ea-8ec4-5d9eafc5893a.png)
* resize header image <br>
![resize vertically](https://user-images.githubusercontent.com/3416487/71683430-d3328500-2d92-11ea-9dc6-5c2c654ff8d0.png)
* resize sidebar <br> ![resize horizontally](https://user-images.githubusercontent.com/3416487/71683606-518f2700-2d93-11ea-9b99-a92e50627ca6.png)

Here the problem would be to determine for smaller changes if the element should be just resized into whitespace or if elements should actually maintain distance and be pushed. Note that the container needs to grow/shrink, too (not needed for position changes/rearrangements)


## reflows

* Assume that a reflow is triggered as soon as elements do overlap (needs refinement!)
* Assume that elements have a direction to go in their container, e.g. "upper left corner" (or more generally: start of reading position)

## Groupings
The notion of things-in-a-container is important for adjusting positions. Such containers can be 
* explicit (in a DOM like hierarchy) 
* based on selection (the elements which are currently selection are in an "implicit" container)


If the elements which movement triggers the reflow take up the whole space in their container either vertically or horizontally, the direction for the reflow is clear. 

For elements that do not take up the whole space in one direction it could be assumed that they fill up empty space in the container, thus implicitly determining direction: <br> ![determine direction via implicit expansion](https://user-images.githubusercontent.com/3416487/71646804-f0147d00-2cec-11ea-9f17-72d6d1d508cb.png)

There are some common structures which assume nested flows in different directions, e.g. first vertically, but for some vertical elements also horizontally:

![image](https://user-images.githubusercontent.com/3416487/71684429-c2cfd980-2d95-11ea-8e5e-4870d97e6120.png)

Here, ideally it should be possible… 
* to swap the avatar image with the *new*-Repository Button (by dragging the avatar on the button, which should trigger swap, cause non of them is a container)
* to reorder any of the full-width elements by dragging them – and the entries that are vertically split (repositories/new and avatar/username) are part of this. 
* Now a ambiguous one:  drag the avatar| avatar/username in front of the search field ). <br> Now two things could happen: 
    * avatar-image moves: The username then would expand to full size and the search-input would share the horizontal space with the avatar image. (which is semantically nonsense, but just for the illustration)
    * The whole row of avatar/username moves to a new place

I guess the latter (whole row move) makes more sense here, but it our mileage may vary. 

We probably would need some TeX like algorithm giving us a score of what action is better. Where to place something could be solved with hit zones on objects: Putting it in the center=split against main direction, putting it in the top or bottom area of an element assumes the new thing goes between it and the next element: <br>
![image](https://user-images.githubusercontent.com/3416487/71685804-a9c92780-2d99-11ea-9c96-4c5afe9ceb7b.png)

However, this does not help to determine what should be dragged in the first place! 
We could get handles on objects: <br> ![image](https://user-images.githubusercontent.com/3416487/71686520-ac2c8100-2d9b-11ea-92e7-29b290000125.png)
Or we go with the good old "double-click gets on one layer deeper" mechanic. Not soooo great, cause not indicated by UI and introduces a stack-state of "now I am one/n layer into the stack".











