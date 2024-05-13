> Adjusts the font size of the text to match the given box size.

**input**:

- `draw` **(ImageDraw.Draw object)** : The object to draw on the image
- `text` **(string)** : The text that will fit in the box
- `box_width`, `box_height` **(integer)** : Width and height of the box

**return**: `ImageFont` - Adjusted font <br>
**ex)**

```python
font = adjust_text_to_fit_box(draw, "Hello World", 180, 50)
```