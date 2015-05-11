You can learn how to use some of the HPG Pore most important features in this 5-minutes tutorial. It is assumed that you have HPG Pore installed, otherwise please visit the section [Download and building](Download-and-building).

To run this worked example you also need:

* A small FAST5 dataset: [test_fast5.tar.gz](datasets/test_fast5.tar.gz)

#### Preparing the environment

Create a folder and download there the compressed FAST5 dataset and human chromosome, then uncompress this file:

    mkdir tutorial
    cd tutorial
    tar zxvf test_fast5.tar.gz

HPG Pore script, jar and dynamic library are assumed to be in the same directory than data in this tutorial, so copy it into the folder. Now you should have these files:

    test_fast5
    hpg-pore.sh
    hpgpore.jar
    libhpgpore.so

HPG Pore runs both a) on a local environment, i.e., a single computer with a local or distributed POSIX file system, and b) on a Hadoop environment, a cluster of computers that implements the map-reduce paradigm.

The table below lists the available HPG Pore's commands and the environment (local or Hadoop) where it can run.

| HPG Pore command |  Local  | Hadoop |
|------------------|---------|--------|
| stats            |   yes   |  yes   |
| events           |   yes   |  yes   |
| squiggle         |   yes   |  yes   |
| fasta            |   yes   |  yes   |
| fastq            |   yes   |  yes   |
| import           |   no    |  yes   |
| export           |   no    |  yes   |
| fast5names       |   no    |  yes   |

To see all available commands and parameters, type:

    ./hpp-pore.sh -h


#### Running on a local environment



#### Running on a Hadoop environment