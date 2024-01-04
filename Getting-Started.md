# Install

## Pre-built Windows binary

Download the pre-built ikabot binary for Windows from the ikabot.zip file for a specific version [here](https://github.com/physics-sp/ikabot/releases)!

## Using pip

```
python3 -m pip install --user ikabot
```
On Linux, access the main menu with `ikabot`. On Windows, use: `python3 -m ikabot`

# Requirements

In order to install and use ikabot, ensure that Python3 and pip are installed. Additionally, on Linux, you may need to install `gcc` and `python3-dev`.

## Python3 Installation

-   **Windows:**

    -   To install Python3 on Windows, visit the [official website](https://www.python.org/downloads/windows/), or install it in the Windows App Store.

-   **Unix:**

    -   It is probably installed by default in your system.  
        To check if it is installed by default, just run `python3 --version`.  
    -   If it is not installed, visit the [official website](https://www.python.org/) 

# Notice

## Pip
It is a tool to install python packages.  
To check if it is installed by default, just run `python3 -m pip -V`.  
To install it, you must download the _get-pip.py_ file from [this page](https://pip.pypa.io/en/stable/installing/) and run `python3 get-pip.py`.  

Or, in Linux, you can just excecute:
```
curl https://bootstrap.pypa.io/get-pip.py
sudo python3 get-pip.py
rm get-pip.py
```

# Build from sources

If you want to have the lastest features, install from sources:
```
git clone https://github.com/physics-sp/ikabot
cd ikabot
python3 -m pip install --user -e .
```
Any change you make to that directory now will be reflected once you run _ikabot_ using the command `python3 -m ikabot`

Alternatively, if you simply wish to install _ikabot_ from github without creating a specific directory for it and without installing git, you can do so using the following one-liner:
```
python3 -m pip install https://github.com/physics-sec/ikabot/archive/refs/heads/master.zip
```

# Uninstall

```
python3 -m pip uninstall ikabot
```

# Using docker

First, build the container
```
docker build -t <name> .
```
Then, run it using
```
docker run -it <name>
```
In order to keep the processes running, detach from the container using `CTRL-p + CTRL-q`. If you want to open the menu again, just attach to the running container. The menu wont show up again, but you can select the request number, because its still running.


# Telegram

Some features (such as alerting attacks) are communicated to you via Telegram messages.  
Setting this up is highly recommended, since it allows you to enjoy all the functionality of _ikabot_.  
To configure this, you just need to enter the token of the Telegram bot you are going to use  

## Create your Telegram bot

You will need to create your own Telegram Bot. To do that, talk to `@BotFather` on Telegram, send `/newbot` and choose the name of your bot.  
Make sure to first talk to your new bot and type in `/start` before entering the token into _ikabot_.  
You can find more information about the bot creation process here : `https://core.telegram.org/bots#3-how-do-i-create-a-bot`

## Enter the Telegram bot's token

Once you have your new bot token, go to `Options / Settings`, then `Enter the Telegram data` and enter it.  
**Do not share this token with others!**


# Pre-defined input

You can run ikabot with command line arguments to make it automatically run a task with pre-determined input.  
An example of running the login daily function with predetermined input is:  
```bash
python3 -m ikabot [email] [password] [account number] 7 0
```
Interactivity is returned to the user as soon as the list of pre-determined input arguments is exhausted, allowing _ikabot_ to be run like so:  
```bash
python3 -m ikabot [email] [password]
```
**Take into account that running _ikabot_ with pre-determined input will leave your username and password in the command line history**  
