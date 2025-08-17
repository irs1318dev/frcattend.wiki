Much of this stuff is specified in the Google Python Style Guide (https://google.github.io/styleguide/pyguide.html)

### 1. Only import modules or packages. For example:
```python
# BAD
from textual.widgets import Label

# GOOD
from textual import widgets
...
my_label = widgets.Label("A Label!")
```
EXCEPTION: Python's typing module.

### 2. Every module, class, method, and function gets a docstring.
* First line of docstring is a one-line summary, ending with a period.
* Use imperative mode for first line in methods and functions.
* If additional lines needed, separate from first line with a blank line.

### 3. Max line length is 88 characters. Almost no exceptions.
* The best way to avoid exceeding max line length is to activate the ruler in VS Code. See https://www.kindacode.com/article/how-to-customize-vertical-rulers-in-vs-code. Put a ruler at 88 characters.
EXCEPTION: Almost no exceptions. See Google Python Style Guide.


