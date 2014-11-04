Using the Java API
==================

Configuring Maven
~~~~~~~~~~~~~~~~~
Add the following dependency to your ``pom.xml``:

.. code:: xml

   <dependency>
     <groupId>org.opennms.newts</groupId>
     <artifactId>newts-cassandra</artifactId>
     <version>1.0.0</version>
   </dependency>

Additionally, if you wish to enable search lookups and indexing, add the
following as well:

.. code:: xml

   <dependency>
     <groupId>org.opennms.newts</groupId>
     <artifactId>newts-cassandra-search</artifactId>
     <version>1.0.0</version>
   </dependency>

Creating Schema
~~~~~~~~~~~~~~~
Newts modules register any Cassandra schema they require using the Java
ServiceLoader_ mechanism.  You can use a ServiceLoader_ to discover these
schemas, and the ``org.opennms.newts.cassandra.SchemaManager`` class to
apply them to a running Cassandra cluster.  For example:

.. code:: java

   // Find all registered instances of Schema.class
   ServiceLoader<Schema> schemas = ServiceLoader.load(Schema.class);

   // Create each discovered schema
   try (SchemaManager m = new SchemaManager(keyspace, host, port)) {
       for (Schema s : schemas)
           m.create(s, true);
   }

Important Note on Keyspaces!
----------------------------
If necessary (if an existing keyspace does not exist), these schemas
will create a keyspace using Cassandra's ``SimpleStategy`` and a replication
factor of 1 (read: no replication).  For all but the most trivial of test
installs, *this is probably not what you want*.  Therefore, you can either
a) create_ your keyspace beforehand, or b) alter_ the automatically generated
one after the fact.

See Also
~~~~~~~~
The `Java API Reference`_.


.. _ServiceLoader: http://docs.oracle.com/javase/7/docs/api/java/util/ServiceLoader.html
.. _create: https://cassandra.apache.org/doc/cql3/CQL.html#createKeyspaceStmt
.. _alter: https://cassandra.apache.org/doc/cql3/CQL.html#alterKeyspaceStmt
.. _Java API Reference: https://github.com/OpenNMS/newts/wiki/JavaAPI
