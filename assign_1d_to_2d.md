> Parsing information from a file that assigns data from a one-dimensional array to a two-dimensional array.

**input**: `filename` - The name of the file to be processed<br>
**return**: `assignments_1d_to_2d`, `line_numbers_1d_to_2d(dict)` - Dictionary with data assignment information and line number information<br>
**ex)**

```python
data_1d_to_2d, lines_1d_to_2d = assign_1d_to_2d('data/example.txt')
```