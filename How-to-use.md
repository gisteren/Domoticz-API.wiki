## How to use

### Basic recipes

The following recipes demonstrate some of the capabilities of the DomoticzAPI library. Please note that all recipes are written assuming Python 3.

#### Importing DomoticzAPI
In Python, libraries and functions used in a script must be imported by name at the top of the file, with the exception of the functions built into Python by default.

For example:

```python
>>> import DomoticzAPI
```

Now `DomoticzAPI` is available directly in your script:

```python
>>> print(DomoticzAPI.VERSION)
```

Alternative you can use a local name for this library:

```python
>>> import DomoticzAPI as dom
```

Now `dom` is available in your script:

```python
>>> print(dom.VERSION)
```
