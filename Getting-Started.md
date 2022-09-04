# [Getting Started](https://docs.snowflake.com/en/user-guide-getting-started.html#getting-started)  

* [Videos](#videos)  
* [Before You Begin](#before-you-begin)  
    * [Browser Requirements](#browser-requirements)  
    * [SnowSQL OS Platform Requirements](#snowsql-os-platform-requirements)  
    * [JDBC and ODBC OS Platform Requirements](#jdbc-and-odbc-os-platform-requirements)  
* [Logging into Snowflake](#logging-into-snowflake)  
    * [Your Snowflake Account Identifier](#your-snowflake-account-identifier)  
    * [Logging in Using the Snowsight](#logging-in-using-the-snowsight)  
    * [Logging in Using SnowSQL](#logging-in-using-snowsql)  
    * [Connecting Using Other Methods](#connecting-using-other-methods)  

## [Videos](#https://docs.snowflake.com/en/user-guide-getting-started.html#getting-started)  
There are some useful video links on this page. This is a summary of them.  

1. [Getting Started - Architecture & Key Concepts](https://www.youtube.com/watch?v=dZlBCLLL7UA)  
    - Started as the first datawarehouse build for the cloud.  
    - Snowflake handles: Authentication, Data protection, Scalability etc.  
    - Snowflake uses object-store, combining traditional shared disk or shared nothing architectures.  
    - The architecture of Snowflake is devided in 3 layers: Storage, Compute, Service.  
    - The storage layer has the traditional abstractions of: Database -> Schema -> Table or View.  
    - Standard SQL and standard datatypes (aliases are used for several), datatype VARIANT allows semistructured data (XML, JSON, PARQUET, AVRO, ORC).  
    - Data stored in Snowflake are stored compressed in a columnar way in micropartition with EAS-256 encryption.  
    - Compute layer consists of indepentend, scalable (in and out) compute clusters called *warehouses* with no down time. T-Shirt size.  
    - The service layer coordinates and manages the whole system. E.g. cashe mechanisms, meta data store.  
    - The meta data store enables: Instant cloning, time travelling and data sharing.  
    - Snowflake uses several avalability zones in a region for your snowflake account.  
    - Connection to Snowflake are via any JDBC/ODBC client, Snowflake provided WebGUI or Snowflake provided Cmd-tool SnowSQL.  
    - You pay for what you use, storage and compute.  
2. [Getting Started - Introduction to Snowflake](https://www.youtube.com/watch?v=fEtoYweBNQ4)  
    - A short walkthrought of the classic WebGUI.  
    - Users log in to a SNowflake account. Security is set via roles.  
    - SQL code is structured in worksheet and worksheet are associated with Database, Schema and Warehouse.  
    - History tab, can view queries from the last 14 days.  
3. [Getting Started - Introduction to Virtual Warehouses](https://www.youtube.com/watch?v=iOsMbqIDPss)  
    - A virtual warehouse is one or more clusters of compute resources (servers).. 
    - Used for DML operations.  
    - T-shirt size from XS and onwards (each new size doubles the servers).   
    - No limits in how you structure the use of virtual warehouses.  
    - Can be created via webui or sql.  
    - Only consumes credits when in use.  
    - Takes a few minutes to provision first time, can take > 5min for XL an lager warehouses.  
    - Queries in progress do not take advantage of resizing the warehouse, only new incoming queries.  
    - Enterprise Edition - Multi Cluster Warehousing.  
    - Monitor usage in the webui.  
    - Price in credits are 1 minute always, then in seconds. Based on size and time.  
    - Recommendation is to start with size L or XL and then manually try your queries and choose warehouse size.  
4. [Getting Started - Introduction to Worksheets & Queries](https://www.youtube.com/watch?v=mH4pvxcfNYw)  
    - Databases and schemas are logical containers.  
    - Security and access are based on role, a role is assigned to a user.  
    - Public schema is the default schema.  
    - Zero copy cloning is possible on databases, schemas or tables.  
    - Only when you change the data after a clone, you consume additional storage.  
    - All snowflake accounts should have the Snowflake Sample Database (read only), if not, contact the support.  
    - Important! The worksheet in the webui is associated with other settings (called context), like role and schema, than you default log in.  
    - There are prloaded tutorial worksheets in your snowflake account.  
    - Query plan is always saved for each query (profile).  
5. [Getting Started - Introduction to Data Loading](https://www.youtube.com/watch?v=us6MChC8T9Y)  
    - 4 options to load data into Snowflake:  
        - WebUI - (limited amount of data)  
        - SQL - (Via worksheets or SnowSQL)
        - Snowpipe
        - ETL tool
    - Supported formats: CSV, XML, JSON, AVRO, ORC, Parquet.
    - Load data:
        - 1. Create a *stage*, area in Azure, GCP or AWS (called external stage) (or internal stage in Snowflake itself, useful if you don't want to use another cloud provider technology).  
        - 2. Load data from stage to Snowflake.  
    - Data loading is done by a warehouse.  
    - Using SnowSQL CLI and PUT command to move files from your local host to an internal stage, it uses GZIP compression by default.  
    - Many options how to handle data loaded from file when it encounter an error.  
    - When loading data from an external stage with Snowpipe, it has its own compute strategy and continously loads data (streams) from the stage, no deticated warehouse is used.  
    - See partner connect to see which ETL/ELT tools/partners Snowflake recommends.  
    - From the WebUI there is a data load button to load data directly into Snowflake.  

[To top of page.](#getting-started)

## [Before You Begin](https://docs.snowflake.com/en/user-guide/setup.html#before-you-begin)  
- You can access your Snowflake account by these methods:
    - WebUI, with any of the more popular webbrowsers.  
        > Snowflake recommends Chrome, it is by far the most tested one.  
    - SnowSQL, the Snowflake CLI client.  
    - Any client that supports **JDBC** or **ODBC**.  
    - 3rd-party partner software (see partner connect).  

### [Browser Requirements](https://docs.snowflake.com/en/user-guide/setup.html#browser-requirements)  
> Note! Different requirements for the later version of the WebUI (Snowsight). Browser requirements for Snowsight: [Browser Requirements](https://docs.snowflake.com/en/user-guide/ui-snowsight-gs.html#browser-requirements).  

### [SnowSQL OS Platform Requirements](https://docs.snowflake.com/en/user-guide/setup.html#snowsql-os-platform-requirements)  
About the [SnowSQL Client](https://docs.snowflake.com/en/user-guide/snowsql.html).  

### [JDBC and ODBC OS Platform Requirements](https://docs.snowflake.com/en/user-guide/setup.html#jdbc-and-odbc-os-platform-requirements)  
Download the [JDBC](https://repo1.maven.org/maven2/net/snowflake/snowflake-jdbc/) driver.  
Download the [ODBC](https://sfc-repo.snowflakecomputing.com/odbc/index.html) driver.  

[To top of page.](#getting-started)  

## [Logging into Snowflake](https://docs.snowflake.com/en/user-guide/connecting.html#logging-into-snowflake)  
It is recommended to always start with the web interface.  

### [Your Snowflake Account Identifier](https://docs.snowflake.com/en/user-guide/connecting.html#your-snowflake-account-identifier)  
The Account Identifier is the unique ID for your Snowflake account. It is used as the endpoint for your connections to your Snowflake account.  
> This is normally your Account Identifier:  
> `https:\\<account_identifier>.snowflakecomputing.com`  

Your account might have been setup differently. A more in depth explanation can be found [here](https://docs.snowflake.com/en/user-guide/admin-account-identifier.html).  


### [Logging in Using the Snowsight](https://docs.snowflake.com/en/user-guide/connecting.html#your-snowflake-account-identifier)  
This option means that you will be using your web browser. Snowsight is the name of the default webinterface. Note that there is also the older 'classic console' as an alternative. This webinterface is still in use and can be accessed from Snowsight. They use different URLs, with seperate sessions, so you need to authenticate again if you want to use the classic console. Snowsight was introduced in June 2020, before that, 'classic console' was the only web interface and the name was simply: 'the Web UI'.   
> Note! The URL always starts with **https://**.  

### [Logging in Using SnowSQL](https://docs.snowflake.com/en/user-guide/connecting.html#logging-in-using-snowsql)  
SnowSQL is the CLI client provided by Snowflake.  

> Note! See seperate **GUIDE** on SnowSQL.  

Using the SnowSQL involves the following steps:  
- Step 1: Download and Install SnowSQL
    - Configuring the Z Shell Alias (macOS Only)
- Step 2: Connect to Snowflake and Initiate a Session

> Note! Depending on which OS you are using and on which cloud provider your Snowflake account is provisioned, the installation and configuration process looks differently.  

### [Connecting Using Other Methods](https://docs.snowflake.com/en/user-guide/connecting.html#connecting-using-other-methods)  
As previously stated, any application supporting JDBC or ODBC can connect to Snowflake. There are also specially written drivers for languages like Python, Node.js, Spark, etc. that is used for developing applications. E.g. the driver for Python is a pure python package and is a richer and more powerful interface for Snowflake than just an ODBC driver.  

Read more about the other connection methods [here](https://docs.snowflake.com/en/user-guide-connecting.html).  

[To top of page.](#getting-started)  