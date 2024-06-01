## 📝 Web IDE

> An API that executes input python code and returns results. Save all the executed code and results as a text file and return the results as a response from the API.

**Environment** : Python 3.8.9<br>
**End point** : ‘/ide’<br>
**Parameters** : Json[‘input’] (`python code`)<br>
**Response** : Execution result of Python code<br>
**ex)**<br>
![webIDE](https://github.com/Coomunity/Coomunity/assets/83932309/2619f695-ad75-4a2c-af89-aec4ca35462c)

<br>

## 📝 Chat GPT prompt

> An API that automatically annotates the user's Python code. Based on the stored user's Python code, use Chat GPT API to add line-by-line annotations to the code. Saves as a text file annotated in the source code and returns the result as an API response.

**Environment** : Python 3.8.9, Openai 1.23.2<br>
**End point** : ‘/add_comment’<br>
**Parameters** : None<br>
**Response** : Full text of auto-annotated code<br>
**ex)**<br>
![gpt](https://github.com/Coomunity/Coomunity/assets/83932309/aaf1f228-87c2-4888-989e-87c862140b3f)
