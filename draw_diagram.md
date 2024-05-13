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
- Class Memory Diagram
<img width="200" alt="image" src="https://github.com/Coomunity/Coomunity/assets/120537857/ba8a16af-8e23-4836-85ec-aaac12e5c2be">