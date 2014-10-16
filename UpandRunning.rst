Quickstart Guide
================
This guide will walk you through the steps to setup a simple instance of Newts running on a single node.

Requirements
------------
To complete the steps in this guide, you will need a Unix-like environment with:

 * Git
 * wget
 * tar
 * sed
 * Maven (>= 3)
 * Java 7 (OpenJDK, Oracle, etc)

Setting up Cassandra
--------------------
Open a new terminal and:

Download and extract Cassandra:
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Substitute ``${version}`` below with the version of Cassandra to download.  The
latest 2.0.x version of Cassandra is recommended (version 2.0.10 at the time of
this writing).

.. code:: sh

    # Terminal 1
    wget http://www.apache.org/dist/cassandra/${version}/apache-cassandra-${version}-bin.tar.gz
    tar xvf apache-cassandra-${version}-bin.tar.gz
    cd apache-cassandra-${version}/

Update the configuration for data and logging:
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
This assumes a *scratch install* of Cassandra in order to test out Newts, so
issue the following commands to modify the config so that data is stored
in the ``/tmp/`` directory.  *Do not do this for a system you intend to run
in production.*

.. code:: sh

    sed -i "s/var\/lib/tmp/g" conf/cassandra.yaml
    sed -i "s/var\/log/tmp/g" conf/log4j-server.properties

Start Cassandra in the foreground:
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
.. code:: sh

    bin/cassandra -f

Setting up Newts
----------------
At this point, if there were no exceptions, Cassandra will be running in the foreground, with log output printed to the console.  Open a new console, and enter the following:

.. code:: sh

    # Terminal 2
    git clone https://github.com/OpenNMS/newts.git
    NEWTSSRC=`pwd`/newts
    
    cd $NEWTSSRC
    mvn package -PsuperJar

This downloads and builds the Newts source, and installs it to your Maven repository (usually ``~/.m2/repository``).

Next, we'll initialize (create the Newts schema), and start the REST endpoint:

.. code:: sh

    # Terminal 2
    cd $NEWTSSRC/rest
    java -jar target/newts-rest-1.0.0-SNAPSHOT.jar init example-config.yaml
    java -jar target/newts-rest-1.0.0-SNAPSHOT.jar server example-config.yaml

*Note:  During initialization, SLF4J may complain about logger implementations, you can safely ignore this.*

*Note:  During Newts server startup, you may see warnings about missing compression libraries from the Cassandra driver, you can safely ignore these.*

Testing
-------
``$NEWTS/rest/samples.txt`` contains samples in the JSON representation that Newts expects.  Importing these samples is a quick way to be sure everything is working.

Import samples:
~~~~~~~~~~~~~~~
.. code:: sh

    # Terminal 3
    curl -D - -X POST -H "Content-Type: application/json" -d @samples.txt http://0.0.0.0:8080/samples

Read samples:
~~~~~~~~~~~~~
.. code:: sh

    curl -D - -X GET 'http://0.0.0.0:8080/samples/%2Flocalhost%2Fchassis%2Ftemps?start=1998-07-09T12:05:00-0500&end=1998-07-09T13:15:00-0500'; echo

Next Steps
----------
Why not try the `Global Summary of Day (weather data) demo`_?

.. _Global Summary of Day (weather data) demo: https://github.com/OpenNMS/newts/blob/master/examples/gsod/README.rst
