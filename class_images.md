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