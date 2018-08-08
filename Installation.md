To the best of my knowledge, this will be the only page you'd ever require to install Statistical Platform right from scratch. This script also believes to be a foolproof setup to have Statistical Platform onto your system. In case if you run into some problems, feel free to raise an issue.

Make sure you have python 3.6 installed on your system before proceeding. Open a terminal on your system and follow these steps

If you have  R, Nodejs, npm, pip and virtualenv already installed on your computer feel free to skip these steps.
* Install R
```
$ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
$ sudo add-apt-repository 'deb [arch=amd64,i386] https://cran.rstudio.com/bin/linux/ubuntu xenial/'
$ sudo apt-get update
$ sudo apt-get install r-base
```
* Install Nodejs and npm
```
$ sudo apt-get update
$ sudo apt-get install nodejs
$ sudo apt-get install npm
```
* Install pip
```
$ sudo apt-get install python3-pip
```
* Install virtualenv
```
$ sudo pip3 install virtualenv 
```

Creating a python virtual environment for this specific project.
* Navigate to the location where you want to create the virtual environment(venv is the name of environment you can change it) and then 
```
$ virtualenv venv
```
* Activate the environment
```
$ source venv/bin/activate
```
