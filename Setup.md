## System requirements

* Supports [Mac](https://github.com/mozilla/iris/wiki/Setup#mac-instructions
), [Windows 7/10 (Professional)](https://github.com/mozilla/iris/wiki/Setup#windows-7--windows-10-instructions
) and [Ubuntu Linux 16.04](https://github.com/mozilla/iris2/wiki/Setup#ubuntu-linux-instructions). 
     - All others are untested, and while they may work, they are not currently supported.
* All instructions assume that Git is already installed.
* Recommended minimum supported screen resolution is 1920 x 1080 for Windows and Linux, default for display (2880 x 1800 for retina Mac and 1440 x 900 for non-retina Mac)
* **Important:** when running Iris, make sure that no Firefox instances are open or visible, including launcher/dock icons not present by default, as these will interfere with Iris itself. Also, keep in mind that when Iris is running, it will be commanding all user input, so don't run it while you are actively working on something else.

<hr>

## Mac instructions:
1. Clone the Iris repo.
```
cd ~
git clone https://github.com/mozilla/iris
```
2. Run the Mac bootstrap script.
```
cd iris2
./bootstrap/bootstrap.sh
```
3. **Restart** your Mac in order for certain libraries to be recognized.
4. In System Preferences, go to Mission Control and change the keyboard shortcut for "Application Windows" to "-", or none.
5. Launch Iris.
```
cd ~/iris
pipenv install
pipenv shell
iris -k
````

NOTE: If your test just starts the Firefox instance and then nothing happens, please have a look in Security Preferences > Security & Privacy > Privacy > Accessibility - you might have to allow your terminal application in the list.

<hr>


## Windows 7 / Windows 10 Professional instructions:

**Note:**<br>
Windows 7 requires [Powershell 5](https://www.microsoft.com/en-us/download/details.aspx?id=34595) and the latest [.NET framework version 4.5](https://www.microsoft.com/en-us/download/details.aspx?id=30653). In addition, please make sure you are using the default theme for the operating system, and not a custom theme such as "Aero," as this is not supported.

1. Launch the terminal.
2. Run the following commands. Note: The script will prompt you to restart the terminal twice. 

```
git clone https://github.com/mozilla/iris
cd iris
bootstrap\bootstrap.sh
```

4. Install project requirements and activate the virtualenv.

```
pipenv install
pipenv shell
```

5. Run Iris.

```
iris -k
```

<hr>

## Ubuntu Linux instructions:
0. Follow instructions below for disabling Keyring.
1. Open Settings > Displays > "Scale for Menu and Title bars:" and verify that it is set to 1.
2. Launch the terminal and run the following commands.
```
cd ~
git clone https://github.com/mozilla/iris
cd iris
./bootstrap/bootstrap.sh
```
Note: This will take around 10 minutes to download, compile, and install dependencies.

3. Run the following commands to complete installation and launch Iris.
```
pipenv install
pipenv shell
iris -k
```
<hr>

## Optional: Install Sikuli

If you have never used Sikuli, it is highly encouraged to visit their [site](http://www.sikulix.com/), download their tools, and experiment, as the concepts that Sikuli uses have greatly inspired Iris and will help in learning.

<hr>

## Optional: PyCharm IDE

You can use any IDE that you are comfortable with, but we recommend [PyCharm](https://www.jetbrains.com/pycharm/). 

<hr>

## Disable System Keyring (Linux)

Some tests covering the save credentials functionality may prompt to enter Keyring password. 
![keyring linux](https://farm9.staticflickr.com/8787/16716456754_309c39513c_o.png)

In order to avoid this dialog in test runs. You must switch Keyring password off manually with your user password. 

To do this follow: 

1. On the Password and Keys panel, right-click on the "Default keyring," and choose "Change Password."
![linux keyring](https://farm8.staticflickr.com/7740/17159959750_ba5b675b00_b.jpg)

2. Leave new password blank.

From now on, you won't be prompted to unlock the default keyring.
