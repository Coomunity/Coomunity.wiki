> Parsing class and variable information from a file.

**input**: `file_path(string)` - The path of the file to read<br>
**return**: `result` - Contains class name, variable name, instance variable, generator value, corresponding line number<br>
**ex)**

```python
class_info = find_class_variable_info('data/example.txt')
```