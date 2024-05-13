> Finds the call of the specified function in the file.

**input**: `file_path(string)`, `functionion_name(string)` - Path to the file to read and the name of the function to find<br>
**return**: `function_calls(*tuple list*)` - List containing function calls and their locations<br>
**ex)**

```python
calls = find_function_calls('data/example.txt', 'compute')
```