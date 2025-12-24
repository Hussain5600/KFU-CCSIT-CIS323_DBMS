# Final – Distributed Databases (L21–L22)

## What Is a Distributed Database
- **Distributed database (DDB)**: collection of multiple logically related databases distributed over a computer network
- Key characteristic: **logical unity with physical distribution**
- Users see one logical database, but data physically resides on multiple machines
- Transactions can be executed by multiple networked computers in unified manner
- Each site is a networked computer with its own database
- Distribution is an implementation detail, not visible to users

## Distributed Database Management System (DDBMS)
- **DDBMS**: software system that manages a distributed database while making distribution transparent to users
- Main responsibilities:
  - Coordinate operations across multiple sites
  - Handle data placement and query routing
  - Manage transaction processing across sites
  - Maintain consistency across distributed data
  - Hide complexity of data distribution
- Makes distributed database appear as if it were centralized
- Users issue queries without needing to know data locations
- Automatically determines which sites hold relevant data and retrieves it

## Transparency in Distributed Databases
- **Transparency**: hiding distribution details from users and applications
- Physical placement of data remains invisible to database users
- Users interact with database as if it were centralized
- Importance:
  - Simplifies application development
  - Applications work without modification if data is moved
  - Distribution becomes configuration detail, not user concern
  - Enables flexibility in data redistribution

## Types of Transparency
**Distribution and Network Transparency:**
- Users don't worry about operational details of network
- Network protocols and inter-site coordination hidden
- Commands issued without considering network topology

**Location Transparency:**
- Freedom to issue commands from any location without affecting their working
- Query produces same result regardless of user's connection site
- No need to know where data resides

**Naming Transparency:**
- Allows access to any named object (files, relations, tables) from any location
- Objects have unique global names
- Users reference objects consistently regardless of connection point

**Replication Transparency:**
- Allows storing copies of data at multiple sites
- Users don't need to know about replicas
- DDBMS automatically updates all copies when data changes
- DDBMS chooses which copy to read

**Fragmentation Transparency:**
- Allows relation to be fragmented without users knowing
- Tables can be horizontally split (subsets of rows) or vertically split (subsets of columns)
- Queries reference complete logical table
- DDBMS automatically accesses relevant fragments and reconstructs results

## Advantages of Distributed Databases
**Increased Reliability:**
- **Reliability**: system live time (system running efficiently most of the time)
- Multiple nodes available
- If one node fails, others continue operating

**Increased Availability:**
- **Availability**: probability that system is continuously accessible during a time interval
- System remains operational even with partial failures
- Multiple sites handle requests if one fails

**Improved Performance:**
- Data placed closer to where it's needed most
- Reduces data management (access and modification) time
- Local sites handle local queries without remote data transfer
- Parallelism across sites allows simultaneous operations

**Easier Expansion (Scalability):**
- New nodes can be added anytime
- No need to change entire configuration
- System accommodates growth incrementally
- No major architectural changes required

## Disadvantages and Challenges
**Increased System Complexity:**
- More complex than centralized systems
- Must coordinate across multiple sites
- Difficult to design and maintain

**Difficult Consistency Management:**
- Maintaining consistency across distributed sites is challenging
- Replicated data must stay synchronized
- Transaction coordination across sites is complex

**Higher Coordination Overhead:**
- Network communication adds overhead
- Distributed transaction management requires coordination protocols
- More complex query processing and optimization

## Data Fragmentation
**Purpose:**
- Split relation into logically related and correct parts
- Improve performance by placing data close to users
- Enable parallelism across sites
- Reduce network traffic
- Manage smaller, more manageable pieces

**Types of Fragmentation:**
- Horizontal fragmentation (tuple-based)
- Vertical fragmentation (column-based)
- Mixed/hybrid fragmentation (combination)

## Horizontal Fragmentation
**Definition:**
- Horizontal subset of relation containing tuples that satisfy selection conditions
- Each fragment contains complete rows
- Different fragments contain different rows of same table

**Selection Conditions:**
- Tuples selected based on specific criteria
- Example: Employee relation with condition (DNO = 5)
- Conditions can be composed using AND or OR

**Derived Horizontal Fragmentation:**
- Partitioning of primary relation based on secondary relations
- Relations connected via foreign keys
- Keeps related data together across tables

**Representation:**
- Expressed as σ_C(R) in relational algebra
- C is the selection condition

**Complete Horizontal Fragmentation:**
- Conditions C1, C2, ..., Cn include all tuples
- Every tuple satisfies (C1 OR C2 OR ... OR Cn)

**Disjoint Complete Horizontal Fragmentation:**
- No tuple satisfies (Ci AND Cj) where i ≠ j
- Each tuple appears in exactly one fragment

**Reconstruction:**
- Use UNION operation to reconstruct original relation

## Vertical Fragmentation
**Definition:**
- Subset of relation created by subset of columns
- Contains values of selected columns for all rows
- No selection condition used (unlike horizontal)

**Column-Based Partitioning:**
- Each fragment has all rows but different columns
- Example: Employee fragment with Name, Birthdate, Sex, Address
- Another fragment might have salary and job information

**Role of Primary Key:**
- **Primary key must be included in every vertical fragment**
- Essential for connecting fragments
- Needed to join fragments during reconstruction
- Ensures rows can be matched across fragments

**Representation:**
- Expressed as π_L(R) in relational algebra
- L is the projection list (set of attributes)

**Complete Vertical Fragmentation:**
- Projection lists L1, L2, ..., Ln include all attributes
- Lists share only primary key of R
- L1 ∪ L2 ∪ ... ∪ Ln = ATTRS(R)
- Li ∩ Lj = PK(R) for i ≠ j

**Reconstruction:**
- Use OUTER JOIN (or OUTER UNION) operation to reconstruct original relation

## Mixed (Hybrid) Fragmentation
**Definition:**
- Combination of vertical and horizontal fragmentation
- Applies both selection and projection

**Representation:**
- Achieved by σ_C(π_L(R)) operations (or π_L(σ_C(R)))
- SELECT-PROJECT operations

**Types:**
- If C = True and L ≠ ATTRS(R): vertical fragment
- If C ≠ True and L ≠ ATTRS(R): mixed fragment
- If C = True and L = ATTRS(R): entire relation R

**Use Cases:**
- Fine-grained control over data placement
- Some sites need only certain columns for certain rows
- Example: regional office needs contact info (vertical) for regional employees (horizontal)
- Provides maximum flexibility in data distribution

## Fragmentation Schema
**Definition:**
- Definition of set of fragments (horizontal, vertical, or mixed)
- Includes all attributes and tuples in database

**Correctness Requirement:**
- Fragments must be complete (cover all data)
- For horizontal: typically disjoint (no overlapping tuples)
- No data lost during fragmentation

**Reconstructability Requirement:**
- Whole database can be reconstructed from fragments
- Apply UNION (for horizontal) or OUTER JOIN (for vertical)
- Some sequence of operations restores original relations
- Documents how relation is split and ensures valid partitioning

## Data Replication
**Definition:**
- Storing copies of data at multiple sites
- Done to minimize access time to required data

**Full Replication:**
- Entire database replicated to all sites
- Every site has complete copy
- Maximizes availability and read performance
- Requires significant storage
- Updates more complex (all copies must be updated)

**Partial Replication:**
- Only selected parts replicated to some sites
- Frequently accessed data replicated widely
- Rarely used data might exist at only one site
- Balances benefits against costs

**Replication Schema:**
- Describes which data is replicated
- Specifies where copies reside
- Used by DDBMS to route queries and ensure consistency

## Data Allocation
**Definition:**
- Also called data distribution
- Describes how fragments and replicas are placed at different sites

**Allocation Schema:**
- Specifies which fragments reside at which sites
- Guides DDBMS in query processing
- Determines where to send subqueries

**Relevance:**
- Primarily for partial replication or partitioned databases
- Not every site has all data

**Impact on Performance:**
- Placing fragments at frequently accessed sites reduces network traffic
- Reduces query latency
- Poor allocation forces remote data retrieval
- Administrators can adjust allocation as usage patterns change

## Types of Distributed Database Systems
**Homogeneous Distributed Databases:**
- All sites run identical database system software
- All sites might run Oracle, or all run DB2, or all run Sybase
- DBMS software is uniform across all sites
- Underlying operating systems may differ (Linux, Windows, Unix mix)
- Simplifies management and query processing
- All sites support same features, query language, data model
- Communication and coordination straightforward

**Heterogeneous Distributed Databases:**
- Sites run different database system software
- One site uses Oracle, another DB2, another hierarchical system, etc.
- Reflects organizational reality (accumulated different systems over time)
- More complex to manage
- Different sites support different query languages, data models, features
- DDBMS must mediate differences
- Requires translation and coordination across incompatible systems

## Federated Database Systems
**Definition:**
- Heterogeneous systems with single conceptual schema
- Each site may run different DBMS
- Data access managed through unified view

**Global Schema:**
- Provides unified view of all data across different systems
- Single conceptual global schema exists
- Federation maintains this schema

**Level of Local Autonomy:**
- Degree of local autonomy is minimum
- Each site must adhere to centralized access policy
- Coordination required to maintain global schema
- Prioritizes integration and uniformity

## Multidatabase Systems
**Definition:**
- Heterogeneous systems without single conceptual global schema
- Schema constructed dynamically as needed by applications

**Dynamic Schema Construction:**
- No pre-existing global schema
- Applications build views on the fly
- Schema created when application needs data from multiple sites

**Maximum Local Autonomy:**
- Each site maintains independence
- Can evolve schema without central coordination
- No centralized access policy required

**Tradeoff:**
- Applications handle more complexity
- Need logic to discover and integrate data dynamically
- Prioritizes autonomy over integration

## Issues in Heterogeneous Distributed Databases
**Differences in Data Models:**
- Sites use different models: relational, object-oriented, hierarchical, network, etc.
- Each model has different structures and capabilities
- Integration requires translation
- May lose some semantics during translation

**Differences in Constraints:**
- Each site has own data accessing and processing constraints
- Integrity rules may conflict
- Referential integrity differs across sites
- Domain constraints and business rules vary
- DDBMS must maintain overall consistency while navigating differences

**Differences in Query Languages:**
- Some sites use SQL, others SQL-89, SQL-92, or different languages
- Requires translation across dialects
- Must handle feature mismatches
- DDBMS maps to lowest common denominator or maintains complex translation logic

## Exam Focus Points
**Critical Definitions:**
- Distributed database (DDB): logically related databases over network
- DDBMS: manages DDB while making distribution transparent
- Transparency: hiding distribution details
- Horizontal fragmentation: tuple subsets based on selection
- Vertical fragmentation: column subsets (must include primary key)
- Full vs partial replication
- Homogeneous vs heterogeneous systems
- Federated vs multidatabase systems

**Important Comparisons:**
- Centralized vs distributed databases
- Horizontal vs vertical vs mixed fragmentation
- Full vs partial replication
- Homogeneous vs heterogeneous systems
- Federated (global schema, minimum autonomy) vs multidatabase (no global schema, maximum autonomy)
- UNION (horizontal) vs OUTER JOIN (vertical) reconstruction

**Key Rules to Memorize:**
- Primary key must be in every vertical fragment
- Horizontal fragments reconstructed with UNION
- Vertical fragments reconstructed with OUTER JOIN
- Complete horizontal fragmentation: disjoint and covers all tuples
- Complete vertical fragmentation: covers all attributes, shares only PK

**Types of Transparency (5 types):**
1. Distribution and network transparency
2. Location transparency
3. Naming transparency
4. Replication transparency
5. Fragmentation transparency

**Advantages (4 main):**
1. Increased reliability and availability
2. Improved performance
3. Easier expansion (scalability)
4. Fault tolerance (multiple nodes)

**Issues in Heterogeneous Systems (3 main):**
1. Differences in data models
2. Differences in constraints
3. Differences in query languages

**High-Probability Exam Topics:**
- Definition and characteristics of distributed databases
- Types of transparency and their meanings
- Fragmentation types with examples
- Reconstruction methods for fragments
- Replication strategies (full vs partial)
- Homogeneous vs heterogeneous comparison
- Federated vs multidatabase systems
- Role of primary key in vertical fragmentation

## Quick Final Summary
**Core Concept:**
- Distributed database: logically unified, physically distributed across network
- DDBMS manages distribution transparently

**Transparency Types:**
- Distribution/network, location, naming, replication, fragmentation

**Main Advantages:**
- Reliability, availability, performance, scalability

**Fragmentation:**
- Horizontal: tuple subsets (selection conditions), UNION reconstruction
- Vertical: column subsets (include PK), OUTER JOIN reconstruction
- Mixed: combination of both

**Replication:**
- Full: entire DB at all sites (high availability, complex updates)
- Partial: selected parts at some sites (balanced tradeoff)

**System Types:**
- Homogeneous: same DBMS everywhere (simple management)
- Heterogeneous: different DBMSs (complex, requires mediation)

**Heterogeneous Variants:**
- Federated: global schema, minimum autonomy
- Multidatabase: no global schema, maximum autonomy

**Key Challenges:**
- System complexity, consistency management, coordination overhead
- Heterogeneous issues: data models, constraints, query languages

**Reconstruction Rules:**
- Horizontal fragments → UNION
- Vertical fragments → OUTER JOIN (PK required in all fragments)
- Mixed fragments → combination of operations
