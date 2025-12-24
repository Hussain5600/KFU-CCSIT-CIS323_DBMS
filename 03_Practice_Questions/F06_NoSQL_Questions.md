# Practice Questions – NoSQL Databases (With Solutions)

## Section A: Multiple Choice Questions (MCQs)

1. **NoSQL stands for:**
    - A. No Structured Query Language
    - B. New SQL
    - C. Not Only SQL
    - D. Non-SQL

2. **Which of the following is a PRIMARY characteristic of NoSQL systems?**
    - A. Fixed schema requirement
    - B. Horizontal scalability
    - C. Strong consistency guarantee
    - D. Complex join operations

3. **In the CAP theorem, which two properties do most NoSQL systems prioritize?**
    - A. Consistency and Availability
    - B. Availability and Partition tolerance
    - C. Consistency and Partition tolerance
    - D. None of the above

4. **Which NoSQL category is DynamoDB an example of?**
    - A. Document-based database
    - B. Column-based database
    - C. Key-value store
    - D. Graph database

5. **In MongoDB, documents are stored in which format?**
    - A. XML
    - B. BSON
    - C. CSV
    - D. SQL

6. **Which of the following is TRUE about embedded documents in MongoDB?**
    - A. They require multiple queries to retrieve related data
    - B. They eliminate data duplication
    - C. They provide fast reads by retrieving all data in a single query
    - D. They are always normalized

7. **In MongoDB replication, which node handles all write operations?**
    - A. Secondary node
    - B. Arbiter node
    - C. Primary node
    - D. Master node

8. **HBase organizes columns into:**
    - A. Tables
    - B. Rows
    - C. Column families
    - D. Documents

9. **Which NoSQL database is specifically designed for relationship-heavy data?**
    - A. MongoDB
    - B. DynamoDB
    - C. HBase
    - D. Neo4j

10. **Eventual consistency means:**
    - A. All nodes see the same data at all times
    - B. Updates propagate asynchronously and replicas converge eventually
    - C. The system never becomes consistent
    - D. Strong consistency is always maintained

11. **Which of the following is an advantage of NoSQL over traditional RDBMS?**
    - A. Better support for complex joins
    - B. Strict ACID compliance
    - C. Easier horizontal scaling
    - D. Fixed schema enforcement

12. **In Neo4j, data is represented as:**
    - A. Tables and rows
    - B. Key-value pairs
    - C. Documents and collections
    - D. Nodes and relationships

### Answers
Q1: C  
Q2: B  
Q3: B  
Q4: C  
Q5: B  
Q6: C  
Q7: C  
Q8: C  
Q9: D  
Q10: B  
Q11: C  
Q12: D

--------------------------------------------------

## Section B: Short Answer Questions

1. **Identify two main types of NoSQL databases and provide one application example for each.**

### Solution

Document-based databases (like MongoDB and CouchDB) are used for applications storing semi-structured data such as user profiles and content management systems. Key-value stores (like DynamoDB) are ideal for caching, session storage, and simple lookup operations where data is accessed primarily by unique keys. Other types include column-based databases (BigTable, HBase) for big data analytics and graph databases (Neo4j) for social networks.

---

2. **What factors have contributed to the rise of NoSQL databases in modern technologies?**

### Solution

NoSQL databases emerged to handle large volumes of unstructured and semi-structured data common in social media, IoT, and web applications. Traditional relational databases struggle with horizontal scalability and flexible schema requirements in distributed environments. Modern applications need high availability, massive scalability across commodity servers, and the ability to tolerate eventual consistency rather than strict ACID guarantees, which NoSQL systems provide.

---

3. **Differentiate between normalized and denormalized documents in MongoDB.**

### Solution

Normalized (referenced) documents store ObjectIDs that point to related documents in other collections, avoiding data duplication and requiring multiple queries to retrieve related data. Denormalized (embedded) documents store related data within the same document, providing fast reads in a single query but potentially duplicating data. MongoDB often favors denormalization to avoid expensive distributed joins, trading storage space for query performance.

---

4. **Explain briefly what the CAP theorem states and its relevance to NoSQL systems.**

### Solution

The CAP theorem states that distributed systems with replication cannot simultaneously guarantee all three properties: Consistency (all nodes see same data), Availability (every request receives a response), and Partition tolerance (system operates despite network failures). Since partition tolerance is essential in distributed systems, NoSQL databases typically choose availability over consistency, accepting eventual consistency to maintain high availability and performance.

---

5. **What is eventual consistency and why is it acceptable in NoSQL systems?**

### Solution

Eventual consistency means that updates propagate asynchronously to replicas, causing temporary inconsistency where different nodes may return slightly different values. Eventually, all replicas converge to the same value. This is acceptable in many applications like social media and read counts where users can tolerate brief inconsistencies. The tradeoff enables higher throughput, better availability, and reduced coordination overhead compared to strong consistency.

---

6. **Differentiate between HBase and MongoDB in terms of their data models.**

### Solution

HBase uses a wide-column data model organizing data into column families, with row keys and versioned cells supporting time-series data. It is optimized for analytical workloads accessing many rows but few columns. MongoDB uses a document-based model storing BSON documents in collections with flexible schemas and support for nested structures. MongoDB is better for semi-structured data with complex objects, while HBase excels at big data analytics.

---

7. **Why are graph databases like Neo4j more efficient than relational databases for relationship-heavy queries?**

### Solution

Graph databases represent data naturally as nodes and relationships, making traversing connections highly efficient. They store relationships as first-class data structures rather than implicit foreign keys requiring joins. Traditional relational databases struggle with graph queries because complex relationship traversals require expensive multi-table joins that become inefficient as the number of relationships grows. Neo4j optimizes for path queries and connection patterns common in social networks and recommendation systems.

---

8. **Compare the scalability approaches of RDBMS and NoSQL systems.**

### Solution

RDBMS typically uses vertical scaling (upgrading to more powerful single servers), which is expensive and has physical limits. NoSQL systems use horizontal scaling (adding more commodity servers), which is more cost-effective and has no practical upper limit. NoSQL's distributed architecture with partitioning and replication enables linear scalability as data and load grow, while relational databases struggle to distribute data across multiple machines while maintaining ACID properties.
