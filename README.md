```First we need to create a Virtual Environment```

## Creating a Virtual Environment in Python
1. Creating using uv package manager. For that download it from - ```https://docs.astral.sh/uv/getting-started/installation/#installation-methods```

2. Check the environment and then run the command. I am using Windows version - so in powershell paste the command - ```powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"```

3. After installation of uv, we need to create a virtual environment. For that run the command - ```uv init```

4. Next we need to activate the Virtual Environment. It is required to run the libraries required in our project.

Command - ```uv venv``` in the terminal.

Next need to activate the scripts - ```Activate with: .venv\Scripts\activate```


## Installing updated libraries using uv package manager
Since we need to work with the recent and updated versions of the libraries we can use uv to install the libraries. Also for that we need to mention the name of the libraries in the ```requirements.txt``` file without version. ```uv``` will automatically install the current versions.

## After mentioning the libraries in the requirements.txt

Run the command - ```uv add -r requirements.txt```

In ```pyproject.toml``` all the version numbers of the installed libraries are present.

To check our installed outdated libraries - ```uv pip list --outdated```

To upgrade the listed outdated libraries - ```uv pip install --upgrade <package_name>```


## Add API keys for all required models.
1. Google AI Studio API key
2. Groq API Key
3. OpenAI API Key


## Install ipykernel for Jupiter Notebook
Next install ```ipykernel``` by command - ```uv add ipykernel```. This is a Kernel provide for the Jupiter Notebook (when Jupiter Notebook is used).


## Next create a file with .ipynb extension for using it as Jupiter Notebook.
Here my file name is `1-langchainintro.ipynb`. 



### CONCEPT BUILDING

## 1. Types of Messages - 
- Basically there are 3 types of messages viz., **Human Message**, **AI Message** and **System Message**.
- There are also other different types of messages inlcuding the above mentioned types. They are **System Message**, **User Message**, **AI Message**, **Chat Message**, **Function Call Message**, **Function Response Message**.
- They are used to communicate with the Large Language Models.


- **Human Message**: When a user sends a message (or asks a question) to the LLM. Naturally occurs through ```model.invoke("user message)``` method.

- **AI Response / AI Message**: When the LLM responds to the user's message.

- **System Message**: When a system message (or instruction or context) is sent to the LLM. The system tells the LLM how it should behave.