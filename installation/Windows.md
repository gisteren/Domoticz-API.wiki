## Prerequisites
To install the DomoticzAPI on Windows, `pip` is required. To install this:

* Download [get-pip.py](//bootstrap.pypa.io/get-pip.py) to a folder on your computer.
* Open a command prompt and navigate to the folder containing get-pip.py.
* Run the following command:

```
python get-pip.py
```

You should see output similar to the following:

```
Collecting pip
  Downloading https://files.pythonhosted.org/packages/d8/f3/413bab4ff08e1fc4828dfc59996d721917df8e8583ea85385d51125dceff/pip-19.0.3-py2.py3-none-any.whl (1.4MB)
    100% |████████████████████████████████| 1.4MB 6.6MB/s
Collecting wheel
  Downloading https://files.pythonhosted.org/packages/96/ba/a4702cbb6a3a485239fbe9525443446203f00771af9ac000fa3ef2788201/wheel-0.33.1-py2.py3-none-any.whl
Successfully installed pip-19.0.3 wheel-0.33.1
```

To check the correct installation:

```
python -m pip help
```

Pip is successfully installed!

## Installation
Now install the Domoticz-API
```
python -m pip install git+git://github.com/Xorfor/Domoticz-API.git
```

## Update
```
python -m pip install git+git://github.com/Xorfor/Domoticz-API.git --upgrade
```

## Remove
To remove the DomoticzAPI package:
```
python -m pip install git+git://github.com/Xorfor/Domoticz-API.git
```