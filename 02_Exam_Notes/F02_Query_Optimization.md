# Final – Query Optimization (L14)

## What Is Query Optimization
- **Definition**: Process of selecting the most efficient execution plan from many alternatives for a given SQL query
- A single SQL query can be executed in multiple ways (different join orders, algorithms, access paths)
- Goal: Choose execution plan with lowest estimated cost
- **Why Needed**: Same query can take seconds or hours depending on execution plan chosen
- Poor plans can cause: excessive disk I/O, large intermediate results, unnecessary operations
- Optimization happens before query execution (compile time)

## Alternative Query Evaluation Plans
- **Equivalent Expressions**: Different relational algebra expressions that produce same result
- Multiple algorithms available for each operation (e.g., nested-loop join, merge join, hash join)
- Different access methods: file scan vs index scan
- Different join orders produce different intermediate result sizes
- **Example**: Filter before join vs filter after join - both correct but different costs
- Optimizer must explore these alternatives and estimate cost of each

## Cost-Based Query Optimization
- **Main Idea**: Estimate cost of each alternative plan and choose the cheapest
- Relies on statistics about data (table sizes, distinct values, data distribution)
- **Steps**:
  1. Generate equivalent logical query plans using transformation rules
  2. For each plan, consider multiple physical implementations
  3. Estimate cost of each plan using statistical information
  4. Select plan with minimum estimated cost
- **Why Preferred**: Makes decisions based on actual data characteristics, not just rules
- More accurate than heuristic-only approaches

## Heuristic Optimization
- **Heuristics**: Rules of thumb that generally improve query performance
- Applied before cost-based optimization to reduce search space
- **Common Heuristic Rules**:
  - Perform selections as early as possible (reduce data volume early)
  - Perform projections early (eliminate unnecessary attributes)
  - Combine selections and cartesian products into joins
  - Perform most restrictive selections first
- **Limitations**:
  - Don't always produce optimal plan
  - Don't consider actual data characteristics
  - May fail when data distribution is unusual
- **Example Where Heuristics Fail**: Pushing selection through join may not help if selection has low selectivity (filters very few rows)

## Equivalent Expressions
- **Definition**: Two relational algebra expressions are equivalent if they produce the same result for any database instance
- **Set Semantics**: Results treated as sets (no duplicates)
- **Multiset (Bag) Semantics**: Results may contain duplicates (more realistic for SQL)
- SQL uses multiset semantics by default (unless DISTINCT specified)
- **Purpose of Equivalence Rules**: Allow optimizer to transform query into alternative forms without changing results
- Equivalence enables exploration of different execution strategies

## Transformation of Relational Expressions
- **Purpose**: Rewrite queries into logically equivalent forms that may be more efficient
- Transformations based on equivalence rules from relational algebra
- Generate multiple alternative logical plans for same query
- Each transformation preserves query semantics (same output)
- Optimizer systematically applies transformations to explore plan space
- Transformations combined with different physical algorithms create numerous execution alternatives

## Equivalence Rules (Overview)
- **Selection Decomposition**: σθ1∧θ2(R) = σθ1(σθ2(R)) - conjunctive selections can be split
- **Selection Commutativity**: σθ1(σθ2(R)) = σθ2(σθ1(R)) - order of selections doesn't matter
- **Projection Elimination**: Remove projections that don't reduce attributes
- **Join Commutativity**: R ⋈ S = S ⋈ R - join order can be swapped
- **Join Associativity**: (R ⋈ S) ⋈ T = R ⋈ (S ⋈ T) - join grouping can change
- **Distribution of Selection over Join**: σθ(R ⋈ S) can be pushed to R or S if θ involves only those attributes
- **Distribution of Projection over Join**: Projections can sometimes be pushed before joins
- **Set Operation Rules**: Union and intersection are commutative and associative
- These rules form the basis for query transformation

## Pushing Selections
- **Why Push Early**: Reduces number of tuples processed by subsequent operations
- Smaller intermediate results mean less disk I/O and memory usage
- Particularly effective before joins (join smaller relations)
- **Effect on Intermediate Result Size**: Can dramatically reduce data volume
- **General Rule**: Push selections as far down the query tree as possible
- **Exception**: May not be beneficial if selection requires expensive index access
- **Example**: Filter students by department before joining with enrollments - processes far fewer rows in join

## Pushing Projections
- **Purpose**: Eliminate unnecessary attributes early to reduce record size
- Smaller records mean more tuples fit in memory buffers
- Reduces disk I/O for intermediate results
- **Removing Unnecessary Attributes**: Keep only columns needed for query result and join conditions
- **Effect on Join Performance**: Smaller tuples allow more to fit in memory during join
- Can enable more efficient join algorithms
- Must retain attributes needed for later operations (joins, grouping, final output)

## Join Ordering
- **Importance**: Most critical optimization decision for multi-table queries
- Different orderings can produce vastly different intermediate result sizes
- Affects overall query cost dramatically
- **Effect on Intermediate Relations**: Some orderings create huge temporary tables, others keep them small
- Number of possible orderings: n! for n tables (factorial growth)
- **General Principle**: Join smaller relations first, apply filters early
- **Example**: Joining R (1000 rows) with S (1M rows) with T (1M rows)
  - If R ⋈ S produces 10K rows, then (R ⋈ S) ⋈ T processes 10K × 1M comparisons
  - If S ⋈ T produces 100M rows, then R ⋈ (S ⋈ T) processes 1000 × 100M comparisons
  - First ordering is much better

## Enumeration of Equivalent Expressions
- **How Optimizers Generate Alternatives**:
  - Apply transformation rules systematically
  - Consider different join orders
  - Try different algorithms for each operation
  - Combine access methods (scan vs index)
- **Why Full Enumeration is Expensive**:
  - Exponential growth in number of alternatives
  - For n tables: n! possible join orders
  - Each order × multiple algorithms = millions of plans
- **Techniques to Limit Search Space**:
  - Use heuristics to prune obviously bad plans
  - Dynamic programming to avoid recomputing subplans
  - Consider only left-deep join trees (reduces possibilities)
  - Set time/space limits on optimization
  - Use interesting orders (exploiting existing sort orders)

## Database Statistics and Catalogs
- **Role**: Provide information for cost estimation without executing queries
- Essential for cost-based optimization decisions
- **Types of Stored Statistics**:
  - **nr**: Number of tuples in relation r
  - **br**: Number of blocks containing tuples of r
  - **lr**: Size of tuple in relation r (bytes)
  - **fr**: Blocking factor (tuples per block)
  - **V(A, r)**: Number of distinct values for attribute A in r
  - **Histograms**: Distribution of values for attributes
  - **Index information**: Type, height, number of leaf blocks
- **Why Approximate**: Statistics based on sampling, not full table scan
- Updated periodically, may not reflect current data exactly
- Tradeoff between accuracy and overhead of maintaining statistics

## Selectivity and Cardinality
- **Selectivity**: Fraction of tuples that satisfy a selection condition
- Estimated as: (number of tuples satisfying condition) / (total number of tuples)
- **Selection Cardinality**: Estimated number of tuples in selection result
- **Estimation for Different Conditions**:
  - **Equality (A = v)**: nr / V(A, r) assuming uniform distribution
  - **Inequality (A < v)**: Depends on value distribution, use histograms if available
  - **Conjunction (θ1 ∧ θ2)**: Multiply selectivities (assumes independence)
  - **Disjunction (θ1 ∨ θ2)**: s1 + s2 - (s1 × s2)
- **How It Affects Optimization**:
  - High selectivity (few tuples) → favor index scan
  - Low selectivity (many tuples) → favor file scan
  - Influences join ordering (do selective operations first)

## Access Path Selection
- **File Scan (Sequential Scan)**:
  - Read all blocks sequentially
  - Cost: br (number of blocks in relation)
  - Best when retrieving large portion of table
- **Index Scan**:
  - Use index to locate tuples
  - Cost depends on index type and selectivity
  - Best when retrieving small portion of table
- **Factors Affecting Choice**:
  - Selectivity of selection condition
  - Availability of appropriate index
  - Index type (primary, secondary, clustering)
  - Whether index is on search key
- **Role of Selectivity**:
  - High selectivity (< 5-10% of rows) → index scan usually better
  - Low selectivity (> 20-30% of rows) → file scan usually better
  - Crossover point depends on specific system

## Sorting in Query Optimization
- **Why Sorting is Needed**:
  - ORDER BY clause explicitly requires sorting
  - Merge join requires sorted inputs
  - Grouping (GROUP BY) can benefit from sorting
  - Duplicate elimination (DISTINCT) can use sorting
- **External Sort-Merge Overview**:
  - For data too large for memory
  - Create sorted runs that fit in memory
  - Merge runs to produce final sorted output
  - Cost: significant for large relations
- **When Sorting is Avoided**:
  - If index exists on sort attributes, traverse index (data already sorted)
  - Use hash-based algorithms instead (hash join, hash grouping)
  - If sorted order not actually needed for query result

## Join Optimization
- **Why Joins are Expensive**: Combine rows from multiple relations, potentially creating very large intermediate results
- Most costly operation in many queries
- **Nested-Loop Join**:
  - For each tuple in outer relation, scan entire inner relation
  - Simple but can be very expensive
  - Block nested-loop improves by using blocks instead of tuples
  - Indexed nested-loop uses index on inner relation
- **Sort-Merge Join**:
  - Sort both relations on join attribute
  - Merge sorted relations, matching join tuples
  - Efficient when relations already sorted or sorting cost acceptable
- **Hash Join**:
  - Partition both relations using hash function on join attribute
  - Join corresponding partitions
  - Very efficient for large relations when memory sufficient
- **Algorithm Choice**: Depends on relation sizes, available indexes, memory, whether sorted

## Execution Plans
- **Definition**: Complete specification of how to execute a query
- Includes: which algorithm for each operation, which access paths, operation order
- **Query Tree**: Graphical representation of relational algebra expression
  - Leaves are relations
  - Internal nodes are operations
- **Execution Plan**: Annotated query tree with:
  - Specific algorithms chosen (e.g., hash join vs merge join)
  - Access methods (file scan vs index scan)
  - Information flow between operations (materialization vs pipelining)
- **Relation**: Execution plan is physical realization of query tree
- Multiple execution plans possible for same query tree

## Materialization vs Pipelining
- **Materialized Evaluation**:
  - Evaluate one operation at a time
  - Write intermediate result to disk
  - Next operation reads from disk
  - Simple but involves disk I/O overhead
- **Pipelined Evaluation**:
  - Pass tuples from one operation directly to next
  - No intermediate result written to disk
  - Operations work concurrently
  - **Demand-driven**: Parent requests tuples from child
  - **Producer-driven**: Child produces and pushes tuples to parent
- **Advantages of Pipelining**:
  - Eliminates disk I/O for intermediate results
  - Faster overall execution
  - Better memory utilization
- **Limitations of Pipelining**:
  - Not possible for blocking operations (sort, hash join build, aggregation)
  - Requires sufficient pipeline buffer space
  - Some operations must see all input before producing output

## Join Trees
- **Multiple-Relation Queries**: Joining n relations has many possible orderings and tree structures
- **Tree Shapes**:
  - **Left-deep**: Right child is always base relation, left child can be subtree
  - **Right-deep**: Left child is always base relation
  - **Bushy**: Both children can be subtrees
- **Left-Deep Trees**:
  - Linear chain of joins
  - At each step, one input is base relation, other is result of previous joins
- **Why Left-Deep Trees are Preferred**:
  - Enable pipelining (intermediate results streamed to next join)
  - Reduce optimization search space (fewer possibilities to consider)
  - Work well with common join algorithms
  - Most commercial optimizers consider primarily left-deep trees
- **Tradeoff**: May not find absolute optimal plan, but optimization is much faster

## Query Optimization in Real DBMS
- **Rule-Based Optimization** (older approach):
  - Use predefined heuristics and rules
  - No cost estimation
  - Does not consider actual data distribution
  - Deprecated in modern systems
- **Cost-Based Optimization** (modern approach):
  - Estimate cost of alternative plans using statistics
  - Choose plan with lowest estimated cost
  - Adapts to actual data characteristics
  - Used by all major DBMS (Oracle, PostgreSQL, SQL Server, MySQL)
- **Oracle Example**:
  - Uses sophisticated cost-based optimizer
  - Maintains detailed statistics on tables and indexes
  - Dynamic sampling when statistics unavailable
  - Adaptive query optimization (learns from execution)
  - Query hints allow manual override of optimizer decisions
- **Common Features**: Statistics collection, cardinality estimation, cost models, plan caching

## Exam Focus Points
- **Key Definitions**: Query optimization, equivalent expressions, selectivity, cardinality, execution plan
- **Equivalence Rules**: Know major rules (selection commutativity, join associativity, distribution rules)
- **Transformation Techniques**: Pushing selections, pushing projections, join reordering
- **Cost Estimation**: How to estimate selection cardinality, join result size
- **Statistics**: What statistics are maintained (nr, br, V(A,r))
- **Access Path Selection**: When to use index scan vs file scan
- **Join Algorithms**: Understand when to use nested-loop, merge join, hash join
- **Left-Deep Trees**: Why they are preferred in optimization
- **Materialization vs Pipelining**: Advantages and limitations of each
- **Problem Types**: Given query and statistics, estimate cost; choose best join order; identify equivalent expressions
- **Heuristics vs Cost-Based**: Differences and when each is appropriate

## Quick Final Summary
- Query optimization selects most efficient execution plan from many alternatives for given SQL query
- Cost-based optimization estimates cost using database statistics and chooses cheapest plan
- Equivalent expressions allow query transformation without changing results
- Key transformations: push selections early, push projections early, reorder joins
- Equivalence rules (selection/join commutativity, associativity, distribution) enable transformations
- Join ordering is most critical optimization decision; affects intermediate result sizes dramatically
- Selectivity determines whether to use index scan (high selectivity) or file scan (low selectivity)
- Statistics (nr, br, V(A,r)) essential for cost estimation
- Join algorithms: nested-loop (simple), merge join (sorted inputs), hash join (large relations)
- Left-deep trees preferred because they enable pipelining and reduce optimization search space
- Pipelining eliminates intermediate disk I/O but not possible for blocking operations
- Modern DBMS use sophisticated cost-based optimizers with statistics and dynamic programming
- Optimization balances finding good plan vs time spent optimizing
