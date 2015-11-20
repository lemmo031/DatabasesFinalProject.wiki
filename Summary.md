## Contributors
 Thomas Harren & Aaron Lemmon

#Project Design
##WHAT
The overall goal of this project is to explore performance differences between database setups and why they occur. For example, we wish to explore the performance differences between MariaDB and MongoDB, indexed and unindexed data, different storage engines, and possibly different data storage hardware (SSD vs HDD).

One particular performance aspect we will be focusing on is speed. We'd like to find out the tradeoffs that exist between different database technologies. For example, certain types of indexing may improve lookup speeds while causing inserts to be slower. Also, we would like to try different database engines, including those that do not have the overhead associated with enforcing transactions. We are interested in finding out how removing the overhead of transactions impacts the speed of database operations.

##WHO
###Research
* Find out differences between storage engines
* Find out differences between indexing implementations
* Learn about about ACID and BASE
* Determine data sets to use:
  * few columns vs many columns
  * few records vs many records
  * ordered vs unordered
  
###Project Setup
* Install a new SSD
* Install linux on SSD
* Install MariaDB
    * Setup configuration files
    * Make sure default port is not opened
    * Figure how to point data storage to both the SSD and the HDD
* Install MongoDB
    * Setup configuration files
    * Make sure default port is not opened
    * Figure how to point data storage to both the SSD and the HDD
    
###Doing the Testing
* Create data 
  * Generate a data generator that can make n records (where n is between 0 and BIG)
  * Generate dataset with few columns and n records
  * Generate dataset with many columns and n records
* Create tables
  * Do research to figure out what index schemes and data engines we should explore
  * Create tables varying index schemes and data engines on each instance
  * Duplicate on the other disk drive
* Create script that:
  * switches between tables
  * switches to the disk drive
  * runs a specific query on every table
  * times each query and stores the results

###Wrap up
* Organize results
* Draw conclusions and perform follow up research
* Create presentation

