# [✔️ Main](/wiki/Python-Tutor-API/main)

## 📁 CodeImage.py

### **extract_files_async**

> Asynchronously extracting files based on a given file name.

**input**: `filename` - The name of the file to be extracted<br>
**return:** None<br>
**ex)**

```python
await extract_files_async('example.txt')
```

<br>

### **extract_names_from_files**

> Extracting file names that match a particular pattern from within a specified directory.

**input**: `directory(string)` - Directory path to browse<br>
**return**: `names` - Extracted names list<br>
**ex)**
```python
names = extract_names_from_files('data/')
```

<br>

### **parse_array_indices_from_file**

> Read a file and parse the array index and value of a particular pattern.

**input**: `file_path(string)` - The path of the file to read<br>
**return**: `results` - Dictionary list containing array name, index, value, and line number<br>
**ex)**

```python
parsed_data = parse_array_indices_from_file('data/example.txt')
```

<br>

### **found_class_variable_info**

> Parsing class and variable information from a file.

**input**: `file_path(string)` - The path of the file to read<br>
**return**: `result` - Contains class name, variable name, instance variable, generator value, corresponding line number<br>
**ex)**

```python
class_info = find_class_variable_info('data/example.txt')
```

<br>

### **find_function_calls**

> Finds the call of the specified function in the file.

**input**: `file_path(string)`, `functionion_name(string)` - Path to the file to read and the name of the function to find<br>
**return**: `function_calls(*tuple list*)` - List containing function calls and their locations<br>
**ex)**

```python
calls = find_function_calls('data/example.txt', 'compute')
```

<br>

### **assign_1d_to_2d**

> Parsing information from a file that assigns data from a one-dimensional array to a two-dimensional array.

**input**: `filename` - The name of the file to be processed<br>
**return**: `assignments_1d_to_2d`, `line_numbers_1d_to_2d(dict)` - Dictionary with data assignment information and line number information<br>
**ex)**

```python
data_1d_to_2d, lines_1d_to_2d = assign_1d_to_2d('data/example.txt')
```

<br>

### **assign_2d_to_1d**

> Parsing information from a file that assigns data from a two-dimensional array to a one-dimensional array.

**input**: `filename(string)`<br>
**return**: `assignments_2d_to_1d`, `line_numbers_2d_to_1d(dict)`<br>
**ex)**

```python
data_2d_to_1d, lines_2d_to_1d = assign_2d_to_1d('data/example.txt')
```

<br>

### array_value_array

> Analyzing files to parse data movement between arrays.

**input**: `filename(string)`<br>
**return**: `array_data_transfer`, `line_numbers_data_transfer(dict)`<br>
**ex)**

```python
transfer_data, transfer_lines = array_value_array('data/example.txt')
```

<br>

### array_value_array_2d

> Analyzing files to parse data movement between two-dimensional arrays.

**input**: `filename(string)`<br>
**return**: `array_data_transfer_2d`, `line_numbers_data_transfer_2d(dict)`<br>
**ex)**

```python
transfer_data_2d, transfer_lines_2d = array_value_array_2d('data/example.txt')
```

<br>

### extract_arrays_and_classes

> Extract array and class information from a given file.

**input**: `filename(string)`<br>
**return**: Multiple dictionary data (`arrays_1d, arrays_2d`, `array_assignments`, `class_variables`, `line_numbers_1d`, `line_numbers_2d`, `line_numbers_assignments`)<br>
**ex)**

```python
arrays_1d, arrays_2d, class_vars, lines_1d, lines_2d, assignments, lines_assignments = extract_arrays_and_classes('data/example.txt')
```


<br>

# <a id="array-image">✔ Array Image</a>

## 📁 array_image.py

### draw_arrowed_line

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
<br>

### draw_connected_arrays

> Indicates a specific cell between two data frames as an image by connecting them with arrows.

**input**

- `df1, df2` **(pandas.DataFrame) :**The two data frames to connect to
- `index1_row`, `index1_col`, `index2_row`, `index2_col` **(integer)** : The row and column index of the cell to be connected
- `image_path` **(pathlib.path)** : The path to store the generated image

**return**: None<br>
**ex)**

```python
df1 = pd.DataFrame(np.array([[1, 2], [3, 4]]))
df2 = pd.DataFrame(np.array([[5, 6], [7, 8]]))
draw_connected_arrays(df1, df2, 0, 0, 1, 1, Path('connected.png'))
```
<br>

### save_table_as_image

> Save the data frame as an image file after styling.

**input**:

- `df` **(pandemic.DataFrame)** : The data frame to be converted to an image
- `filename` **(pathlib.Path)** : The path of the file to be saved

**return**: None<br>
**ex)**

```python
df = pd.DataFrame(np.random.randint(0, 100, size=(10, 4)), columns=list('ABCD'))
save_table_as_image(df, Path('table_image.png'))
```
<br>

### one_array_image & two_array_image

> Saves one or both arrays as images.

**input**:

- `num` **(integer)** : ****Number of dimensions in the array
- `name`, `value`, `line_num` **(string, list, integer) :** name, value, associated line number of the array

**return**: None<br>
**ex)**

```python
one_array_image(1, 'Array1', [1, 2, 3, 4], 10)
two_array_image(1, 'Array1', [1, 2, 3, 4], 0, 1, 2, 'Array2', [[1, 2], [3, 4]], 1, 0, 20)
```
**(1) Single Array** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **(2) Moving data between two arrays**
<div>
<img width="107" alt="image" src="https://github.com/Coomunity/Coomunity/assets/83932309/57ff90ae-8567-4763-92c7-0b6790aaf8d9"> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="287" alt="image" src="https://github.com/Coomunity/Coomunity/assets/83932309/61f7169c-bc55-4cb2-a3aa-0dc11d7c4e39">
</div>


<br>

# <a id="class-image">✔ Class Image</a>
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

<br>

# <a id="file-extract-for-recursive-function-image">✔ File Extract For Recursive Function Image</a>
## 📁 file_extract.py

### extract_recursive_functions

> Finds the recursive function in the given Python file and returns it. 

**input**:

- `file_path` **(string) :** The path of the Python source code file

**return**: `set` **-** A set of recursive functions stored in the form of source code<br>
**ex)**

```python
recursive_funcs = extract_recursive_functions('[example.py](http://example.py/)')
```
<br>

### save_functions_to_txt

> Save each recursive function in a separate text file. The filename is based on the function name.

**input**:

- `recursive_functions` (**set)** : A set of recursive functions in the form of source code
- `txt_file` (**string)** : The path of the text file to be saved

**return**: None<br>
**ex)**

```python
found_funcs = extract_recursive_functions('[example.py](http://example.py/)')
save_functions_to_txt(found_funcs, 'output_directory/recursive_functions.txt')
```
<br>

### extract_files

> Extract and store recursive function from the specified Python file.

**input**:

- `filepath` **(string) :** The path of the Python source code file.

**return**: None<br>
**ex)**
```python
extract_files('path_to_python_file.py')
```

<br>

# <a id="recursive-function-image">✔ Recursive Function Image</a>
## 📁 recursive_function.py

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

