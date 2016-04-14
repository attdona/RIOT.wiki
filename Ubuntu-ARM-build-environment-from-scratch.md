## ARM developmen setup for Ubuntu (14.04) ## 

After a fresh installation of Ubuntu upgrade the system:

    > sudo apt-get update
    > sudo apt-get upgrade

If you notice the error:


    loader module file '/usr/lib/x86_64-linux-gnu/gdk-pixbuf-2.0/2.10.0/loaders.cache': No such file or directory
    
    This likely means that your installation is broken.
    Try running the command
      gdk-pixbuf-query-loaders > /usr/lib/x86_64-linux-gnu/gdk-pixbuf-2.0/2.10.0/loaders.cache
    
take the following steps:

    > sudo apt-get install libgdk-pixbuf2.0-dev
    > sudo su
    # gdk-pixbuf-query-loaders > /usr/lib/x86_64-linux-gnu/gdk-pixbuf-2.0/2.10.0/loaders.cache

a suggested but not mandatory option is to install the synaptic package manager

    > sudo apt-get install synaptic

Install git:

    > sudo apt-get install git

### gcc cross compiler ###

For installing arm-gcc follow these [instructions](https://launchpad.net/~team-gcc-arm-embedded/+archive/ubuntu/ppa):

Step1: Inside Ubuntu, open a terminal and input
       "sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa"

Step2: Continue to input
       "sudo apt-get update"

Step3: Continue to input to install toolchain
       "sudo apt-get install gcc-arm-embedded"

### openocd ###

### Eclipse ###

Eclipse needs java:

    > sudo add-apt-repository ppa:webupd8team/java
    > sudo apt-get update
    > sudo apt-get install oracle-java8-installer

Download and extract [Eclipse IDE for C/C++ Developers](https://eclipse.org/downloads/)


