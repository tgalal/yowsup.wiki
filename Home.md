# yowsup

yowsup is a python library that enables building applications that can communicate with WhatsApp users.
The project started as the protocol engine behind [Wazapp for Meego](https://wiki.maemo.org/Wazapp) and
[OpenWA for BB10](https://www.lowyat.net/2013/5896/try-this-openwhatsapp-for-blackberry-10/). Now as a standalone
library it can be used to power any custom WhatsApp client.

Here is what you need to read to get started with yowsup (or [jump to installation](#Installation)) :

 * **[yowsup's architecture](https://github.com/tgalal/yowsup/wiki/Architecture)**
 * **[Create a sample app](https://github.com/tgalal/yowsup/wiki/Sample-Application)**
 * **[yowsup-cli](https://github.com/tgalal/yowsup/wiki/yowsup-cli)**

#### Installation
 - Requires Python 2.6-3.7
 - Required Python packages: `python-dateutil`, `python-axolotl>=0.1.39`, `six==1.10`, `consonance`
 - Required Python packages for yowsup-cli: `argparse`

Install using pip:
```
pip install yowsup
```
or using setup.py:
```
python setup.py install
```