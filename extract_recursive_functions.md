> Finds the recursive function in the given Python file and returns it. 

**input**:

- `file_path` **(string) :** The path of the Python source code file

**return**: `set` **-** A set of recursive functions stored in the form of source code<br>
**ex)**

```python
recursive_funcs = extract_recursive_functions('[example.py](http://example.py/)')
```