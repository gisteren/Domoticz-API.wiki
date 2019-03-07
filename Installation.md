## Installation

### Raspberry Pi
To install the DomoticzAPI package:

```
$ git clone https://github.com/Xorfor/Domoticz-API.git
$ cd Domoticz-API
$ sudo pip3 install .  -t /usr/lib/python3.5
```

This last command will install the DomoticzAPI in a directory, which is in the path for Domoticz Python plugins. It gives you:

```
Processing /home/pi/Domoticz-API
Building wheels for collected packages: DomoticzAPI
  Running setup.py bdist_wheel for DomoticzAPI ... done
  Stored in directory: /root/.cache/pip/wheels/99/5b/73/9b10b9792f8f6aa476532b48f118786bcbc700e64a7d38d685
Successfully built DomoticzAPI
Installing collected packages: DomoticzAPI
Successfully installed DomoticzAPI-0.7.0b0
```
Cleanup:
```
$ cd ..
$ rm Domoticz-API -rf
```
### Windows
#### Installing Pip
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
Installing collected packages: pip, wheel
  Found existing installation: pip 18.0
    Uninstalling pip-18.0:
      Successfully uninstalled pip-18.0
  The script wheel.exe is installed in 'C:\Users\arnou\AppData\Local\Programs\Python\Python36-32\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed pip-19.0.3 wheel-0.33.1
```

Pip is now installed!

## Remove

To remove the DomoticzAPI package:

`sudo pip3 uninstall DomoticzAPI -y`