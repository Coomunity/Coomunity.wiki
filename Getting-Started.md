## Getting Start

### Installation
1. Clone this repository
```
git clone https://github.com/Coomunity/GraduationProject_Coomunity.git
```
<br/>
2. Open the file to VSCode and Install the following

- At ```cd coomunity-app```

```
npm install react-script
npm install antd
npm install axios
npm install @react-oauth/google@latest
npm i -S react-native-kakao-login
```

```
pip install pandas
pip install pillow
pip install astor
pip install dataframe_image
pip install re
pip install ast
pip install os
pip install asyncio
```

<br/>
3. Library Version & Description
<br/>

- pandas (1.3.5): A data manipulation library that facilitates easy handling of structured data through DataFrame and Series data structures and functions.<br/>
For instance, `the save_table_as_image()` function saves the given dataframe as an image.
- pillow (9.5.0): A Python Imaging Library (PIL) fork for opening, manipulating, and saving various image file formats.<br/>
For instance, `Image.new ('RGB', (image_width, image_height), color='white')` creates an RGB image with a white background
- astor (0.8.1): A library for converting Python abstract syntax trees (AST) to source code and vice versa.<br/>
For instance, `astor.to _source()` function is used to convert the extracted recursive function to the form of source code.
- dataframe_image (0.1.11): A library for rendering pandas DataFrames as images in Jupyter Notebooks, enhancing visual representation of data.<br/>
For instance, `one_array_image()` and `two_array_image()` functions are responsible for storing a given data frame as an image.
- re (included with Python 3.7.4): Python's library for string pattern matching and searching using regular expressions.<br/>
For instance, `re.search()` function is used to extract the name of the recursive function. Use the regular expression to extract the name of the function from the function definition.

<br/>

- At ```cd backend ```
```
npm install axios
```
<br/><br/>
## Setting

Add the code below to the .env file (add your Chat GPT API key)

```
Chat_GPT = "{Chat GPT API key}"
```
<br/><br/>

## Run
1. Open the VSCode terminal
2. Enter the following commands in turn
```
cd coomunity-app
npm start
```