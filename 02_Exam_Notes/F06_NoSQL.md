# Final – NoSQL Databases (L23–L24)

## What Is NoSQL
- NoSQL stands for "Not Only SQL"
- Emphasis on distributed databases and distributed storage systems
- Designed for big data and web-scale applications
- Relaxes strict ACID properties and consistency requirements
- Focuses on scalability, availability, and performance
- Differs from relational databases by using non-relational data models
- Optional schemas instead of fixed table structures
- Simpler query languages compared to SQL

## Characteristics of NoSQL Systems
- **Schema flexibility**: No fixed schema required, data structure can vary
- **Horizontal scalability**: Scale by adding more nodes/servers
- **High availability**: System remains accessible despite node failures
- **Replication**: Data replicated across multiple nodes for fault tolerance
- **Eventual consistency**: Updates propagate asynchronously, temporary inconsistency allowed
- **High performance**: Optimized for specific access patterns
- **Distributed architecture**: Data distributed across multiple machines
- **Master-slave or master-master replication models**

## Applications of NoSQL
- Big data applications requiring massive data storage
- Social media platforms (user profiles, posts, tweets)
- Web applications (web links, session data, user activity)
- Marketing and sales systems (customer data, interactions)
- Spatial data applications (road maps, location services)
- Email systems (high-volume message storage)
- Real-time analytics and high-throughput workloads
- Applications tolerating eventual consistency

## Categories of NoSQL Databases
- **Key-value stores**: Simple key-based access to values
- **Document-based databases**: Store self-describing documents (JSON/XML-like)
- **Column-based (wide column) databases**: Organize data by columns, not rows
- **Graph databases**: Store nodes and relationships for connected data
- **Hybrid systems**: Combine features from multiple categories
- **Object databases and XML databases**: Additional NoSQL alternatives

## Key-Value Stores
- Simplest NoSQL data model
- Store values associated with unique keys
- Similar to distributed hash tables
- System does not interpret value contents
- High performance due to simplicity
- Limited query capabilities (no search within values)
- **Example**: DynamoDB (Amazon)
- Use cases: caching, session storage, simple lookups

## Document-Based NoSQL Databases
- Store collections of documents
- Documents resemble complex objects or XML structures
- Self-describing: contain both data and metadata
- Documents in same collection can have different structures
- Support nested documents and arrays
- Schema-less or flexible schema
- **Examples**: MongoDB, CouchDB
- Support querying within documents and indexing properties

## MongoDB Data Model
- Documents stored in **BSON format** (binary JSON)
- Documents organized into **collections**
- Each document has unique **_id field** (ObjectID)
- Collections similar to tables but without enforced schemas
- Support rich data types: nested documents, arrays
- Schema flexibility: no predefined structure required
- Structure chosen based on access patterns, not normalization
- Design often favors denormalization for performance

## Normalized vs Denormalized Documents
- **Normalized (referenced) documents**: Store ObjectIDs pointing to related documents in other collections
- **Denormalized (embedded) documents**: Store related data within same document
- **Embedded documents**: Fast reads (single query), complex updates, data duplication
- **References**: No data duplication, updates in one place, slower reads (multiple queries)
- Denormalization preferred in NoSQL due to expensive distributed joins
- Trade-off: storage space vs query performance

## Replication and Sharding in MongoDB
- **Replica sets**: Multiple copies of data on different nodes
- **Primary node**: Handles all write operations
- **Secondary nodes**: Replicate data from primary
- **Arbiter node**: Participates in primary election, holds no data
- Read preference: primary (strong consistency) or secondaries (better distribution)
- **Sharding**: Horizontal partitioning of documents across nodes
- **Shard key**: Partitioning field determining document placement
- **Range partitioning**: Documents assigned by key value ranges
- **Hash partitioning**: Documents distributed by hash of keys

## Column-Based (Wide Column) Databases
- Organize data by columns instead of rows
- Column-oriented storage groups column values together
- **Column families**: Groups of related columns stored together
- Tables can have vast numbers of columns (wide column)
- Different rows can have different columns
- Optimized for queries accessing many rows but few columns
- **Examples**: BigTable (Google), HBase (open-source)
- Ideal for analytical workloads and big data

## HBase Data Model
- **Namespaces**: Collections of tables
- **Tables**: Organized into column families
- **Column families**: Groups of related columns
- **Column qualifiers**: Dynamic columns within families
- **Row key**: Unique identifier for each row
- **Cells**: Basic data items (row key + column family + column qualifier + timestamp)
- Self-describing: column qualifiers stored with data
- **Versioning**: Multiple versions of data items with timestamps
- Historical versions accessible for queries
- Uses Hadoop Distributed File System (HDFS) for storage

## Graph-Based NoSQL Databases
- Represent data as graphs: vertices (nodes) and edges (relationships)
- Natural model for relationship-heavy data
- Nodes and edges can have properties (attributes)
- Optimized for traversing relationships
- Efficient for queries involving paths and connections
- Traditional databases struggle with graph queries (expensive joins)
- Use cases: social networks, recommendation systems, network topology

## Neo4j Overview
- Open-source graph database
- **Nodes**: Can have zero, one, or multiple labels (e.g., Person, Employee)
- **Relationships**: Have start node, end node, and relationship type
- Both nodes and relationships can have properties (key-value pairs)
- Relationships are first-class citizens (not implicit like foreign keys)
- **Cypher query language**: Declarative graph pattern matching
- Similar to Entity-Relationship (ER) diagrams but native graph structure
- Efficient for complex relationship queries

## CAP Theorem
- Distributed systems with replication cannot guarantee all three simultaneously:
- **C (Consistency)**: All nodes see same data at same time
- **A (Availability)**: Every request receives a response
- **P (Partition tolerance)**: System operates despite network failures
- Can only choose two of three properties
- Partition tolerance essential in distributed systems (networks fail)
- Choice between consistency and availability
- Relational databases favor consistency (strong consistency, serializability)
- NoSQL systems often favor availability and partition tolerance
- NoSQL accepts temporary inconsistency for better availability

## Consistency Models in NoSQL
- **Strong consistency**: All reads see latest write immediately
- **Eventual consistency**: Updates propagate asynchronously, temporary inconsistency
- After update, replicas converge to same value eventually (milliseconds)
- NoSQL commonly adopts eventual consistency
- Acceptable for many applications (social media, read counts)
- Trade-off: consistency vs performance and availability
- Strong consistency requires coordination (slow, reduced availability)
- Relaxed consistency enables higher throughput and availability
- Some systems allow per-operation consistency level selection


## Comparison: RDBMS vs NoSQL

| Feature         | RDBMS                                 | NoSQL                                      |
|-----------------|---------------------------------------|---------------------------------------------|
| Schema          | Fixed schema                          | Flexible or no schema                       |
| Scalability     | Vertical scaling                      | Horizontal scaling                          |
| Consistency     | Strong consistency (ACID)             | Eventual consistency                        |
| Query language  | SQL (complex queries, joins)          | Simpler query languages                     |
| Data model      | Tables and relations                  | Documents, key-value, columns, graphs       |
| Transactions    | Full ACID support                     | Limited transaction support                 |
| Use cases       | Structured data, complex queries      | Big data, scalability                       |

## Exam Focus Points
- **NoSQL definition**: "Not Only SQL" - distributed systems complementing relational databases
- **Four categories**: Key-value, document-based, column-based, graph-based
- **MongoDB specifics**: BSON, collections, _id, embedded vs referenced documents, replica sets, sharding
- **HBase specifics**: Column families, row keys, versioning with timestamps, cells
- **Neo4j specifics**: Nodes, relationships, properties, Cypher language
- **CAP theorem**: Consistency, Availability, Partition tolerance - choose 2 of 3
- **Eventual consistency**: Temporary inconsistency, eventual convergence
- **RDBMS vs NoSQL**: Schema, scalability, consistency, query complexity
- **Replication models**: Master-slave, master-master
- **Partitioning types**: Range partitioning, hash partitioning

## Quick Final Summary
- NoSQL systems designed for scalability, availability, and flexible schemas
- Four main categories: key-value, document, column, graph
- Trade strong consistency for better performance and availability
- Horizontal scaling by adding nodes instead of upgrading single server
- Eventual consistency: replicas converge after brief inconsistency
- MongoDB uses documents/collections, supports embedding and referencing
- HBase uses column families with versioning for big data
- Neo4j uses graph model for relationship-centric data
- CAP theorem: distributed systems choose availability + partition tolerance over consistency
- NoSQL complements (not replaces) relational databases
- Use NoSQL for big data, web-scale, high-availability applications
- Use RDBMS for structured data, complex queries, strong consistency requirements
