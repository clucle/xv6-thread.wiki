# Simple Unix Shell
This is Simple Unix Shell like /bin/sh

## Install
### Ubuntu Linux

```shell
$ git clone https://hconnect.hanyang.ac.kr/2018_ELE3021_12783/2018_ELE3021_2014005123.git
$ make
```

## Usage Manual

 - Interactive Mode : ./shellfilepath/shell

```sh
$ ./shellfilepath/shell
```

  - Batch Mode : ./shellfilepath/shell ./batchfilepath/batchfile

```sh
$ ./shellfilepath/shell ./batchfilepath/batchfile
```
  
  ***If arguments length > 2 err***
 > Err : Too many argument

 > shell mode : usage ./shell

 > batch mode : usage ./shell [batchfile]

# Features
Read commands line by Line before reaching EOF, end of line change '\n' to '\0', and be arguments ExecuteCommandLine.

***Length of one line should be smaller than 1024***

ExecuteCommandLine parsed line by ';'. It may show multi commands, and their sequence is arbitrary

but ***Number of arguments are smaller than 20.***

Then, commands be argument ExecuteCommand.
ExecuteCommand have 2 kind of works
1. Execute General Command
    General command will be execute by forked process
2. Execute Exception Command
    cd, quit will be execute by origin process

# Exit state
when command is EOF or (command is quit) exit program.

# Error state
when command failure, print error msg and maintain shell
 > prompt> kkk

 > No such file or directory

 > prompt> [input]
