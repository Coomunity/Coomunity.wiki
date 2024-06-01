## file_extract.py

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