You can learn how to use some of the HPG Pore most important features in this 5-minutes tutorial. It is assumed that you have HPG Pore installed, otherwise please visit the section [Download and building](Download-and-building).

To run this worked example you also need:

* A small FAST5 dataset: [test_fast5.tar.gz](datasets/test_fast5.tar.gz)

#### Preparing the environment

Create a folder and download there the previous compressed FAST5 dataset, then uncompress this file:

    $ mkdir tutorial
    $ cd tutorial
    $ tar zxvf test_fast5.tar.gz

HPG Pore script, jar and dynamic library are assumed to be in the same directory than data in this tutorial, so copy it into the folder. Now you should have these files:

    test_fast5
    test_fast5.tar.gz
    hpg-pore-0.1.0-jar-with-dependencies.jar
    libhpgpore.so
    hpg-pore.sh
    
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

    $ ./hpp-pore.sh -h

    Usage: hpg-pore.sh COMMAND
           where COMMAND is one of:

      stats        explore Fast5 reads by computing statistics and plotting charts
      squiggle     plot the measured signal for a given Fast5 read
      events       extract events in text file for a given Fast5 read
      fastq        extract the sequences in Fastq format for a set of Fast5 reads
      fasta        extract the sequences in Fasta format for a set of Fast5 reads
      fast5names   extract all Fast5 names stored in the HDFS Hadoop file

    Previous commands can run both on a local system and on a Hadoop environment (for the latter, use the option --hadoop.
    Before executing those commands on a Hadoop environment, you must copy your Fast5 files to the Hadoop file system by running the command:

      import    copy the Fast5 files into the Hadoop environment (a HDFS Hadoop file)

    To get back your Fast5 files imported to the Hadoop environment, use the command:e Hadoop file system by running the command:

      export        copy back your Fast5 files in the local filesystem from the Hadoop environment

    Other commands:

      version   print the version
      help      print this help

    Most commands print help when invoked w/o parameters.

#### Running on a local environment



#### Running on a Hadoop environment