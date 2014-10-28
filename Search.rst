Search
======

If so enabled, Newts can perform search indexing of resources and
metrics name.

Indexing
~~~~~~~~

Irrespective of API, resources are objects with a string ``id`` member,
and an associate array called ``attributes``.

.. code:: python

   {
     'id' : '/web.example.com/traffic/eth0',
     'attributes' : { 'platform': 'linux', 'category': 'server' }
   }

During the indexing process, Newts will tokenize the ``id`` member by
splitting on the colon character (``:``), and index the resulting sequence.
Additionally, each of the key/value pairs of ``attributes`` are indexed as
individual terms.
   
Searching
~~~~~~~~~

Newts implements a subset of the `Lucene Query Syntax`_.  At the time of
this writing, that subset is as follows:

Fields
------

When performing a search, you can specify a field or use the default
(catch-all).  When specifying the field name, separate it from the term value
using a colon (``:``).  For example::

  platform:windows


Boolean Operators
-----------------

OR
+++
At the time of this writing, ``OR`` is the only supported boolean operation,
it is the default, and always implicit.  *Use of the OR keyword is not
yet supported.*

Example::

  platform:windows server


.. _Lucene Query Syntax: http://lucene.apache.org/core/2_9_4/queryparsersyntax.html
