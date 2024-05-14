## **recursive_function.py**

### adjust_text_to_fit_box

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
<br>

### replace_whole_word

> Replace a particular word with another word in a given string.

**input**:

- `original_string` **(string) :** The source string
- `target_word` **(string) :** The target word to be replaced
- `replacement` **(string) :** A new word to replace

**return**: `string` - Modified string <br>
**ex)**

```python
modified_text = replace_whole_word("Hello world", "world", "there")
print(modified_text)  # "Hello there"
```
<br>

### recursive_function_image

> Visualize the recursive call structure as an image using a given recursive function file.

**input**:

- `num` **(integer) :** The depth of the recursive function call
- `filename`  **(string) :** The file name on which the recursive function is defined
- `line_num` **(integer) :** The number to be used in the name of the generated image file

**return**: None <br>
**ex)**

```python
recursive_function_image(4, 'example_recursive.py', 1)
```
<br>

### draw_connected_boxes

> Draws a box that is connected according to the number and displays the call status of the recursive function in each box.

**input**:

- `num_boxes` (integer) : The number of boxes to generate
- `file_path` (string) : The path of the file for which the recursive function is defined
- `line_num` (integer) : The number to be used when saving the image file

**return**: None <br>
ex)

```python
draw_connected_boxes(5, 'recursive_function.py', 123)
```
- **Factorial Function**
<div>
<img width="500" alt="image" src="https://github.com/Coomunity/Coomunity/assets/83932309/2846e8e7-c761-46d3-ad79-e4ebbfdcc497">
</div>

