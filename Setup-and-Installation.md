Please scroll to the version number you're using

Note: Version Beta 1.0 was removed due to it containing some sensitive information. I re-uploaded Beta 1.1 and labelled it the same way as Beta 1.1 was labelled, but the file .py file *no longer exists*

# Version Beta 1.1
To set up this version of cherub, you'll python 3.7.3 or higher, and you'll need to install the following dependencies (some aren't referenced anywhere other than the first few lines, but are necessary to run anyways):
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


# Versions 1.0+
### Windows
Follow the steps on [this page](https://github.com/Jumpyvonvagabond/cherub-public/wiki/Creating-a-Google-API-Token-and-User,-and-setting-up-a-spreadsheet).

1. Download and unzip discord-data-collection.zip or cherub.zip
1. Run setup.exe
1. Run discord-data-collection.exe
### OS X or Linux
Follow the steps on [this page](https://github.com/Jumpyvonvagabond/cherub-public/wiki/Creating-a-Google-API-Token-and-User,-and-setting-up-a-spreadsheet).

Download the source code for the release you're using
Install the following modules:
- gspread
- oauth2client
- discord
- datetime
Do this using:

`pip3 install`

followed by the module name

Run setup.py

Run discord-data-collection.py