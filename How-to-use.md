## Basic recipes

The following recipes demonstrate some of the capabilities of the DomoticzAPI library. Please note that all recipes are written assuming Python 3.

* [Importing DomoticzAPI](#importing-domoticzapi)
* [Server](#server)

### Importing DomoticzAPI
In Python, libraries and functions used in a script must be imported by name at the top of the file, with the exception of the functions built into Python by default.

For example:

```python
>>> import DomoticzAPI
```

Now `DomoticzAPI` is available directly in your script:

```python
>>> print(DomoticzAPI.VERSION)
```

Alternative you can use a local name (alias) for this library:

```python
>>> import DomoticzAPI as dom
```

Now `dom` is available in your script:

```python
>>> print(dom.VERSION)
```

### Server
The first thing we need to do is to connect to a Domoticz server:

```python
import DomoticzAPI as dom

def main():
    server = dom.Server()
    print(server)

if __name__ == "__main__":
    main()
```

In this case we connect to a Domoticz server installed on the same system/computer installed as this script. In case you want to access a Domoticz server on another system/computer, you can use:

```python
import DomoticzAPI as dom

def main():
    server = dom.Server(address="192.168.0.10")
    print(server)

if __name__ == "__main__":
    main()
```

or, if you specified an other port:

```python
import DomoticzAPI as dom

def main():
    server = dom.Server(address="192.168.0.21", port="8081")
    print(server)

if __name__ == "__main__":
    main()
```

You can also connect to multiple servers at the same time

```python
import DomoticzAPI as dom

def main():
    server1 = dom.Server(address="192.168.0.10")
    server2 = dom.Server(address="192.168.0.11")
    print(server1)
    print(server2)

if __name__ == "__main__":
    main()
```
