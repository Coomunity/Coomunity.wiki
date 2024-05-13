> Save the data frame as an image file after styling.

**input**:

- `df` **(pandemic.DataFrame)** : The data frame to be converted to an image
- `filename` **(pathlib.Path)** : The path of the file to be saved

**return**: None<br>
**ex)**

```python
df = pd.DataFrame(np.random.randint(0, 100, size=(10, 4)), columns=list('ABCD'))
save_table_as_image(df, Path('table_image.png'))
```