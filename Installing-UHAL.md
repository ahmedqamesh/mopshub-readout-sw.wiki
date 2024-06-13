# [Installing  UHAL from a source](https://ipbus.web.cern.ch/doc/user/html/software/install/compile.html):
By default, uHAL will build the Python bindings using whichever Python installation is accessed through the python command/alias. 
## Installation
 Python 3.6.8 is used here (/usr/bin/python3)
 Compiling and installing from source
Instructions

------------
1.**Install the prerequisites**, 
  * **CentOS7**: System version of BOOST, pugiXML & Erlang:
```
sudo yum -y install make rpm-build git-core erlang gcc-c++ boost-devel pugixml-devel python-devel python3-devel
``` 

2. **Checkout from git and compile**
The uHAL Python bindings can be built against a specific Python installation by setting the PYTHON makefile variable to point to the corresponding python command when running make
``` 
git clone --depth=1 -b v2.8.9 --recurse-submodules https://github.com/ipbus/ipbus-software.git
cd ipbus-software
make PYTHON=/usr/bin/python3.6
``` 
3. **Install the software**
	If you’re using an RPM-based linux distribution (e.g. red hat / CentOS), then create and install the RPMs, as follows:
``` 
sudo make cleanrpm
make rpm PYTHON=/usr/bin/python3.6
sudo yum localinstall `find . -iname "*.rpm"`
``` 
By default, sudo make install will install uHAL and the ControlHub within /opt/cactus; if you want to install the files in another directory

4. **Set the environment:**
open the bashrc file `gedit ~/.bashrc` then:
``` 
export LD_LIBRARY_PATH=/opt/cactus/lib:$LD_LIBRARY_PATH
export PATH=/opt/cactus/bin:$PATH
```
# Eclipse Installation
1. Eclipse needs a Java runtime environment (JRE).
- **Windows**: It is recommend to use the Eclipse 32-bit version, even on a 64-bit machine. Since Eclipse 64-bit needs JRE 64-bit and Oracle JRE 64-bit does not provide automatic updates (Check the Info available at Java Installation Page)
- **Linux**:<br /> 
- 
a. **Ubuntu**
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt update
sudo apt-get update
sudo apt-get install default-jre

```
  b. **CentOS7**
```
yum -y update
yum install java-1.8.0-openjdk
```
2. Download the Eclipse installer from Eclipse Homepage and choose Eclipse for C/C++ developers during installation. 
## Installing PyDev plugin
1. Open Eclipse
2. Click on Help → Install New Software . Press add and fill the form (name = PyDev, location = http://pydev.org/updates):
![PyDev](uploads/64f3bc49396ba1728e53f2f375c26258/PyDev.jpg)
3. Select PyDev and install (accept license agreement and trust the certificate).
4. Add PyDev perspective to Eclipse and select it. The button is located in the upper rigt corner:
![Perspective](uploads/09f60136c04098dbe316b8971fcc28b4/Perspective.jpg)
5. Goto Window → Preferences → PyDev → Interpreters→ Python Interpreter and press new.
![AnacondaSetup1](uploads/a0ffc74cf0749ba1fb4d6b37695ba806/AnacondaSetup1.png)
6.Select the Python executable in /home/miniconda/bin/ on Linux or c:\Miniconda\ on Windows (optionally use the Miniconda/env// folder if you are using Miniconda environments) and press the OK button.
## Configuring the Interpreter 
## Add the shared libraries
To enable the debugger to load your shared libraries, trying to set LD_LIBRARY_PATH will fail. However the CDT plugin provides a Shared Libraries list for this purpose
1. Run menu -> Debug Configurations ...
2. in the configuration dialog
`your project -> Debugger tab -> Shared Libraries tab`

# Installing required packages
```
sudo /usr/bin/python3 -m pip install pyqt5-tools
/usr/bin/python3 -m pip install PySide2
```