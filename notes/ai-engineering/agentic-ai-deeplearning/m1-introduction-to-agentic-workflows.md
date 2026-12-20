# Introduction to Agentic Workflows

[agentic_workflows_M1_learner.pdf](assets/agentic_workflows_M1_learner.pdf)

### What is agentic AI?

Non-agentic workflow (zero-shot) essentially is asking an LLM for some questions and then getting a response fully typed one token after another, on the other hand an agentic workflow can have sequence of steps like outlining the topic, doing web research, writing first draft, get HITL review & create a final draft. Such a mechanism is agentic workflow.

### Degrees of Autonomy

- Less autonomous: fully deterministic sequence of steps
- More autonomous: autonomous agents where LLM guides the flow more

### Benefits of Agentic AI

- Allows us to automate semi deterministic / non deterministic workflows
- Parallelizing for speed
- Improve performance of models
- Modularization: Add/swap out components / models

### Agentic AI Applications

- Clear steps to follow: write an essay draft, review and improve, publish
- Semi deterministic / semi clear steps
- More challenging: customer service agent
- Difficult: Visual computer use for performing tasks like finding and booking flights etc.

![image.png](assets/m1-introduction-to-agentic-workflows.png)

### Task Decomposition

Break a big task into manageable tasks that could later be automated either by a LLM or a tool calling.

### Evaluating Agentic AI (evals)

Its important to create a disciplined evaluation process as you will need to continously optimize your workflow for improved performance. 

What if in your workflow the llm starts adding your competitors name and you have a business guideline that dictates that this is a error. Then a deterministic check for mentions of rivals via code for all outputs & counting how many times this error occurred in your sample set. This can be an automated eval. This is known as Objective eval.

Often times as the output from these LLMs are semantic in nature the evaluation could also be semantic. We can eval with another LLM aka LLM-as-judge i.e. subjective eval.

We can now focus on improving these LLM generated scores on the output of our workflow.

LLMs are usually are not that good to rate things from 1 to 5. There will be better techniques we will learn.

### Agentic Design Patterns

1. Reflection
Ask LLM to examine its output or use external data feedback from the LLMs output to help make the output better
    
    Multi-agent critique eval
    
2. Tool use
3. Planning: Planning using an agent to achieve a task i.e. it plans its own sequence of actions to take to achieve an outcome & then let it execute them
4. Multi-agent collaboration: more difficult to control, but may improve performance

### Local setup for agentic workflow

**Optional: Set up your local environment for the ungraded labs**

If you’d like to try the ungraded labs on your own machine, follow these steps:

> ***💡 Note: When you download an ungraded lab to run locally, don’t forget to also download all the files it depends on (such as helper scripts, config files, or data files).***
> 

> ***To do this, open the lesson that contains the coding files you want to download. Once in the lesson, see the Jupyter Notebook embedded in the platform, go to the top menu and select File and then click Open. From there, you can download the notebook and any related files to your local machine.***
> 
1. Make sure you have **Python 3.10+** installed.
2. (Recommended) Create and activate a virtual environment:
    
    ```bash
    python -m venv venv
    source venv/bin/activate     # On Windows: venv\Scripts\activate
    ```
    
3. Create a new file named **requirements.txt** and copy the code provided at the end of this section.
4. Install all required libraries:
    
    ```bash
    pip install -r requirements.txt
    ```
    
5. (Optional) Link this environment to your IDE or Jupyter notebook:
    
    ```bash
    python -m ipykernel install --user --name=venv
    ```
    

After that, you’ll be ready to explore the ungraded labs locally 🚀

---

#### **📄 Content for requirements.txt**

```
# === Agent + LLM Tools ===
aisuite==0.1.11
anthropic
docstring-parser
markdown
mistralai
openai
qrcode
tavily-python>=0.7.12
textstat
vertexai

# === Web Framework + API ===
fastapi
pydantic
pydantic[email]
python-dotenv
python-multipart
requests
sqlalchemy
uvicorn

# === Notebook Experience ===
ipywidgets
jupyter_server
nbclassic
notebook

# === Data Analysis / Display (Optional Enhancements) ===
duckdb
matplotlib
pandas
seaborn
tabulate
tinydb

# === Machine Learning / NLP (Optional Enhancements) ===
jinja2
psycopg2-binary
scikit-learn
Wikipedia
```