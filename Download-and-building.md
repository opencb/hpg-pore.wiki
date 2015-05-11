## Download
In order to download the project from the GitHub repository, you need to install _**git**_ in your system.
* To install _**git**_ in Ubuntu and Debian systems, run:
    `apt-get install git`

* To install _**git**_ in Centos and Fedora systems, run:
    `yum install git`

Once _**git**_ installed, you download the project by by invoking the following _git_ commands:

    git clone https://github.com/opencb/hpg-pore.git
    cd hpg-pore


## Building
For a HPG Pore's stable version, choose the git branch _master_, both for hpg-pore. The branch _develop_ contains the most recent HPG Pore version.

    git checkout master

To build the HPG Aligner application you need to install in your system:

* Java
* Maven
* gcc


Finally, use the script _**build.sh**_ to build the HPG Pore application:

    ./build.sh

If the compilation succeeds, it will create the Java package hpg-pore.jar and the C native dynamic library hpgpore.so in the current directory:

    hpg-pore-0.1.0-jar-with-dependencies.jar
    libhpgpore.so

In addition, the script _**clean.sh**_ removes the generated files after building the HPG Pore (including the files .jar and .so):

    ./clean.sh
