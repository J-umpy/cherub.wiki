# Instructions
Choose either SQLite (preferred method) or Google Sheets


## SQLite Branch

### Requirements
**Windows**
- None, just download and run it

**OS X & Linux**

- [SQLite 3.32](https://www.sqlite.org/download.html)
- [Python 3.7.6](https://www.python.org/downloads/release/python-376/)
- [Discord.py v1.6](https://github.com/Rapptz/discord.py/releases/tag/v1.6.0)
- Run discord-data-collection.py



***



## Google Sheets Branch
This branch exists for educational purposes only, and this guide is for reverse-engineering purposes only. Please do not use the Google Sheets Branch, as it violates Discord ToS
### Version Beta 1.1
To set up this version of cherub, you'll need Python 3.7.3 or higher, and you'll need to install the following dependencies (some aren't referenced anywhere other than the first few lines, but are necessary to run anyways):
- gspread
- oauth2client
- discord
- datetime

In order to install these on Windows, use the following command:
`pip install` 

followed by the module name

On OSX or Linux use:
`pip3 install`

followed by the module name

Follow the steps on [this page](https://github.com/Jumpyvonvagabond/cherub-public/wiki/Creating-a-Google-API-Token-and-User,-and-setting-up-a-spreadsheet).

Create a file called setup.json and format it like this

`{"discordtoken": "your discord bot's token", "link": "the link you made during the setup of the google sheet, for your graph", "prefix": "the prefix you want to use"}`

You can alternatively just use setup.py or setup.exe from the later versions


### Versions 1.0+
**Windows**

Follow the steps on [this page](https://github.com/Jumpyvonvagabond/cherub-public/wiki/Creating-a-Google-API-Token-and-User,-and-setting-up-a-spreadsheet).

1. Download and unzip discord-data-collection.zip or cherub.zip
1. Run setup.exe
1. Run discord-data-collection.exe

**OS X or Linux**

Follow the steps on [this page](https://github.com/Jumpyvonvagabond/cherub-public/wiki/Creating-a-Google-API-Token-and-User,-and-setting-up-a-spreadsheet).

Download the source code for the release you're using
Install the following modules:
- gspread
- oauth2client
- discord
- datetime

Do this using:

`pip3 install` followed by the module name

Run setup.py

Run discord-data-collection.py