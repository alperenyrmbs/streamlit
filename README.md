# Student Grade Tracker — Guided Streamlit Demo

A coursework demo notebook introducing an interactive view of sample student grades with Python, pandas, and Streamlit.

## Topics covered

- Creating a pandas DataFrame from sample grade records
- Displaying data in a Streamlit interface
- Selecting students and exploring subject grades
- Calculating averages
- Building a Python app file from notebook cells

## Repository contents

Open **Streamlit_Demo (1).ipynb** to follow the demo and its explanations.

## How to explore

Read the notebook on GitHub before running it in Jupyter or Google Colab. It includes dependency installation and cells that write an app.py file. For a local preview, copy the Python bodies of the app-building cells into one `app.py`, omitting comments before cell magics and the `%%writefile` lines. Then use:

```bash
python -m pip install streamlit pandas
python -m streamlit run app.py
```

This local method does not use the notebook's optional ngrok tunnel or process-management cells. `app.py` is generated locally and is not committed in this repository. A Streamlit app must be launched through the Streamlit runtime; notebook execution alone is not a hosted app.

## Context and limitations

This is a guided educational demo using sample records. It is included to show the tools and concepts I've practiced, not as an independently developed production application. The notebook uses Colab/IPython commands and Linux process-management commands that are not portable Python. Re-running append cells can duplicate the generated app code. Dependencies are not version-pinned. The notebook was reviewed but not executed for this portfolio update. No live deployment is claimed.

[Alperen Yarimbas — Portfolio](https://alperenyrmbs.github.io/) · [LinkedIn](https://www.linkedin.com/in/alperenyr/)
