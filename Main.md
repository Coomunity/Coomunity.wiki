## [CodeImage.py](http://codeimage.py/)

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