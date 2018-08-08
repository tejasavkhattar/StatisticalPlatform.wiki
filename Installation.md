To the best of my knowledge, this will be the only page you'd ever require to install Statistical Platform right from scratch. This script also believes to be a foolproof setup to have Statistical Platform onto your system. In case if you run into some problems, feel free to raise an issue.

Make sure you have python 3 installed on your system before proceeding. Open a terminal on your system and follow these steps

If you have  R, Nodejs, Node, npm, pip and virtualenv already installed on your computer feel free to skip these steps.
* Install R
```
$ sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9
$ sudo add-apt-repository 'deb [arch=amd64,i386] https://cran.rstudio.com/bin/linux/ubuntu xenial/'
$ sudo apt-get update
$ sudo apt-get install r-base
```
* Install curl
```
$ sudo apt-get install curl
```

* Install Nodejs and npm
```
$ curl -sL https://deb.nodesource.com/setup_8.x -o nodesource_setup.sh
$ sudo bash nodesource_setup.sh
$ sudo apt-get install nodejs
```
* Install pip
```
$ sudo apt-get install python3-pip
```
* Install virtualenv
```
$ sudo pip3 install virtualenv 
```

Installing R packages
* We'll install packages from the interactive shell, but before we do, we'll need to install these system dependencies:
```
$ sudo apt-get install build-essential libcurl4-gnutls-dev libxml2-dev libssl-dev libapparmor-dev libprotobuf-dev protobuf-compiler

```
* Start R interactive shell:
```
$ sudo -i R
```
* Install devtools package
```
> install.packages("devtools")
```
* Install jsonlite package
```
> install.packages("jsonlite")
```
* Install fpc package
```
> install.packages("fpc")
```
* Install factoextra package [Note: This will take time ]
```
> install.packages("factoextra")
```
* Install mclust package
```
> install.packages("mclust")
```
* Install ggfortify package
```
> install.packages("ggfortify")
```
* Install e1071 package
```
> install.packages("e1071")
```
* Install opencpu package
```
> install.packages("opencpu")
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
