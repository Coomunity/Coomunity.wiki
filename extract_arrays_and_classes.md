> Extract array and class information from a given file.

**input**: `filename(string)`<br>
**return**: Multiple dictionary data (`arrays_1d, arrays_2d`, `array_assignments`, `class_variables`, `line_numbers_1d`, `line_numbers_2d`, `line_numbers_assignments`)<br>
**ex)**

```python
arrays_1d, arrays_2d, class_vars, lines_1d, lines_2d, assignments, lines_assignments = extract_arrays_and_classes('data/example.txt')
```