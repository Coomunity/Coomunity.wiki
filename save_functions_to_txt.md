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