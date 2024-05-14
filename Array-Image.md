## **array_image.py**

### draw_arrowed_line

> Draw the line and arrow connecting the start and end points to the image

**input**

- `draw` **(ImageDraw.Draw object)**: The object to draw on the image
- `point1, point2` **(tuple)**: The coordinates of the starting and ending points of the line
- `row_length, row_width` **(integer)**: The length and width of the arrow
- `color` **(string)** : The color of the line and arrow
- `width` :The width of the line

**return**: None<br>
**ex)**
```python
draw_arrowed_line(draw, (50, 50), (150, 150), color='red')
```
<br>

### draw_connected_arrays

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
<br>

### save_table_as_image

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
<br>

### one_array_image & two_array_image

> Saves one or both arrays as images.

**input**:

- `num` **(integer)** : ****Number of dimensions in the array
- `name`, `value`, `line_num` **(string, list, integer) :** name, value, associated line number of the array

**return**: None<br>
**ex)**

```python
one_array_image(1, 'Array1', [1, 2, 3, 4], 10)
two_array_image(1, 'Array1', [1, 2, 3, 4], 0, 1, 2, 'Array2', [[1, 2], [3, 4]], 1, 0, 20)
```
**(1) Single Array** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **(2) Moving data between two arrays**
<div>
<img width="107" alt="image" src="https://github.com/Coomunity/Coomunity/assets/83932309/57ff90ae-8567-4763-92c7-0b6790aaf8d9"> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img width="287" alt="image" src="https://github.com/Coomunity/Coomunity/assets/83932309/61f7169c-bc55-4cb2-a3aa-0dc11d7c4e39">
</div>

