## 📁 class_image.py

### class_images

> Convert the list of instance variable names and values into a dictionary and draw a diagram using the DiagramDrawer class.

**input**:

- `class_name`: **string** - The name of the class
- `class_var`: **string -** The name of the class variable
- `instance_name`: **list** - List of names of instance variables
- `instance_value`: **list -** A list of values for the instance variable
- `line_num`: **integer -** The line number for which the class is defined within the source code

**return**: None<br>
**ex)**

```python
class_images("Person", "species", ["name", "age"], ["John Doe", 30], 10)
```
<br>

### draw_diagram

> Draws a diagram based on the class information provided and saves it as a file.

**input**:

- `self`
- `class_name`: The name of the class
- `instance_variables`: **dictionary** - Instance variables and their values
- `class_variable`: **string** - The name of the class variable
- `line_num`: **integer** - The line number for which the class is defined within the source code

**return**: None<br>
**ex)**
```python
class_info = {
    "name": "Person",
    "instance_variables": {"name": "John Doe", "age": 30},
    "class_variable": "species",
    "line_num": 10
}
drawer.draw_diagram(class_info['name'], class_info['instance_variables'], class_info['class_variable'], class_info['line_num'])
```

- **Class Memory Diagram**
<div>
<img src="https://github.com/Coomunity/Coomunity/assets/83932309/ec78571c-d462-40ea-8dee-a0fd5ef643d0"  width="50%" height="50%"/>
</div>