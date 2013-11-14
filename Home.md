Components
=========

'C* Cluster' config element
-----------
* Contains connection properties
![Cluster](http://i.imgur.com/phI40zL.png)

'CQL Request' sampler
------------
* MUST contain a single CQL statement
* JMeter functions and variables can be used
* Cluster ID identifies which 'C* Cluster' config element to use
![Select](http://i.imgur.com/eICr9Go.png)

'Batch CQL Request' sampler
-----------------
* MUST contain multiple CQL statements separated by ';'
* JMeter functions and variables can be used
* Cluster ID identifies which 'C* Cluster' config element to use
![Batch](http://i.imgur.com/1CvUtMk.png)