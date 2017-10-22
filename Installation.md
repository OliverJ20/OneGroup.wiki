## Requirements
### System Requirements
- Linux Operating System (Tested on Debian 9. Should work on most Linux operating systems using systemd).
- `python 3.4+`

### Dependencies
- `Flask`
- `Flask-Mail`
- `CherryPy`
- `Passlib`
- `APScheduler`
- `PyGal`
- `Requests`
- `iptables`

## Installation
Installation is done using python's pip package manager from source
```sh
git clone https://github.com/OliverJ20/OneGroup.git
cd OneGroup
pip3 install .
```
From here, all you need to do is start the service! You may want to perform some configuration first however. Check the [configuration](https://github.com/OliverJ20/OneGroup/wiki/Configuration) page for more information to the configuration options. 

Once you're satisfied with your configuration, run OneGroup using the following command (NOTE: May require root privileges) :
```sh
systemctl start onegroup
```
You may also want to run OneGroup on boot. Using the following command to do so:
```sh
systemctl enable onegroup
```

That's it! From here all you'll need to do is start creating users and distribute keys! Check the [usage](https://github.com/OliverJ20/OneGroup/wiki/Usage) page for more information.