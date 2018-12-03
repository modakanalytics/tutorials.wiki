The DataSpider tool is designed to crawl metadata for a variety of Relational Database Managment Systems (RDMS).  Some of these are open source such as MySQL and some are not such as Oracle.  The build file (pom.xml) that is provided as a part of the DataSpider respository will include dependencies for drivers that are available from Maven.  If you need to crawl a database such as Oracle, presumably you have a licence for the database and have access to the appropriate JDBC driver file.  

There are a few things to consider in relationship to the source that you may wish to crawl with the tools.  For either open source or proprietary RDBMSs.
* The availability of the JDBC driver via Maven.  If it is available you may need to update the pom.xml file to reflect:
  * A driver version that is appropriate to the version of the Database instance you are running.
* For proprietary drivers such as Oracle, you will need to update the classpath to reflect the location of the driver.

> {

>     "name": "oracle_all",
>     "type": "oracle", 
>     "description": "This is Oracle Connection profile",
>     "jdbc_driver": "oracle.jdbc.driver.OracleDriver",
>     "jdbc_url": "<**EDIT TO ADD JDBC ORACLE DRIVER**>",
>     "username": "<**EDIT TO ADD USERNAME**>", 
>     "passwd": "<**EDIT TO ADD ENCRYPTED PASSWORD**>", 
>     "encrypted_passwd": "**Y**"

> }
