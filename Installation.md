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
Once you’ve confirmed that Python is correctly installed, you can proceed with installing Pip.
Download [get-pip.py](//bootstrap.pypa.io/get-pip.py) to a folder on your computer.
Open a command prompt and navigate to the folder containing get-pip.py.
Run the following command:
```python get-pip.py```
Pip is now installed!

## Remove

To remove the DomoticzAPI package:

`sudo pip3 uninstall DomoticzAPI -y`