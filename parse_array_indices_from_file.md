> Read a file and parse the array index and value of a particular pattern.

**input**: `file_path(string)` - The path of the file to read<br>
**return**: `results` - Dictionary list containing array name, index, value, and line number<br>
**ex)**

```python
parsed_data = parse_array_indices_from_file('data/example.txt')
```