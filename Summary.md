## Contributors
 Thomas Harren & Aaron Lemmon

#Project Design
##WHAT
The overall goal of this project is to explore performance differences between database setups and why they occur. For example, we wish to explore the performance differences between MariaDB and MongoDB, indexed and unindexed data, different storage engines, and possibly different data storage hardware (SSD vs HDD).

One particular performance aspect we will be focusing on is speed. We'd like to find out the tradeoffs that exist between different database technologies. For example, certain types of indexing may improve lookup speeds while causing inserts to be slower. Also, we would like to try different database engines, including those that do not have the overhead associated with enforcing transactions. We are interested in finding out how removing the overhead of transactions impacts the speed of database operations.

##WHO
###Research: 20 pts
* Find out differences between storage engines [5 pts]
* Find out differences between indexing implementations [5 pts]
* Learn about about ACID and BASE [5 pts]
* Determine data sets to use: [5 pts]
  * few columns vs many columns
  * few records vs many records
  * ordered vs unordered
  
###Project Setup: 40 pts
* Install a new SSD  [2 pts]
* Install linux on SSD  [8 pts]
  * Sort out master boot record
* Install and Configure MariaDB  [15 pts]
    * Setup configuration files
    * Make sure default port is not opened
    * Figure how to point data storage to both the SSD and the HDD
* Install and Configure MongoDB  [15 pts]
    * Setup configuration files
    * Make sure default port is not opened
    * Figure how to point data storage to both the SSD and the HDD
    
###Doing the Testing: 60 pts 
* Create data   [15 pts] *Mostly Lemmon*
  * Generate a data generator that can make n records (where n is between 0 and BIG)
  * Generate dataset with few columns and n records
  * Generate dataset with many columns and n records
* Create tables  [10 pts]
  * Do research to figure out what index schemes and data engines we should explore
  * Create tables varying index schemes and data engines on each instance
  * Duplicate on the other disk drive
* Create script that:  [15 pts] *Mostly Tom*
  * switches between tables
  * switches to the disk drive
  * runs a specific query on every table
  * times each query and stores the results
* Use script to run various queries on tables and organize results  [10 pts]
* Draw conclusions and perform follow up research  [10 pts]

