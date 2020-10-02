Welcome to the gradconworkshop wiki!

**Some Installation Notes**

For newbies: I/Brad am working in Terminal (on Mac), typing the following at the command line. The # sign marks comments (you don't need to type these).

I'm working with an anaconda installation of Python. I had Jupyter and NLTK (the Natural Language Toolkit) installed but not spaCy. Here is a bit of the troubleshooting I had to do to run Brandon's scripts in a Python Notebook locally--I hope that it is edifying:

> git clone https://github.com/walshbr/gradconworkshop.git #clones repository, puts copy in the folder gradconworkshop

> ls gradconworkshop # show the cloned files

> jupyter notebook GradConWorkshop.ipynb #launches a Python notebook in your browser

Here I switched over to the notebook and ran the code in the various cells. All went well until I got to the cell "In [17]". Then I got two module errors (the first told me I couldn't import spaCy, the second told me that there was "No module named en"). I was sent me back to the terminal twice.

> pip install -U spacy # download and install the package spaCy

> python -m spacy download en # download the module en

If you need likewise to install Jupyter notebooks and the NLTK module, you'll also have to execute the following

> pip install notebook # installs Jupyter's application, invoked above with "jupyter notebook"

> pip install nltk # installs the NLTK platform

Here's an installation guide from the spaCy developers: https://spacy.io/usage/models:
And here's more information about NLTK: https://www.nltk.org
