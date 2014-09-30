REST API
========

.. contents:: Table of Contents

Writing
~~~~~~~
+----------------------+-----------------------------------------------------+
| **Description**      | Persist new samples                                 |
+----------------------+-----------------------------------------------------+
| **URL**              | ``/samples``                                        |
+----------------------+-----------------------------------------------------+
| **Method**           | ``POST``                                            |
+----------------------+-----------------------------------------------------+
| **URL Params**       | (none)                                              |
+----------------------+-----------------------------------------------------+
| **Data Params**      | Method takes as input, a JSON array of sample       |
|                      | objects.                                            |
|                      |                                                     |
|                      | .. code:: javascript                                |
|                      |                                                     |
|                      |   [                                                 |
|                      |     {                                               |
|                      |       'resource': [object],                         |
|                      |       'timestamp': [milliseconds],                  |
|                      |       'metric': [string],                           |
|                      |       'type': [string],                             |
|                      |       'value': [numeric],                           |
|                      |       'attributes': [associative array]             |
|                      |     }                                               |
|                      |     ...                                             |
|                      |   ]                                                 |
|                      |                                                     |
|                      | *Note: the type attribute is one of: COUNTER or     |
|                      | GAUGE.*                                             |
|                      |                                                     |
|                      | *Note: Sample attributes are optional.*             |
|                      |                                                     |
|                      | **Example:**                                        |
|                      |                                                     |
|                      | .. code:: javascript                                |
|                      |                                                     |
|                      |   [                                                 |
|                      |     {                                               |
|                      |       'resource': {                                 |
|                      |         'id': '/hosts/web/cpu0',                    |
|                      |         'attributes': { 'os': 'linux' }             |
|                      |       },                                            |
|                      |       'timestamp': 1412009776000,                   |
|                      |       'metric': 'temperature',                      |
|                      |       'type': 'GAUGE',                              |
|                      |       'value': 99.9                                 |
|                      |     }                                               |
|                      |   ]                                                 |
|                      |                                                     |
+----------------------+-----------------------------------------------------+
| **Success Response** | 201 Created                                         |
+----------------------+-----------------------------------------------------+
| **Error Response**   | 400 Bad Request                                     |
+----------------------+-----------------------------------------------------+
| **Sample Call**      | .. code:: sh                                        |
|                      |                                                     |
|                      |   curl -D - -X POST \                               |
|                      |       -H "Content-Type: application/json" \         |
|                      |       -d @samples.txt \                             |
|                      |       http://0.0.0.0:8080/samples                   |
|                      |                                                     |
+----------------------+-----------------------------------------------------+
| **Notes**            | (none)                                              |
+----------------------+-----------------------------------------------------+

Reading
~~~~~~~

Samples
-------
+----------------------+-----------------------------------------------------+
| **Description**      | Query for raw (unaggregated) samples.               |
+----------------------+-----------------------------------------------------+
| **URL**              | ``/samples/{resource_id}``                          |
+----------------------+-----------------------------------------------------+
| **Method**           | ``GET``                                             |
+----------------------+-----------------------------------------------------+
| **URL Params**       |  **Optional**:                                      |
|                      |                                                     |
|                      |  ``start=[timespec]``                               |
|                      |      Query start time, specified as seconds since   |
|                      |      the Unix epoch, or an `ISO 8601`_ timestamp.   |
|                      |  ``end=[timespec]``                                 |
|                      |      Query end time, specified as seconds since     |
|                      |      the Unix epoch, or an `ISO 8601`_ timestamp.   |
|                      |                                                     |
+----------------------+-----------------------------------------------------+
| **Data Params**      | (none)                                              |
+----------------------+-----------------------------------------------------+
| **Success Response** | Method returns a JSON array of "row" arrays, each   |
|                      | containing one or more sample representation        |
|                      | objects.  The inner, or "row" arrays contain        |
|                      | results with common timestamps; They represent the  |
|                      | available samples in a group, for some time period. |
|                      |                                                     |
|                      | .. code:: javascript                                |
|                      |                                                     |
|                      |   [                                                 |
|                      |     [                                               |
|                      |       {                                             |
|                      |         "timestamp": [milliseconds],                |
|                      |         "name": [string],                           |
|                      |         "type": [string],                           |
|                      |         "value": [numeric]                          |
|                      |       },                                            |
|                      |       ...                                           |
|                      |     ],                                              |
|                      |     ...                                             |
|                      |   ]                                                 |
|                      |                                                     |
|                      | *Note: The type attribute is one of: COUNTER or     |
|                      | GAUGE.*                                             |
|                      |                                                     |
|                      | *Note: Sample attributes are optional.*             |
|                      |                                                     |
|                      | **Example:**                                        |
|                      |                                                     |
|                      | .. code:: javascript                                |
|                      |                                                     |
|                      |   [                                                 |
|                      |     [                                               |
|                      |       {                                             |
|                      |         "timestamp": 900007800000,                  |
|                      |         "name": "speed",                            |
|                      |         "type": "GAUGE",                            |
|                      |         "value": 500.0                              |
|                      |       }                                             |
|                      |     ]                                               |
|                      |   ]                                                 |
+----------------------+-----------------------------------------------------+
| **Error Response**   | (none)                                              |
+----------------------+-----------------------------------------------------+
| **Sample Call**      | .. code:: sh                                        |
|                      |                                                     |
|                      |   curl http://localhost:8080/samples/hosts/web      |
|                      |                                                     |
+----------------------+-----------------------------------------------------+
| **Notes**            | (none)                                              |
+----------------------+-----------------------------------------------------+

.. _ISO 8601: http://en.wikipedia.org/wiki/Iso8601

Measurements
------------
+----------------------+-----------------------------------------------------+
| **Description**      | Query for aggregated measurements.                  |
+----------------------+-----------------------------------------------------+
| **URL**              | ``/measurements/{report}/{resource}``               |
+----------------------+-----------------------------------------------------+
| **Method**           | ``GET``                                             |
+----------------------+-----------------------------------------------------+
| **URL Params**       | **Required:**                                       |
|                      |                                                     |
|                      | ``resolution=[period]``                             |
|                      |   The resolution of measurements returned,          |
|                      |   specified as an integer value, followed by a      |
|                      |   resolution unit specifier character. Valid unit   |
|                      |   specifiers are ``s``, ``m``, ``h``, ``d``, and    |
|                      |   ``w``.                                            |
|                      |                                                     |
|                      |   Examples: ``15m``, ``1d``, ``1w`` (for 15         |
|                      |   minutes, 1 day, and 1 week respectively).         |
|                      |                                                     |
|                      | **Optional:**                                       |
|                      |                                                     |
|                      | ``start=[timespec]``                                |
|                      |   Query start time, specified as seconds since the  |
|                      |   Unix epoch, or an `ISO 8601`_ timestamp.          |
|                      | ``end=[timespec]``                                  |
|                      |   Query end time, specified as seconds since the    |
|                      |   Unix epoch, or an `ISO 8601`_ timestamp.          |
|                      |                                                     |
+----------------------+-----------------------------------------------------+
| **Data Params**      | (none)                                              |
+----------------------+-----------------------------------------------------+
| **Success Response** | Method returns a JSON array of "row" arrays, each   |
|                      | containing one or more measurement representation   |
|                      | objects.  The inner, or "row" arrays contain        |
|                      | results with common timestamps; They represent the  |
|                      | aggregate results for a group, at some time         |
|                      | interval.                                           |
|                      |                                                     |
|                      | .. code:: javascript                                |
|                      |                                                     |
|                      |   [                                                 |
|                      |     [                                               |
|                      |       {                                             |
|                      |         "timestamp": [milliseconds],                |
|                      |         "name": [string],                           |
|                      |         "value": [numeric]                          |
|                      |       },                                            |
|                      |       ...                                           |
|                      |     ],                                              |
|                      |     ...                                             |
|                      |   ]                                                 |
|                      |                                                     |
|                      | **Example:**                                        |
|                      |                                                     |
|                      | .. code:: javascript                                |
|                      |                                                     |
|                      |   [                                                 |
|                      |     [                                               |
|                      |       {                                             |
|                      |         "timestamp": 900007800000,                  |
|                      |         "name": "speed",                            |
|                      |         "value": 500.0                              |
|                      |       }                                             |
|                      |     ]                                               |
|                      |   ]                                                 |
+----------------------+-----------------------------------------------------+
| **Error Response**   | (none)                                              |
+----------------------+-----------------------------------------------------+
| **Sample Call**      |                                                     |
+----------------------+-----------------------------------------------------+
| **Notes**            | (none)                                              |
+----------------------+-----------------------------------------------------+

Search
~~~~~~
+----------------------+-----------------------------------------------------+
| **Description**      | Search resources.                                   |
+----------------------+-----------------------------------------------------+
| **URL**              | ``/search``                                         |
+----------------------+-----------------------------------------------------+
| **Method**           | ``GET``                                             |
+----------------------+-----------------------------------------------------+
| **URL Params**       | **Required:**                                       |
|                      |                                                     |
|                      | ``q=[search query]``                                |
|                      |   Search query string (see: Search_).               |
|                      |                                                     |
+----------------------+-----------------------------------------------------+
| **Data Params**      | (none)                                              |
+----------------------+-----------------------------------------------------+
| **Success Response** | Returns an array of search result objects.  Each    |
|                      | search result object contains an attribute for the  |
|                      | corresponding resource, and an array of the         |
|                      | associated metric names.                            |
|                      |                                                     |
|                      | .. code:: javascript                                |
|                      |                                                     |
|                      |   [                                                 |
|                      |     {                                               |
|                      |       "resource" : [object]                         |
|                      |       "metrics" : [string array]                    |
|                      |     }                                               |
|                      |     ..                                              |
|                      |   ]                                                 |
|                      |                                                     |
|                      | **Example:**                                        |
|                      |                                                     |
|                      | .. code:: javascript                                |
|                      |                                                     |
|                      |   [                                                 |
|                      |     {                                               |
|                      |       "resource" : {                                |
|                      |         "id" : "/hosts/web/processors",             |
|                      |         "attributes" : {                            |
|                      |            "location" : "americas"                  |
|                      |         }                                           |
|                      |       },                                            |
|                      |       "metrics" : [                                 |
|                      |         "cpu0",                                     |
|                      |         "cpu1",                                     |
|                      |         "cpu2",                                     |
|                      |         "cpu3"                                      |
|                      |       ]                                             |
|                      |     }                                               |
|                      |     ..                                              |
|                      |   ]                                                 |
|                      |                                                     |
+----------------------+-----------------------------------------------------+
| **Error Response**   | (none)                                              |
+----------------------+-----------------------------------------------------+
| **Sample Call**      | .. code:: sh                                        |
|                      |                                                     |
|                      |   curl http://host:8080/search/q=americas           |
|                      |                                                     |
+----------------------+-----------------------------------------------------+
| **Notes**            | (none)                                              |
+----------------------+-----------------------------------------------------+

.. _Search: https://github.com/OpenNMS/newts/wiki/Search
