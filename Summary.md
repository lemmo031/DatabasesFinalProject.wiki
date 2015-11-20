## Contributors
 Thomas Harren & Aaron Lemmon

#Project Design
##WHAT
The overall goal of this project is to explore performance differences between database setups and why they occur. For example, we wish to explore the performance differences between MariaDB and MongoDB, indexed and unindexed data, different storage engines, and possibly different data storage hardware (SSD vs HDD).

One particular performance aspect we will be focusing on is speed. We'd like to find out the tradeoffs that exist between different database technologies. For example, certain types of indexing may improve lookup speeds while causing inserts to be slower. Also, we would like to try different database engines, including those that do not have the overhead associated with enforcing transactions. We are interested in finding out how removing the overhead of transactions impacts the speed of database operations.

##WHO
###Project Setup
* Install a new SSD
* Install linux on SSD
* Install MariaDB
    * Setup configuration file
    * Make sure default port is not opened
    * Figure how to point data storage to both the SSD and the HDD
* Install MongoDB
    * Setup configuration file
    * Make sure default port is not opened
    * Figure how to point data storage to both the SSD and the HDD
* Setup configuration file for MariaDB


