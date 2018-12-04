**Note:**  _This section is for usage beyond the prepackaged Docker container that prepackages the sample.  If you want to set up an functional Bot ecosystem and run the example tasks starting from scratch to get a better understanding of all the pieces involved you will need the prerequisites below:_

1. Java 1.8 or above runtime environment on the host running the example.
1. An installation of Kafka that is accessable from the host where the Bots will be running.
1. An installation of Postgres 9.2 or above that is accessible from the host where the Bots and the DataSpider will be running (this is where the Kosh data model will be instantiated).
1. An installation of the H2 open source database that has connectivity from the host where the Bots will be running (This is where the sample database for the tutorial will be instantiated).  This is required because our sample database is set up for H2.  You can of course modify the various pieces and experiment with your own data source.
