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