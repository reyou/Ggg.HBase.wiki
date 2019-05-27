### HBase Designed for Distribution, Scale, and Speed 
*  Url:	https://mapr.com/blog/hbase-and-mapr-db-designed-distribution-scale-and-speed/#.VcKFNflVhBc

Relational databases **were designed for a single node**; they were not designed to be run on clusters.

Apache HBase is a database that runs on a **Hadoop cluster**. HBase is not a traditional RDBMS, as it **relaxes the ACID** (Atomicity, Consistency, Isolation, and Durability) properties of traditional RDBMS systems in order to achieve much greater scalability. Data stored in HBase also does not need to fit into a rigid schema like with an RDBMS, making it ideal for storing **unstructured or semi-structured data**.

HBase is referred to as a **column family-oriented** data store. It’s also **row-oriented**: each row is indexed by a key that you can use for lookup (for example, lookup a customer with the ID of 1234). Each column family groups like data (customer address, order) within rows. 

Think of a **row as the join of all values in all column families**.

![](https://mapr.com/blog/hbase-and-mapr-db-designed-distribution-scale-and-speed/assets/blogimages/HBase-column.png)

HBase is also considered a distributed database. Grouping the data by key is central to running on a cluster and sharding. The key acts as the atomic unit for updates. Sharding distributes different data across multiple servers, and each server is the source for a subset of data.

![](https://mapr.com/blog/hbase-and-mapr-db-designed-distribution-scale-and-speed/assets/blogimages/HBase-distributed-database.png)

Data stored in HBase is located by its “**rowkey**.” This is like a **primary key from a relational database**. Records in HBase are stored in sorted order, according to rowkey. This is a **fundamental tenet (principle)** of HBase and is also a critical semantic used in HBase schema design.

![](https://mapr.com/blog/hbase-and-mapr-db-designed-distribution-scale-and-speed/assets/blogimages/HBase-data-model.png)

**Logically**, cells are stored in a table format, but **physically**, rows are stored as linear sets of cells containing all the key value information inside them.

![](https://mapr.com/blog/hbase-and-mapr-db-designed-distribution-scale-and-speed/assets/blogimages/Logical-vs-physical-storage.png)




