# Practice Questions – Distributed Databases (With Solutions)

## Section A: Multiple Choice Questions (MCQs)

1. **A distributed database is best described as:**
    - A. Multiple databases on the same server
    - B. A collection of logically related databases distributed over a computer network
    - C. A database with multiple users
    - D. A backup of a centralized database

2. **The primary purpose of a Distributed Database Management System (DDBMS) is to:**
    - A. Increase database size
    - B. Make distribution transparent to users
    - C. Reduce network traffic
    - D. Eliminate all failures

3. **Which type of transparency allows users to access any named object from any location?**
    - A. Location transparency
    - B. Replication transparency
    - C. Naming transparency
    - D. Fragmentation transparency

4. **In horizontal fragmentation, the reconstruction of the original relation is performed using:**
    - A. JOIN operation
    - B. UNION operation
    - C. INTERSECTION operation
    - D. PROJECTION operation

5. **Which of the following MUST be included in every vertical fragment?**
    - A. Foreign key
    - B. Primary key
    - C. All attributes
    - D. Selection condition

6. **Full replication means:**
    - A. Some data is replicated at all sites
    - B. The entire database is replicated to all sites
    - C. Only frequently accessed data is replicated
    - D. No replication occurs

7. **In a homogeneous distributed database system:**
    - A. All sites run different DBMS software
    - B. Each site has complete autonomy
    - C. All sites run identical DBMS software
    - D. No global schema exists

8. **Which system provides a single conceptual global schema with minimum local autonomy?**
    - A. Multidatabase system
    - B. Centralized database system
    - C. Federated database system
    - D. Heterogeneous system

9. **Which fragmentation type is represented by σ_C(π_L(R)) where both C ≠ True and L ≠ all attributes?**
    - A. Horizontal fragmentation
    - B. Vertical fragmentation
    - C. Mixed fragmentation
    - D. No fragmentation

10. **One major disadvantage of distributed databases is:**
    - A. Improved performance
    - B. Increased reliability
    - C. Increased system complexity
    - D. Easier expansion

### Answers
Q1: B  
Q2: B  
Q3: C  
Q4: B  
Q5: B  
Q6: B  
Q7: C  
Q8: C  
Q9: C  
Q10: C

--------------------------------------------------

## Section B: Short Answer Questions

1. **Differentiate between horizontal fragmentation and vertical fragmentation.**

### Solution

Horizontal fragmentation creates subsets of tuples (rows) that satisfy selection conditions, where each fragment contains complete rows but different tuples of the same table. Vertical fragmentation creates subsets by selecting specific columns, where each fragment contains all rows but different attributes. Horizontal fragments are reconstructed using UNION, while vertical fragments are reconstructed using OUTER JOIN. The primary key must be included in every vertical fragment.

---

2. **Explain why transparency is important in distributed database systems.**

### Solution

Transparency is important because it hides distribution details from users and applications, making the distributed database appear as if it were centralized. This simplifies application development since programmers don't need to embed knowledge of data placement in their code. Transparency also enables flexibility, allowing database administrators to redistribute data, add new sites, or change replication strategies without disrupting existing applications.

---

3. **State three main advantages of distributed database systems.**

### Solution

First, increased reliability and availability—if one node fails, other sites remain available to handle requests. Second, improved performance—data can be placed closer to where it's needed most, reducing access time and enabling parallel processing across sites. Third, easier expansion (scalability)—new nodes can be added incrementally without changing the entire configuration or undergoing major architectural changes.

---

4. **What are the main issues faced by heterogeneous distributed database systems?**

### Solution

Heterogeneous systems face three main issues: differences in data models across sites (relational, object-oriented, hierarchical), which require translation and may lose semantics; differences in constraints, where integrity rules and business rules may conflict across sites; and differences in query languages, requiring translation across SQL dialects or entirely different languages. The DDBMS must mediate these differences while maintaining overall consistency.

---

5. **Differentiate between federated database systems and multidatabase systems.**

### Solution

Federated database systems provide a single conceptual global schema that offers a unified view of all data across different DBMS sites, with minimum local autonomy. Multidatabase systems have no pre-existing global schema; instead, schemas are constructed dynamically as needed by applications, providing maximum local autonomy. Federated systems prioritize integration and uniformity, while multidatabase systems prioritize site independence at the cost of application complexity.

---

6. **Why must the primary key be included in every vertical fragment?**

### Solution

The primary key must be included in every vertical fragment because it is essential for connecting fragments during reconstruction. Without the primary key in each fragment, the system cannot determine which rows correspond across different fragments when performing the OUTER JOIN operation. The primary key serves as the common attribute that allows matching and reassembling the complete original relation.

---

7. **Compare between full replication and partial replication.**

### Solution

Full replication means the entire database is replicated to all sites, maximizing availability and read performance but requiring significant storage and making updates more complex since all copies must be updated. Partial replication means only selected parts are replicated to some sites, where frequently accessed data is replicated widely while rarely used data exists at only one site. Partial replication balances the benefits of replication against storage costs and update complexity.

---

8. **Explain with example how performance will be improved in a distributed database.**

### Solution

Performance improves in distributed databases by placing data closer to where it's needed most, reducing network data transfer. For example, if a company has offices in different cities, employee data for each city can be stored at the local site. Local queries about regional employees are processed locally without remote data transfer. Additionally, parallelism across sites allows different queries to execute simultaneously on different fragments, further improving overall system throughput.
