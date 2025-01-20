>⚠️ Python commands may differ depending on operating system.
# Preparing environment
Install required Python modules:
```
pip3 install -r requirements.txt
```
Run setup script:
```
python3 setup.py
```
Download [Firefox webdriver](https://github.com/mozilla/geckodriver/releases) and extract to project directory if necessary.

# Login
If your service require login (based on web scraping), then you need to login and save your session first.

Example command:
```
python3 login.py facebook fb
```
After logging in your session will be saved under name `fb`, which you will use later during scanning.

# Calibration
Web scraping based services also require calibration, i.e. locating individual elements on the page so that the driver can correctly get the data.

Example command:
```
python3 calibration.py username facebook fb
```
This command is going to perform calibration on `facebook` service using `fb` session on `username` user. For a successful calibration, please choose a user with all required elements visible on his page. After running the command, follow instructions displayed in the terminal.
