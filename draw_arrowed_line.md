> Draw the line and arrow connecting the start and end points to the image

**input**

- `draw` **(ImageDraw.Draw object)**: The object to draw on the image
- `point1, point2` **(tuple)**: The coordinates of the starting and ending points of the line
- `row_length, row_width` **(integer)**: The length and width of the arrow
- `color` **(string)** : The color of the line and arrow
- `width` :The width of the line

**return**: None<br>
**ex)**
```python
draw_arrowed_line(draw, (50, 50), (150, 150), color='red')
```