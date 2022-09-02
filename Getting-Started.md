# Getting Started  


There are some useful video links on this page. This is a summary of them.  

1. [Getting Started - Architecture & Key Concepts](https://www.youtube.com/watch?v=dZlBCLLL7UA)  
    - Started as the first datawarehouse build for the cloud.  
    - Snowflake handles: Authentication, Data protection, Scalability etc.  
    - Snowflake uses object-store, combining traditionel shared disk or shared nothing architectures.  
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