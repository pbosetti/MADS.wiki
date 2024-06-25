# Linux Local Hub

## vscode 
Install vscode

Install gitgraph 

## Docker 
In Terminal, Copy information from docs.docker for Ubuntu install 
Sudo …

Step 1
Step 2

Control shift b
Step 3 to verify

Next Steps

Create a docker group 
Add your user (current one)
Add automatic start up

Log out and log in (keyboard qwerty)

## Mongo DB

Docker Mongo (Database in Mads) - copy text in terminal

Install Mongo Compass in Linux from website using Ubuntu

Sudo dpkg -i Downloads/mongo….(tab) - It unpack and install Compass

Open Compass and connect local database

Reconnect

In terminal docker ps -a 
Docker start mads0mongo 
Docker ps (to be if it is running)

Intel Internet - Local one
Realtek internet - Outside

## Clone repositories

Connect to Github with account

### MADS repository

In terminal : Sudo apt install 

Autorize coping with a code in webpage

Gh mkdir Devel && cd Devel repo clone annacarlaaraujo/MADS

Gh repo clone annacarlaaraujo/Madsplugin

Sudo apt install build-essential cmake cmake-curses-gui clang libmosquitto-dev libmosquitopp-dev openssl

Sudo update-alternatives - - all

Choose clang or standard

Cd MADS 

Ccmake —BBuild 

Configure

Select enter to change the install prefix -> /usr/local 

Select Mads-enable : Logger and press c to configure

e. Exit
G. 

Cmake —build build -j8

For not install all again, ccmake -Bbuild -> choose Fetchcontente_fully_disconnected ON skip_external ON
Sudo cmake  — - build build -t install

Type : Mads 

And all commands are available

To run all the time (activate service) : 

Sudo mads service broker broker 

Sudo systemctl enable mads-broker.service

Sudo systemctl status mads-broker.service

Sudo systemctl start mads-broker.service

Sudo mads service logger logger 

Sudo systemctl enable mads-logger.service

Sudo systemctl status mads-logger.service

Sudo systemctl start mads-broker.service

Sudo cmake - - build build -t package -> this create the zip file that we can use in Linux as local user (logger, broker, ..)

### Mads Plugin

Clone with gh the mads plugin repository

Ccmake -Bbiuld 

Config 

Sudo apt install libcurl4-openssl-dev 

Cmake -build build 

Ccmake :  Fetchcontent_fully_disconnected ON , 

Config

Cmake - - build build -j 8

Cake -build build -t install

Ls /usr/local/lib -> where the plugins are 

Mads source clock.plugin -p 500 -> run plugin and set 500 ms for frequence rate 






















 

