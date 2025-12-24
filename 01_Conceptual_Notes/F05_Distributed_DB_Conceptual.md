# Distributed Databases – Conceptual Understanding (L21–L22)

## Big Picture: Why Distributed Databases Exist

![Centralized vs distributed databases](../images/centralized_vs_distributed.png)
*Figure: Comparison between centralized databases and distributed databases in terms of load distribution and fault tolerance.*
This diagram shows how distribution removes single points of failure and performance bottlenecks.

Centralized databases keep all data in one location, which creates bottlenecks when many users access the system simultaneously. As organizations grow geographically, having all data in a single place means distant users experience slow access times. Additionally, a centralized system represents a single point of failure—if that one machine goes down, the entire organization loses access to its data.

Distributed databases solve these problems by spreading data across multiple networked computers. Data can be placed closer to where it's needed most, reducing access time. Multiple machines share the workload, improving performance. And if one site fails, other sites can continue operating. This architectural choice reflects the reality that modern organizations operate across multiple locations and need their data systems to match that distributed structure.

## What Is a Distributed Database?

![Distributed database architecture](../images/distributed_db_architecture.png)
*Figure: Logical view of a single database distributed physically across multiple networked sites.*
The image illustrates the separation between logical unity and physical distribution.

A distributed database (DDB) is a collection of multiple logically related databases distributed over a computer network. The key idea is logical unity with physical distribution—from the user's perspective, it appears to be a single database, but physically the data resides on multiple machines.

A transaction in a distributed database can be executed by multiple networked computers working together in a unified manner. The system processes each unit of execution (transaction) in a distributed way, coordinating actions across sites. Despite the physical separation, the database maintains logical coherence and consistency.

This definition emphasizes two aspects: the database is distributed (spread across network nodes), but it remains integrated (users see one logical database, not multiple separate ones). The distribution is an implementation detail, not something users need to manage directly.

## Distributed Database Management System (DDBMS)

A distributed database management system (DDBMS) is the software system that manages a distributed database while making the distribution transparent to the user. Its role is to hide the complexity of data distribution, making the distributed database appear as if it were centralized.

The DDBMS coordinates operations across multiple sites, handling data placement, query routing, transaction management, and consistency maintenance. When a user issues a query, the DDBMS determines which sites hold the relevant data, retrieves it, combines results if necessary, and returns the answer—all without the user needing to know where data physically resides.

This software layer provides the abstraction that makes distributed databases practical. Without it, applications would need to track data locations, manage network communication, and coordinate updates across sites manually. The DDBMS handles these operational details automatically.

## Transparency in Distributed Databases

Transparency means hiding distribution details from users and applications. The physical placement of data—which files or relations are at which network locations—remains invisible to those using the database. Users interact with the database as if it were centralized, issuing queries without specifying data locations.

This transparency is crucial because it simplifies application development and database usage. Programmers don't need to embed knowledge of data placement in their code. If the database administrator moves data to different sites for performance or reliability reasons, applications continue working without modification. The distribution becomes a configuration detail rather than something every user must understand.

Transparency also enables flexibility. The DDBMS can redistribute data, add new sites, or change replication strategies without disrupting existing applications. This separation between logical and physical organization is a fundamental principle that makes distributed databases manageable.

## Types of Transparency

**Distribution and network transparency** means users don't have to worry about operational details of the network. The communication infrastructure, network protocols, and inter-site coordination are completely hidden. Commands can be issued without considering network topology or data distribution patterns.

**Location transparency** refers to the freedom of issuing commands from any location without affecting their working. A query produces the same result regardless of which site the user connects to. The user doesn't need to know where data resides or specify site names in queries.

**Naming transparency** allows access to any named object (files, relations, tables) from any location. Objects have unique global names, and users reference them consistently regardless of their connection point. The naming system abstracts away the underlying distribution.

**Replication transparency** allows storing copies of data at multiple sites without users needing to know about the copies. The DDBMS manages replicas automatically—updating all copies when data changes and choosing which copy to read. Users see one logical data item even though multiple physical copies exist.

**Fragmentation transparency** allows a relation to be fragmented and distributed without users knowing. A table might be horizontally split (subsets of rows) or vertically split (subsets of columns) across sites, but queries reference the complete logical table. The DDBMS automatically accesses the relevant fragments and reconstructs complete results.

## Advantages of Distributed Database Systems

**Increased reliability and availability** comes from having multiple nodes. Reliability refers to system live time—the system running efficiently most of the time. Availability is the probability that the system is continuously accessible during a time interval. If one node fails in a distributed system, others remain available to handle requests. The system as a whole remains operational even with partial failures.

**Improved performance** results from keeping data closer to where it's needed most. A distributed DBMS fragments the database to minimize data management time—both access and modification operations become faster. Local sites handle local queries without remote data transfer. Parallelism across sites allows multiple operations to proceed simultaneously.

**Easier expansion (scalability)** means new nodes can be added anytime without changing the entire configuration. As data grows or new locations come online, the system accommodates them incrementally. There's no need to replace the entire infrastructure or undergo major architectural changes. The distributed design naturally supports growth.

## Data Fragmentation: Basic Idea

![Data fragmentation types](../images/fragmentation_types.png)
*Figure: Horizontal, vertical, and mixed fragmentation of relations in distributed databases.*
This diagram shows how fragmentation improves locality of access in distributed systems.

Relations are fragmented to improve performance and manageability in distributed systems. Instead of keeping entire tables at single sites, the system splits them into smaller, logically related parts. Each fragment can be stored at the site where it's accessed most frequently.

The goal is to place data close to its primary users, reducing network traffic and query response time. Fragmentation also enables parallelism—different sites can process different fragments simultaneously. Additionally, smaller fragments can be more manageable than large monolithic tables, especially for maintenance and backup operations.

Fragmentation is transparent to users. Queries reference complete relations, and the DDBMS automatically determines which fragments to access and how to combine them. The fragmentation strategy becomes a performance tuning decision that can be adjusted without affecting application code.

## Horizontal Fragmentation

Horizontal fragmentation creates a horizontal subset of a relation containing those tuples that satisfy selection conditions. Each fragment contains complete rows but only those rows matching specific criteria. For example, fragmenting an Employee relation by department number (DNO = 5) creates a subset containing all employees in that department.

Selection conditions may be composed of several conditions connected by AND or OR, allowing flexible partitioning strategies. The key insight is tuple-based partitioning—each fragment contains different rows of the same table, with all columns preserved in each fragment.

**Derived horizontal fragmentation** is partitioning of a primary relation based on secondary relations that are related via foreign keys. If you fragment a Department relation by location, you might derive fragments of the Employee relation based on which department each employee belongs to. This keeps related data together across tables.

Horizontal fragmentation is represented by a selection operation σ_C(R) in relational algebra. Complete horizontal fragmentation ensures every tuple appears in exactly one fragment—the conditions C1, C2, ..., Cn cover all tuples (every tuple satisfies C1 OR C2 OR ... OR Cn), and the fragments are disjoint (no tuple satisfies Ci AND Cj where i ≠ j). Reconstruction uses UNION operations.

## Vertical Fragmentation

Vertical fragmentation creates a subset of a relation by selecting specific columns. A vertical fragment contains values of selected columns for all rows. Unlike horizontal fragmentation, there's no selection condition—you're choosing which columns to include, not which rows.

Consider an Employee relation with many columns. A vertical fragment might keep only Name, Birthdate, Sex, and Address columns. Another fragment might keep salary and job information. Each fragment has all rows but different columns.

**The primary key must be included in every vertical fragment.** This is essential because it connects the fragments—you need the key to join fragments back together during reconstruction. Without the primary key in each fragment, you couldn't determine which rows correspond across fragments.

Vertical fragmentation is represented by a projection operation π_L(R) in relational algebra. Complete vertical fragmentation means the projection lists L1, L2, ..., Ln include all attributes but share only the primary key: L1 ∪ L2 ∪ ... ∪ Ln = all attributes of R, and Li ∩ Lj = primary key only for i ≠ j. Reconstruction uses OUTER JOIN operations.

## Mixed (Hybrid) Fragmentation

Mixed fragmentation combines horizontal and vertical fragmentation, applying both selection and projection. This is achieved by σ_C(π_L(R)) operations—first selecting certain rows, then projecting certain columns, or vice versa.

If C = True (select all tuples) and L ≠ all attributes, you get a vertical fragment. If C ≠ True and L ≠ all attributes, you get a true mixed fragment. If C = True and L = all attributes, the entire relation R is considered a fragment itself.

Mixed fragmentation is useful when you need fine-grained control over data placement. Some sites might need only certain columns for certain rows. For example, a regional office might need only employee contact information (vertical subset) for employees in that region (horizontal subset). Combining both types of fragmentation provides maximum flexibility in optimizing data distribution.

## Fragmentation Schema

A fragmentation schema is a definition of the set of fragments (horizontal, vertical, or mixed) that includes all attributes and tuples in the database. The schema must satisfy the condition that the whole database can be reconstructed from fragments by applying UNION (for horizontal) or OUTER JOIN (for vertical) operations.

This reconstructability requirement is fundamental—you must be able to get back the complete original relation from its fragments. No data should be lost or duplicated incorrectly during fragmentation. The schema documents how the relation is split and ensures the fragments form a valid, complete partitioning.

Correctness means fragments are complete (cover all data) and, for horizontal fragmentation, typically disjoint (no overlapping tuples). The schema provides the blueprint for how data is distributed and how to reassemble it when needed.

## Data Replication

![Data replication and allocation](../images/replication_allocation.png)
*Figure: Full and partial replication of data fragments across distributed sites.*
The image highlights the tradeoff between availability and update complexity in replication strategies.

Data replication means storing copies of data at multiple sites. This is done to minimize access time to required data—if data is replicated to the site where it's frequently accessed, queries don't need to travel across the network to retrieve it.

**Full replication** means the entire database is replicated to all sites. Every site has a complete copy. This maximizes availability and read performance but requires significant storage and makes updates more complex (all copies must be updated).

**Partial replication** means only selected parts of the database are replicated to some sites. Frequently accessed data might be replicated widely, while rarely used data might exist at only one site. This balances the benefits of replication (faster access, higher availability) against its costs (storage overhead, update coordination).

The replication schema describes which data is replicated and where copies reside. The DDBMS uses this schema to route queries to appropriate replicas and to ensure all replicas remain consistent when updates occur.

## Data Allocation

Data allocation (also called data distribution) describes how fragments and replicas are placed at different sites of the distributed database. This is relevant primarily in partial replication or partitioned databases, where not every site has all data.

Allocation decisions matter significantly for performance. Placing fragments at the sites where they're accessed most frequently reduces network traffic and query latency. Poor allocation forces queries to retrieve data remotely, degrading performance.

The allocation schema specifies which fragments reside at which sites. This schema guides the DDBMS in query processing—determining where to send subqueries and how to combine results. Administrators can adjust allocation strategies as usage patterns change, relocating fragments to optimize system performance without altering the logical database structure.

## Types of Distributed Database Systems

![Homogeneous vs heterogeneous systems](../images/homogeneous_vs_heterogeneous.png)
*Figure: Comparison between homogeneous and heterogeneous distributed database systems.*
This diagram demonstrates why heterogeneous systems introduce additional integration challenges.

**Homogeneous distributed database systems** have all sites running identical database system software. Every site might run Oracle, or all run DB2, or all run Sybase—the point is uniformity of the DBMS software. The underlying operating systems may differ (a mixture of Linux, Windows, Unix, etc.), but the database management software is the same everywhere.

This uniformity simplifies management and query processing. The DDBMS can rely on all sites supporting the same features, query language, and data model. Communication and coordination are straightforward because all sites "speak the same language."

**Heterogeneous distributed database systems** have sites running different database system software. One site might use Oracle, another DB2, another MongoDB, another a hierarchical system. This heterogeneity reflects organizational reality—companies often accumulate different systems over time, and mergers combine disparate technologies.

Heterogeneous systems are more complex to manage. Different sites may support different query languages, data models, and features. The DDBMS must mediate these differences, translating queries and coordinating operations across incompatible systems.

## Federated and Multidatabase Systems

**Federated database management systems** are heterogeneous systems where each site may run a different database system, but data access is managed through a single conceptual schema. There's a global schema that provides a unified view of all the data across different systems.

The degree of local autonomy in federated systems is minimum. Each site must adhere to a centralized access policy. The federation imposes coordination to maintain the global schema and ensure consistent access. This approach prioritizes integration and uniformity across the distributed heterogeneous systems.

**Multidatabase systems** have no single conceptual global schema. Instead, a schema is constructed dynamically as needed by application software. When an application needs to access data from multiple sites, it builds a view of that data on the fly rather than relying on a pre-existing global schema.

Multidatabase systems maximize local autonomy. Each site maintains its independence and can evolve its schema without coordinating with a central authority. The tradeoff is that applications must handle more complexity—they need logic to discover and integrate data from different sources dynamically.

## Issues in Heterogeneous Distributed Databases

**Differences in data models** create fundamental challenges. Sites might use relational models, object-oriented models, hierarchical models, network models, or other approaches. Each model has different structures and capabilities. Integrating data across these models requires translation and may lose some semantics in the process.

**Differences in constraints** mean each site may have its own data accessing and processing constraints. One site's integrity rules might conflict with another's. Referential integrity, domain constraints, and business rules may differ. The DDBMS must navigate these differences while maintaining overall consistency.

**Differences in query languages** add complexity. Some sites may use SQL, others SQL-89, others SQL-92, and some may use entirely different languages. Translating queries across these variants requires careful handling of dialect differences and feature mismatches. The DDBMS must either map queries to the lowest common denominator or maintain complex translation logic for each combination of languages.

These issues make heterogeneous distributed databases significantly more challenging than homogeneous ones. They require sophisticated middleware and careful design to achieve integration while respecting local autonomy and system diversity.

## What This File Helps You Understand

This conceptual file builds your intuition about distributed database systems—why they exist, how they organize data, and what tradeoffs they involve. It explains the reasoning behind fragmentation, replication, and transparency rather than just defining them.

Use this file first when learning distributed databases. Understanding why data is fragmented horizontally versus vertically, or why transparency matters, makes the technical details in exam-focused notes much clearer. When you see concepts like "derived horizontal fragmentation" or "allocation schema," you'll understand the purpose behind them.

For example, when you learn that horizontal fragmentation uses selection conditions while vertical fragmentation includes the primary key in every fragment, you'll understand these aren't arbitrary rules—they're necessary for reconstructing the original relation correctly. Horizontal fragments need disjoint conditions to avoid duplication; vertical fragments need the key to join them back together.

Similarly, understanding the tradeoff between full and partial replication helps you reason about system design choices. Full replication maximizes availability but complicates updates. Partial replication optimizes storage but requires careful allocation decisions. These aren't just facts to memorize—they're design considerations that inform real database deployments.

For exam preparation, you'll also need the detailed exam-oriented notes with precise definitions, formal notation, and specific examples. That file is optimized for test-taking. Use this conceptual file to build understanding first, then use the exam file to memorize specifics. When exam questions ask "why" or "explain the purpose," your conceptual understanding will help you construct clear answers rather than just recalling memorized facts.

Study flow: Read this conceptual file to grasp the big picture and motivation behind each technique. Then study the exam file for exact terminology, notation, and specific details. When you forget why something matters or how pieces fit together, return here to refresh your intuition. The two files work together—this one builds mental models, the other provides exam-ready specifics.