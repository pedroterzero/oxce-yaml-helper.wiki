# How to use on Windows:

* Get python3 here: https://www.python.org/downloads/windows/ -- assuming you have 64 bit, https://www.python.org/ftp/python/3.9.4/python-3.9.4-amd64.exe for example
* Install it, **don't forget to select the checkbox to add python to PATH!**

  ![](images/install-python-path.png)
* Open windows command prompt (windows key, then type `cmd`, press enter)
* Install the python yaml extension: `pip install ruamel.yaml`

  ![](images/install-yaml-1.png)
  ![](images/install-yaml-2.png)
* Download and unpack [memmaker's rultools](https://openxcom.org/forum/index.php/topic,8003.0.html) to `c:\rultools`
* Go to your mod's ruleset directory (i.e. `c:\mods\UNEXCOM\Rulesets`)
* Now execute this command: `c:\rultools\rul2csv.py "items:power,costBuy,costSell" LaserWeapons_UNEXCOM.rul`

  ![](images/rul2csv-1.png)
* You should then see the CSV output for that ruleset:

  ![](images/rul2csv-2.png)
* To save it to a file, add `> LaserWeapons_UNEXCOM.csv` at the end of the previous command. This saves it to that file:

  ![](images/rul2csv-write-1.png)
* Open it in notepad (or excel, or whatever) to see what it looks like:

  ![](images/rul2csv-write-3.png)

## Questions

### How do I get more fields into the CSV?
By editing this command:

```
c:\rultools\rul2csv.py "items:power,costBuy,costSell" LaserWeapons_UNEXCOM.rul
```

The second rule defines the fields that you want to see in the csv. Just add what you want, separated by commas