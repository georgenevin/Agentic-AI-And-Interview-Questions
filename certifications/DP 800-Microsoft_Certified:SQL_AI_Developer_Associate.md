# DP-800 Complete Study Notes: SQL AI Developer Associate

These study notes cover all three domains of [Exam DP-800: Developing AI-Enabled Database Solutions](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-800) for the [Microsoft Certified: SQL AI Developer Associate](https://learn.microsoft.com/en-us/credentials/certifications/developing-ai-enabled-database-solutions/) certification. Everything is written in simple English with step-by-step T-SQL examples for SQL Server 2025, Azure SQL Database, Azure SQL Managed Instance, and SQL Database in Microsoft Fabric.

---

## Part 0: How to Think Like a T-SQL Pro

Before diving into advanced DP-800 features, you need to be comfortable reading and writing clean, fast [Transact-SQL (T-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/tutorial-writing-transact-sql-statements?view=sql-server-ver17) queries and stored procedures.

### 1. How You Write SQL vs. How SQL Actually Runs It

Most beginners think SQL reads a query from top to bottom starting with `SELECT`. **It does not.** According to Microsoft's [Logical Processing Order of the SELECT Statement](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql?view=sql-server-ver17), SQL Server runs your query in this exact order:

| Step | Clause | What SQL Server Does | Common Mistake This Fixes |
| :--- | :--- | :--- | :--- |
| **1** | [`FROM` & `JOIN`](https://learn.microsoft.com/en-us/sql/t-sql/queries/from-transact-sql?view=sql-server-ver17) | Grabs the tables and matches rows using your `ON` condition. | Filtering a `LEFT JOIN` table inside `WHERE` instead of `ON` accidentally turns it into an `INNER JOIN`. |
| **2** | [`WHERE`](https://learn.microsoft.com/en-us/sql/t-sql/queries/where-transact-sql?view=sql-server-ver17) | Filters raw rows **before** any grouping or totals happen. | You cannot use `SUM()`, `COUNT()`, or a `SELECT` alias inside `WHERE` because `SELECT` has not run yet. |
| **3** | [`GROUP BY`](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-group-by-transact-sql?view=sql-server-ver17) | Puts remaining rows into buckets (e.g., one bucket per `CustomerID`). | Every column in `SELECT` must either be in `GROUP BY` or inside an aggregate like `SUM()` or `COUNT()`. |
| **4** | [`HAVING`](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-having-transact-sql?view=sql-server-ver17) | Filters the **grouped buckets** after totals are calculated. | Do not put simple row filters in `HAVING`—filter raw rows early in `WHERE`. |
| **5** | [`SELECT`](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-transact-sql?view=sql-server-ver17) | Picks columns, runs window functions (`OVER`), and creates aliases (`AS TotalSpent`). | Aliases created here can **only** be used in Step 6 (`ORDER BY`). |
| **6** | [`ORDER BY` & `TOP`](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-order-by-clause-transact-sql?view=sql-server-ver17) | Sorts the final rows and limits how many rows are returned. | Never put `ORDER BY` inside a view unless paired with `TOP` or `OFFSET-FETCH`. |

```sql
-- Example: Reading a Query in Logical Execution Order
SELECT TOP (5)                                    -- Step 5 & 6: Pick columns, alias them, take top 5
    c.CustomerID,
    c.CustomerName,
    COUNT(o.OrderID) AS TotalOrders,
    SUM(o.OrderAmount) AS TotalSpent
FROM dbo.Customers AS c                           -- Step 1a: Start with Customers table
INNER JOIN dbo.Orders AS o                        -- Step 1b: Match rows in Orders table
    ON c.CustomerID = o.CustomerID
WHERE o.OrderDate >= '2026-01-01'                 -- Step 2: Keep only 2026 orders (raw row filter)
GROUP BY c.CustomerID, c.CustomerName             -- Step 3: Bucket rows by customer
HAVING SUM(o.OrderAmount) >= 500.00               -- Step 4: Keep only customers who spent >= 500
ORDER BY TotalSpent DESC;                         -- Step 6: Sort highest spenders first (can use alias!)
```

### 2. The 5-Step Recipe to Write Any Query from Scratch

1. **Pick your tables (`FROM` & `JOIN`):** Use short aliases (`c`, `o`). Use `INNER JOIN` for matching rows only, and `LEFT JOIN` to keep all rows from the left table even when there is no match.
2. **Filter early (`WHERE`):** Throw away unwanted rows right away.
3. **Decide: summary or detail? (`GROUP BY` vs. `OVER`):** Use `GROUP BY` for one summary row per group. Use a [Window Function (`OVER`)](https://learn.microsoft.com/en-us/sql/t-sql/queries/select-over-clause-transact-sql?view=sql-server-ver17) to keep every row while showing a rank or running total.
4. **Filter totals (`HAVING`):** Only use this for conditions on aggregates like `COUNT(*) > 3`.
5. **Fill in `SELECT` and `ORDER BY` last.**

```sql
-- Classic Exam Pattern: Find customers who have NEVER placed an order
SELECT c.CustomerID, c.CustomerName               -- Step 3: Return unmatched customers
FROM dbo.Customers AS c                           -- Step 1a: Start with all customers
LEFT JOIN dbo.Orders AS o                         -- Step 1b: Try to match orders (NULL if none)
    ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;                          -- Step 2: Keep only rows with no matching order
```

### 3. Seven Golden Habits of Fast T-SQL

1. **Write SARGable queries:** Never wrap an indexed column in a function inside `WHERE` (like `YEAR(OrderDate) = 2026`). Keep the column clean so SQL can use an Index Seek.
2. **Think in sets, not loops:** Avoid `WHILE` loops and cursors; use set-based `UPDATE`, `CASE`, and window functions.
3. **Use CTEs ([`WITH`](https://learn.microsoft.com/en-us/sql/t-sql/queries/with-common-table-expression-transact-sql?view=sql-server-ver17)):** Break big queries into small, readable steps.
4. **Handle `NULL` safely:** Use `IS NULL` / `IS NOT NULL` (never `= NULL`) and [`COALESCE`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/coalesce-transact-sql?view=sql-server-ver17) for math.
5. **Use `NOT EXISTS` instead of `NOT IN`:** `NOT IN` returns zero rows if the subquery contains even one `NULL`.
6. **Never use `SELECT *` in production:** Pulling huge `JSON` or `VECTOR(1536)` columns unnecessarily kills performance.
7. **Match data types:** Comparing `NVARCHAR` to `VARCHAR` causes implicit conversions that break index seeks.

```sql
-- GOOD QUERY: Index-friendly predicates, explicit columns, safe NULL handling
SELECT
    o.OrderID,
    o.CustomerCode,
    o.OrderDate,
    o.SubTotal + COALESCE(o.TaxAmount, 0.00) AS FinalTotal -- Step 3: Safe math if TaxAmount is NULL
FROM dbo.Orders AS o                                       -- Step 1: Read Orders table
WHERE o.OrderDate >= '2026-01-01'                          -- Step 2a: SARGable date range (Index Seek)
  AND o.OrderDate <  '2027-01-01'
  AND o.CustomerCode LIKE 'VIP%'                           -- Step 2b: Trailing wildcard uses Index Seek
  AND NOT EXISTS (                                         -- Step 2c: Safe with NULLs, stops at 1st match
      SELECT 1
      FROM dbo.InactiveReps AS r
      WHERE r.RepID = o.SalesRepID
  );
```

### 4. Practical Tips for Writing Better SQL Queries & Stored Procedures

* **Use [`EXISTS`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/exists-transact-sql?view=sql-server-ver17) instead of `COUNT(*) > 0`:** `EXISTS` stops the millisecond it finds the first match.
* **Use `UNION ALL` instead of `UNION`:** `UNION` sorts the entire result set to remove duplicates. Use `UNION ALL` when duplicates are not an issue.
* **Always qualify objects with the schema name (`dbo.Orders`):** Helps SQL Server reuse cached execution plans.
* **Always use [`SCOPE_IDENTITY()`](https://learn.microsoft.com/en-us/sql/t-sql/functions/scope-identity-transact-sql?view=sql-server-ver17)—never `@@IDENTITY`:** `SCOPE_IDENTITY()` returns the ID created by *your* insert, not a background trigger.
* **Keep transactions short:** Do validation, lookups, and external REST/AI calls **outside** `BEGIN TRANSACTION`.
* **Use `#TempTables` for large datasets, `@TableVariables` only for tiny ones (~100 rows or fewer).**
* **Prevent SQL Injection in dynamic SQL with [`sp_executesql`](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql?view=sql-server-ver17):** Never concatenate user input directly into a SQL string (always check AI-generated dynamic SQL for this!).
  ```sql
  -- Step 1: Define parameterized SQL string
  DECLARE @sql NVARCHAR(MAX) = N'SELECT OrderID, OrderTotal FROM dbo.Orders WHERE CustomerID = @CustID;';
  -- Step 2: Execute safely by passing typed parameter
  EXEC sp_executesql @sql, N'@CustID INT', @CustID = 42;
  ```
* **Avoid the `sp_` prefix for user stored procedures:** SQL Server always checks the `master` database first for `sp_` names.

### 5. Step-by-Step Guide: How to Write Complex Stored Procedures

Every production [Stored Procedure](https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/stored-procedures-database-engine?view=sql-server-ver17) follows the same **6-step blueprint**:
1. **Define the Contract:** Schema name + input parameters + `OUTPUT` parameters.
2. **Turn On Safety Switches:** [`SET NOCOUNT ON;`](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-nocount-transact-sql?view=sql-server-ver17) and [`SET XACT_ABORT ON;`](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-xact-abort-transact-sql?view=sql-server-ver17).
3. **Validate Inputs First (Fail Fast):** Reject bad inputs immediately with [`THROW`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/throw-transact-sql?view=sql-server-ver17).
4. **Open `BEGIN TRY` and `BEGIN TRANSACTION`:** Wrap multi-table writes so they succeed or fail together.
5. **Do the Core Work in Small Steps:** Use variables, CTEs/temp tables, and set-based SQL.
6. **Commit or Rollback (`BEGIN CATCH`):** Commit at the end of `TRY`; in `CATCH`, check `IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;` then `THROW;`.

```sql
-- STEP 1: Name + Input/Output Parameters
CREATE PROCEDURE dbo.PlaceCustomerOrder
    @CustomerID  INT,
    @ProductID   INT,
    @Quantity    INT,
    @NewOrderID  INT OUTPUT
AS
BEGIN
    -- STEP 2: Turn on safety switches
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    -- STEP 3: Validate inputs early (Fail Fast)
    IF @CustomerID IS NULL OR @CustomerID <= 0
        THROW 50001, 'CustomerID must be a positive number.', 1;
    IF @Quantity IS NULL OR @Quantity <= 0
        THROW 50002, 'Quantity must be greater than zero.', 1;

    DECLARE @UnitPrice DECIMAL(10,2), @CurrentStock INT;

    -- STEP 4: Start TRY block and Transaction
    BEGIN TRY
        BEGIN TRANSACTION;

            -- STEP 5a: Read price and stock (UPDLOCK prevents concurrent overselling)
            SELECT @UnitPrice = BasePrice, @CurrentStock = StockQuantity
            FROM dbo.Products WITH (UPDLOCK)
            WHERE ProductID = @ProductID;

            IF @UnitPrice IS NULL THROW 50003, 'Product does not exist.', 1;
            IF @CurrentStock < @Quantity THROW 50004, 'Not enough stock available.', 1;

            -- STEP 5b: Insert the new order and capture its ID
            INSERT INTO dbo.Orders (CustomerID, OrderDate, OrderTotal, OrderStatus)
            VALUES (@CustomerID, GETUTCDATE(), @UnitPrice * @Quantity, 'Pending');

            SET @NewOrderID = SCOPE_IDENTITY();

            -- STEP 5c: Reduce product stock
            UPDATE dbo.Products
            SET StockQuantity = StockQuantity - @Quantity
            WHERE ProductID = @ProductID;

        -- STEP 6a: Save all changes permanently
        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        -- STEP 6b: Undo all changes if a transaction is still open, then re-throw error
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
        THROW;
    END CATCH
END;
GO

-- Calling the stored procedure with an OUTPUT parameter:
DECLARE @CreatedID INT;
EXEC dbo.PlaceCustomerOrder @CustomerID = 1, @ProductID = 10, @Quantity = 2, @NewOrderID = @CreatedID OUTPUT;
SELECT @CreatedID AS CreatedOrderID;
```

---

## Part 1: Design and Develop Database Solutions (Domain 1: 35–40%)

### 1. Choosing the Right SQL Platform (PaaS vs. IaaS vs. Fabric)

| Platform | Service Type | Key Features & When to Pick It |
| :--- | :--- | :--- |
| **[Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview)** | **PaaS** (Managed DB) | Best for modern cloud apps. Includes **[Hyperscale](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tier-hyperscale)** (auto-expanding storage up to 128 TB) and **[Serverless](https://learn.microsoft.com/en-us/azure/azure-sql/database/serverless-tier-overview)** (auto-scales compute and **auto-pauses** when idle—pay only for storage). |
| **[Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview)** | **PaaS** (Managed Instance) | Near 100% SQL Server Enterprise compatibility. Supports **SQL Server Agent**, **Service Broker**, **Database Mail**, **Linked Servers**, cross-DB 3-part naming (`DB.Schema.Table`), and native VNet isolation. |
| **[SQL Server on Azure VM](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview)** | **IaaS** (OS + SQL control) | Full Windows/Linux OS control. Install **SQL IaaS Agent Extension** for automated backups, patching, Key Vault integration, and Best Practices Assessment. Supports Always On Availability Groups & FCI. |
| **[SQL Database in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/database/sql/overview)** | **SaaS** (Azure SQL engine) | **Automatic Mirroring** copies `INSERT`/`UPDATE`/`DELETE` changes into **OneLake as Delta Parquet files** with zero ETL. Query via the read-only **SQL Analytics Endpoint** (supports 3-part cross-DB joins with Lakehouses/Warehouses). |

### 2. Choosing the Right Table Type

| Table Type | Exam Keywords | Simple Explanation |
| :--- | :--- | :--- |
| **[Temporal Table](https://learn.microsoft.com/en-us/sql/relational-databases/tables/temporal-tables?view=sql-server-ver17)** | Point-in-time history, audit trail, "price last Tuesday?" | Automatically saves old versions of updated/deleted rows into a history table with timestamps. |
| **[Ledger Table](https://learn.microsoft.com/en-us/sql/relational-databases/security/ledger/ledger-overview?view=sql-server-ver17)** | Tamper-evident, cryptographic proof for auditors | Uses cryptographic hashing so even a DBA cannot secretly alter rows without being caught. |
| **[Graph Table](https://learn.microsoft.com/en-us/sql/relational-databases/graphs/sql-graph-overview?view=sql-server-ver17)** | Social networks, fraud rings, supply chains | Uses **Node** tables (hidden `$node_id`) and **Edge** tables (hidden `$edge_id`, `$from_id`, `$to_id`), queried with `MATCH`. |
| **[In-Memory OLTP](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/overview-and-usage-scenarios?view=sql-server-ver17)** | Extreme low latency, lock-free high throughput | Stored completely in RAM (`MEMORY_OPTIMIZED = ON`) on SQL Server, Azure SQL DB (Business Critical), and MI (Business Critical). |
| **[External Table](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql?view=sql-server-ver17)** | Query Parquet/CSV in Data Lake without copying | Reads files directly from cloud storage as if they were a local SQL table. |

```sql
-- 1. TEMPORAL TABLE (Always name HISTORY_TABLE in production; HIDDEN hides period columns from SELECT *)
CREATE TABLE dbo.Products (
    ProductID INT PRIMARY KEY,
    ProductName NVARCHAR(100) NOT NULL,
    Price DECIMAL(10,2) NOT NULL,
    ValidFrom DATETIME2 GENERATED ALWAYS AS ROW START HIDDEN NOT NULL,
    ValidTo   DATETIME2 GENERATED ALWAYS AS ROW END HIDDEN NOT NULL,
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo)
)
WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.ProductsHistory));

-- Step 1: Query exact state at a point in time (other clauses: FROM..TO, BETWEEN..AND, CONTAINED IN, ALL)
SELECT ProductID, ProductName, Price
FROM dbo.Products
FOR SYSTEM_TIME AS OF '2026-10-01T12:00:00';

-- 2. LEDGER TABLE (Tamper-evident)
CREATE TABLE dbo.AccountBalances (
    AccountID INT PRIMARY KEY,
    CustomerName NVARCHAR(100) NOT NULL,
    Balance DECIMAL(18,2) NOT NULL
)
WITH (SYSTEM_VERSIONING = ON, LEDGER = ON);

-- Step 1: Cryptographically verify no rows were tampered with
EXECUTE sp_verify_database_ledger_from_digest_storage;

-- 3. GRAPH TABLES (Nodes + Edges + Inserting Edges + 2-Hop MATCH)
CREATE TABLE dbo.Person (PersonID INT PRIMARY KEY, Name NVARCHAR(50)) AS NODE;
CREATE TABLE dbo.Friends (SinceDate DATE) AS EDGE;

-- Step 1: Insert an edge using the hidden $node_id from both Node rows
INSERT INTO dbo.Friends ($from_id, $to_id, SinceDate)
SELECT p1.$node_id, p2.$node_id, '2025-05-01'
FROM dbo.Person AS p1, dbo.Person AS p2
WHERE p1.Name = 'Alice' AND p2.Name = 'Bob';

-- Step 2: Traverse 2 hops (Friends of Friends) using separate edge aliases (f1, f2)
SELECT FriendOfFriend.Name
FROM dbo.Person AS Person1, dbo.Friends AS f1, dbo.Person AS Friend,
     dbo.Friends AS f2, dbo.Person AS FriendOfFriend
WHERE MATCH(Person1-(f1)->Friend-(f2)->FriendOfFriend)
  AND Person1.Name = 'Alice';
```

#### Common SQL Graph Troubleshooting ([`MATCH`](https://learn.microsoft.com/en-us/sql/t-sql/queries/match-sql-graph?view=sql-server-ver17) & [`SHORTEST_PATH`](https://learn.microsoft.com/en-us/sql/t-sql/queries/match-sql-graph?view=sql-server-ver17#shortest_path))

| Challenge | Cause | Solution |
| :--- | :--- | :--- |
| **Query returns no results** | Arrow direction in `MATCH` doesn't match how edges were inserted. | Match `$from_id -> $to_id` direction (e.g., `Employee-(ReportsTo)->Manager`). |
| **Syntax error with repeated edge** | Same edge alias used multiple times in one `MATCH` pattern. | Use separate aliases (`f1`, `f2`) for each traversal of the same edge type. |
| **`SHORTEST_PATH` query fails** | Node/edge tables are missing `FOR PATH`. | Add `FOR PATH` to all tables participating in variable-length matching. |
| **Edge references nonexistent nodes** | Business key IDs were inserted instead of `$node_id`. | Always select `$node_id` from node tables when inserting `$from_id` / `$to_id`. |

### 3. Table Design, Constraints, `IDENTITY` vs. `SEQUENCE`, and Indexes

* **Analytics Design:** **Fact Tables** store measurable events/numbers (`SalesAmount`, `Quantity`); **Dimension Tables** store descriptive context (`Customer`, `Product`).
* **[Constraints](https://learn.microsoft.com/en-us/sql/relational-databases/tables/primary-and-foreign-key-constraints?view=sql-server-ver17):** Enforced at the database engine level (`PRIMARY KEY`, `FOREIGN KEY` with `ON DELETE CASCADE / SET NULL / SET DEFAULT`, `UNIQUE`, `CHECK`, `DEFAULT`). **Exam Trap:** SQL Server does **not** automatically index Foreign Key columns—create nonclustered indexes on them for fast joins.
* **`IDENTITY` vs. [`SEQUENCE`](https://learn.microsoft.com/en-us/sql/relational-databases/sequence-numbers/sequence-numbers?view=sql-server-ver17):** `IDENTITY` is tied to one table column. `SEQUENCE` is independent, can be **shared across multiple tables**, and read **before** inserting via `NEXT VALUE FOR` (defaults to `BIGINT` if `AS INT` is omitted).
* **[Index Types](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described?view=sql-server-ver17):** Clustered (1 per table, sorts actual rows), Nonclustered (separate lookup), Covering (`INCLUDE` avoids Key Lookups), Filtered (`WHERE` indexes a subset), and **[Nonclustered Columnstore Index (NCCI)](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview?view=sql-server-ver17)** (compressed column copy alongside rowstore for real-time analytics).

```sql
-- Step 1: Create a Sequence and use it before/during INSERT
CREATE SEQUENCE dbo.InvoiceSeq AS INT START WITH 1000 INCREMENT BY 1;
INSERT INTO dbo.Invoices (InvoiceNumber, Amount)
VALUES (NEXT VALUE FOR dbo.InvoiceSeq, 250.00);

-- Step 2: Covering Index (eliminates Key Lookups) + Filtered Index + Nonclustered Columnstore Index
CREATE NONCLUSTERED INDEX IX_Orders_Customer ON dbo.Orders (CustomerID) INCLUDE (OrderTotal, OrderDate);
CREATE NONCLUSTERED INDEX IX_Orders_Pending  ON dbo.Orders (OrderDate) WHERE OrderStatus = 'Pending';
CREATE NONCLUSTERED COLUMNSTORE INDEX NCCI_Product_Analytics ON dbo.Products (Price, StockQuantity, Category, ProductName);
```

### 4. Table Partitioning (High-Frequency Exam Topic)

[Table Partitioning](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/partitioned-tables-and-indexes?view=sql-server-ver17) splits huge tables into horizontal slices for **partition elimination** and instant **partition switching**.
* **`RANGE RIGHT` for dates:** Keeps the boundary date in the **right (newer)** partition. Four boundaries = **five** partitions.
* **Composite PK Alignment:** Every unique index (including the Primary Key) on a partitioned table **must include the partitioning column** (`OrderDate`).

```sql
-- Step 1: Create Partition Function (4 boundaries = 5 partitions)
CREATE PARTITION FUNCTION PF_OrderDate (DATE)
AS RANGE RIGHT FOR VALUES ('2025-01-01', '2025-04-01', '2025-07-01', '2025-10-01');

-- Step 2: Create Partition Scheme mapped to single PRIMARY filegroup
CREATE PARTITION SCHEME PS_OrderDate
AS PARTITION PF_OrderDate ALL TO ([PRIMARY]);

-- Step 3: Create Partitioned Table (OrderDate MUST be part of the Primary Key)
CREATE TABLE dbo.OrdersPartitioned (
    OrderID BIGINT IDENTITY(1,1),
    OrderDate DATE NOT NULL,
    TotalAmount DECIMAL(12,2) NOT NULL,
    CONSTRAINT PK_OrdersPartitioned PRIMARY KEY (OrderID, OrderDate)
) ON PS_OrderDate(OrderDate);

-- Step 4: Verify which partition each row landed in
SELECT $PARTITION.PF_OrderDate(OrderDate) AS PartitionNumber, COUNT(*) AS RowCountInPartition
FROM dbo.OrdersPartitioned
GROUP BY $PARTITION.PF_OrderDate(OrderDate);
```

### 5. Programmability: Views, Functions (TVFs), and Triggers

```sql
-- 1. VIEW WITH CHECK OPTION (Blocks inserts/updates that violate the view's WHERE filter)
CREATE VIEW dbo.ActiveCustomers AS
SELECT CustomerID, CustomerName, IsActive
FROM dbo.Customers
WHERE IsActive = 1
WITH CHECK OPTION;
GO

-- 2. INLINE TABLE-VALUED FUNCTION (iTVF - Fastest TVF, expanded like a view) + CROSS APPLY
CREATE FUNCTION dbo.GetTopOrders (@CustomerID INT)
RETURNS TABLE
AS
RETURN (
    SELECT TOP (3) OrderID, OrderDate, OrderTotal
    FROM dbo.Orders
    WHERE CustomerID = @CustomerID
    ORDER BY OrderTotal DESC
);
GO

-- Step 1: Outer query reads Customers; Step 2: CROSS APPLY calls GetTopOrders once per customer
SELECT c.CustomerName, o.OrderID, o.OrderTotal
FROM dbo.Customers AS c
CROSS APPLY dbo.GetTopOrders(c.CustomerID) AS o;
GO

-- 3. AFTER TRIGGER (Runs inside the write transaction; never put slow HTTP/AI calls here)
CREATE TRIGGER dbo.trg_LogProductUpdate ON dbo.Products AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    -- Step 1: Read updated rows from virtual 'inserted' table and log them
    INSERT INTO dbo.AuditLog (TableName, ActionType, ChangedAt)
    SELECT 'Products', 'UPDATE', GETUTCDATE() FROM inserted;
END;
```

#### Choosing the Right Programmability Object

| Capability | [Views](https://learn.microsoft.com/en-us/sql/relational-databases/views/views?view=sql-server-ver17) | [Stored Procedures](https://learn.microsoft.com/en-us/sql/relational-databases/stored-procedures/stored-procedures-database-engine?view=sql-server-ver17) | [Functions](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/user-defined-functions?view=sql-server-ver17) | [Triggers](https://learn.microsoft.com/en-us/sql/relational-databases/triggers/dml-triggers?view=sql-server-ver17) |
| :--- | :--- | :--- | :--- | :--- |
| **Accept parameters** | No | Yes | Yes | No |
| **Modify data** | Limited | Yes | No | Yes |
| **Return result sets** | Yes | Yes | Yes (TVFs) | No (not recommended) |
| **Use in `SELECT` / `JOIN`** | Yes | No | Yes | No |
| **Transaction control** | No | Yes | No | Yes (can `ROLLBACK`) |
| **Automatic execution** | No | No | No | Yes |
| **Execution plan caching** | Yes (via outer query) | Yes | Varies (inlined or cached) | Yes |

| Scenario | Recommended Object | Why |
| :--- | :--- | :--- |
| Simplify a 5-table join used by multiple reports | **View** | Hides join complexity; no parameters needed. |
| Process an order: check stock, insert order, update inventory | **Stored Procedure** | Multiple table writes inside one transaction. |
| Calculate shipping cost from weight and destination | **Scalar Function** | Reusable calculation usable inside queries. |
| Return all orders for a customer within a date range | **Inline TVF** | Parameterized result set usable in `JOIN` / `CROSS APPLY`. |
| Log custom audit details when `Salary` changes | **Trigger** | Automatic audit trail *(use Temporal Table for built-in history)*. |
| Give read-only access to employees without showing SSN | **View** | Security layer hiding sensitive columns. |

**4 Common Mistakes to Avoid:** (1) Using scalar functions in `WHERE` on large tables (breaks index seeks unless inlined by [Scalar UDF Inlining](https://learn.microsoft.com/en-us/sql/relational-databases/user-defined-functions/scalar-udf-inlining?view=sql-server-ver17)), (2) using triggers when a stored procedure is clearer, (3) nesting views inside views, and (4) using a stored procedure when an Inline TVF integrates cleanly in `SELECT`.

### 6. Organizing & Analyzing Queries: CTEs, Window Functions & Correlated Subqueries

```sql
-- 1. RECURSIVE CTE (Employee -> Manager Hierarchy; Note: T-SQL does NOT use "WITH RECURSIVE")
WITH OrgChart AS (
    -- Step 1 (Anchor Member): Start at top boss (no manager)
    SELECT EmployeeID, EmployeeName, ManagerID, 0 AS Level
    FROM dbo.Employees WHERE ManagerID IS NULL
    UNION ALL
    -- Step 2 (Recursive Member): Join Employees back to OrgChart for direct reports
    SELECT e.EmployeeID, e.EmployeeName, e.ManagerID, oc.Level + 1
    FROM dbo.Employees AS e
    INNER JOIN OrgChart AS oc ON e.ManagerID = oc.EmployeeID
)
-- Step 3: Output full hierarchy (override default max depth of 100 with MAXRECURSION)
SELECT EmployeeID, EmployeeName, Level FROM OrgChart OPTION (MAXRECURSION 50);

-- 2. WINDOW FUNCTIONS (Ranking, Running Total, LAG/LEAD without collapsing rows)
SELECT
    Category, ProductName, Price,
    -- Step 1: Partition by Category, sort highest price first
    ROW_NUMBER() OVER (PARTITION BY Category ORDER BY Price DESC) AS RowNum,      -- 1, 2, 3, 4
    RANK()       OVER (PARTITION BY Category ORDER BY Price DESC) AS PriceRank,   -- 1, 1, 3, 4
    DENSE_RANK() OVER (PARTITION BY Category ORDER BY Price DESC) AS DenseRank,   -- 1, 1, 2, 3
    NTILE(4)     OVER (PARTITION BY Category ORDER BY Price DESC) AS Quartile,    -- 4 equal buckets
    -- Step 2: Running total from start of category to current row
    SUM(Price)   OVER (PARTITION BY Category ORDER BY Price DESC ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningSum,
    -- Step 3: Access previous/next row values without a self-join
    LAG(Price, 1, 0)  OVER (PARTITION BY Category ORDER BY Price DESC) AS PrevPrice,
    LEAD(Price, 1, 0) OVER (PARTITION BY Category ORDER BY Price DESC) AS NextPrice
FROM dbo.Products;

-- 3. CORRELATED SUBQUERY WITH EXISTS (Outperforms IN and is safe with NULLs)
SELECT c.CustomerID, c.CustomerName               -- Step 1: Read each customer
FROM dbo.Customers AS c
WHERE EXISTS (                                    -- Step 2: Stop as soon as 1 matching order is found
    SELECT 1 FROM dbo.Orders AS o WHERE o.CustomerID = c.CustomerID
);
```

| Approach | Use It When You Need To... |
| :--- | :--- |
| **Correlated Subqueries** | Compare each row against a dynamic per-row value or test existence with `EXISTS` / `NOT EXISTS`. |
| **Joins** | Combine columns from multiple tables where relationships are straightforward. |
| **Window Functions (`OVER`)** | Calculate running totals, rankings (`ROW_NUMBER`, `RANK`), or `LAG`/`LEAD`—much faster than correlated subqueries. |
| **CTEs (`WITH`)** | Reuse a calculated result set multiple times or break complex logic into named, readable steps. |

### 7. Error Handling (`TRY...CATCH`, `THROW` vs. `RAISERROR` & `ERROR_*()`)

Call the 6 built-in [`ERROR_*()`](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/try-catch-transact-sql?view=sql-server-ver17) functions inside `BEGIN CATCH`: `ERROR_NUMBER()`, `ERROR_MESSAGE()`, `ERROR_SEVERITY()` (`0–25`), `ERROR_STATE()`, `ERROR_LINE()`, and `ERROR_PROCEDURE()`.

```sql
SET XACT_ABORT ON; -- Step 1: Automatically roll back transaction on severe runtime errors

BEGIN TRY
    BEGIN TRANSACTION;
        -- Step 2: Run main logic
        UPDATE dbo.Products SET BasePrice = -10 WHERE ProductID = 1; -- Fails CHECK constraint
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    -- Step 3: Check @@TRANCOUNT before rolling back to avoid errors if no transaction is active
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;

    -- Step 4: Inspect error details and re-throw (use RAISERROR only if you need printf %s/%d formatting)
    SELECT ERROR_NUMBER() AS ErrNum, ERROR_MESSAGE() AS ErrMsg, ERROR_LINE() AS ErrLine;
    THROW;
END CATCH;
```

### 8. Native JSON in SQL (JSON IN, JSON OUT, `.modify()`, `lax`/`strict`, Indexing)

Use the native [`JSON` data type](https://learn.microsoft.com/en-us/sql/t-sql/data-types/json-data-type?view=sql-server-ver17) for automatic validation and fast binary storage. `lax` (default) returns `NULL` on missing paths; `strict` throws an error. `OPENJSON` returns `key`, `value`, and `type` (`0`=null, `1`=string, `2`=number, `3`=boolean, `4`=array, `5`=object).

```sql
-- Step 1: Native JSON column + Computed Column Index (use CREATE JSON INDEX for many arbitrary paths)
CREATE TABLE dbo.CustomerProfiles (
    CustomerID INT PRIMARY KEY,
    ProfileData JSON NOT NULL,
    City AS JSON_VALUE(ProfileData, '$.city') PERSISTED -- Parsed once on write, stored on disk
);
CREATE NONCLUSTERED INDEX IX_CustomerProfiles_City ON dbo.CustomerProfiles (City);

-- Step 2: Update one single property in-place using .modify()
UPDATE dbo.CustomerProfiles SET ProfileData.modify('$.theme', 'dark') WHERE CustomerID = 42;

-- Step 3: Validate JSON, read scalar, shred array, and filter with JSON_CONTAINS (no implicit type conversion!)
SELECT
    c.CustomerID,
    ISJSON(CAST(c.ProfileData AS NVARCHAR(MAX))) AS IsValid,
    JSON_PATH_EXISTS(c.ProfileData, '$.city') AS HasCity,
    JSON_VALUE(c.ProfileData, 'lax $.city') AS City,
    j.Tag
FROM dbo.CustomerProfiles AS c
CROSS APPLY OPENJSON(c.ProfileData, '$.interests') WITH (Tag NVARCHAR(50) '$') AS j
WHERE JSON_CONTAINS(c.ProfileData, 'Running', '$.interests[*]') = 1;

-- Step 4: JSON OUT (Build JSON object & array from SQL columns, or use FOR JSON PATH)
SELECT JSON_OBJECT('customerId': c.CustomerID, 'orders': JSON_ARRAYAGG(o.OrderID)) AS CustomerPayload
FROM dbo.Customers AS c
JOIN dbo.Orders AS o ON c.CustomerID = o.CustomerID
GROUP BY c.CustomerID;
```

### 9. Regex & Fuzzy String Matching

Pick the lightest tool: `=` / `LIKE` → [Full-Text Search](https://learn.microsoft.com/en-us/sql/relational-databases/search/full-text-search?view=sql-server-ver17) → [Regex](https://learn.microsoft.com/en-us/sql/t-sql/functions/regular-expressions-functions-transact-sql?view=sql-server-ver17) → Fuzzy → Vector.

| Pattern | Meaning | Example Match |
| :--- | :--- | :--- |
| `.` / `*` / `+` / `?` | Any char / 0+ / 1+ / 0 or 1 | `ab+c` matches `"abc"`, `"abbc"` |
| `^` / `$` | Start of string / End of string | `^Hello` matches `"Hello world"` |
| `[abc]` / `[^abc]` | In set / Not in set | `[^0-9]` matches non-digits |
| `\d` / `\w` / `{n,m}` | Digit / Word char / Repeat n to m | `\d{2,4}` matches 2 to 4 digits |

```sql
-- 1. REGEX FUNCTIONS (LIKE, SUBSTR, REPLACE, INSTR, COUNT, SPLIT, MATCHES)
SELECT
    REGEXP_LIKE('order-2026-99', '^order-[0-9]{4}-[0-9]+$') AS IsValidCode,   -- Step 1: Validate pattern
    REGEXP_SUBSTR('Mail: a@b.com', '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+') AS Email, -- Step 2: Extract match
    REGEXP_REPLACE('Phone: 555-1234', '[0-9]', 'X') AS MaskedPhone,           -- Step 3: Mask digits
    REGEXP_INSTR('Item #12 and #45', '#[0-9]+') AS FirstPos,                  -- Step 4: First position
    REGEXP_COUNT('Item #12 and #45', '#[0-9]+') AS TagCount;                  -- Step 5: Match count

SELECT [value] AS Tag FROM REGEXP_SPLIT_TO_TABLE('sql, ai; vector', '[,;]\s*'); -- Step 6: Split to rows
SELECT match_value FROM REGEXP_MATCHES('Orders: #101, #202', '#[0-9]+');        -- Step 7: All matches

-- 2. FUZZY MATCHING (Always narrow rows with an indexed filter first!)
SELECT
    CustomerName,
    EDIT_DISTANCE(CustomerName, 'Smith') AS EditsNeeded,            -- 0 = exact match
    EDIT_DISTANCE_SIMILARITY(CustomerName, 'Smith') AS EditSim100,  -- 100 = exact match
    JARO_WINKLER_SIMILARITY(CustomerName, 'Smith') AS JwSim,        -- 1.0 = exact (>0.9 strong)
    JARO_WINKLER_DISTANCE(CustomerName, 'Smith') AS JwDist          -- 0.0 = exact (lower = closer)
FROM dbo.Customers
WHERE CustomerName LIKE 'S%'                                        -- Step 1: Indexed filter first
  AND JARO_WINKLER_SIMILARITY(CustomerName, 'Smith') >= 0.85;       -- Step 2: Fuzzy filter
```

### 10. AI-Assisted Authoring (GitHub Copilot & MCP)

* **[GitHub Copilot in SSMS](https://learn.microsoft.com/en-us/ssms/github-copilot/overview) & VS Code:** Uses schema metadata to write T-SQL and explain execution plans. Always check AI-generated dynamic SQL for proper `sp_executesql` parameterization.
* **Repository Instructions (`.github/copilot-instructions.md`):** Stored at the repo root; applies team T-SQL naming and security standards to everyone automatically.
* **Prompt Files (`.github/prompts/*.prompt.md`):** Reusable prompt templates for specific tasks (e.g., security reviews) referenced in Copilot Chat.
* **MCP Config (`.vscode/mcp.json`):** Configures SQL MCP endpoints for VS Code AI assistants.

---

## Part 2: Secure, Optimize, and Deploy Database Solutions (Domain 2: 35–40%)

### 1. Encryption Layers: TDE vs. Cell-Level vs. Always Encrypted

| Encryption Type | What It Protects | Key Exam Fact |
| :--- | :--- | :--- |
| **[Transparent Data Encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption?view=sql-server-ver17)** | **Data at rest** (data files, transaction logs, backups on disk) | Automatic and transparent to apps. Uses a Database Encryption Key (DEK) protected by a certificate in `master`. **Does NOT stop authorized DBAs or users from reading plaintext via `SELECT`.** |
| **[Cell-Level Encryption](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/encrypt-a-column-of-data?view=sql-server-ver17)** | Specific sensitive columns inside T-SQL | Uses `ENCRYPTBYKEY` / `DECRYPTBYKEY` with a symmetric key protected by a certificate. SQL Server handles encryption/decryption. |
| **[Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine?view=sql-server-ver17)** | Data **at rest, in transit, and in memory** | **Client driver** encrypts/decrypts data—SQL Server and DBAs only ever see ciphertext. Requires client driver support. |

* **Always Encrypted Modes:**
  * **`DETERMINISTIC`:** Same plaintext always produces the same ciphertext. Allows `=` equality lookups, joins, and indexing (requires a `BIN2` collation on string columns).
  * **`RANDOMIZED`:** Different ciphertext every time (more secure). No `=`, joins, or indexing—unless using **Always Encrypted with Secure Enclaves** (which unlocks `LIKE`, range comparisons `>`/`<`, and in-place encryption).

```sql
-- 1. ALWAYS ENCRYPTED SETUP
-- Step 1: Register Column Master Key (CMK) stored outside SQL (e.g., Azure Key Vault)
CREATE COLUMN MASTER KEY MyCMK
WITH (KEY_STORE_PROVIDER_NAME = 'AZURE_KEY_VAULT', KEY_PATH = 'https://mykeyvault.vault.azure.net/keys/MyCMK/abc123');

-- Step 2: Create Column Encryption Key (CEK) encrypted by the CMK
CREATE COLUMN ENCRYPTION KEY MyCEK
WITH VALUES (COLUMN_MASTER_KEY = MyCMK, ALGORITHM = 'RSA_OAEP', ENCRYPTED_VALUE = 0x01700000016C006F00...);

-- Step 3: Create table with DETERMINISTIC (for SSN lookups) and RANDOMIZED (for Salary)
CREATE TABLE dbo.Employees (
    EmployeeID INT PRIMARY KEY,
    SSN CHAR(11) COLLATE Latin1_General_BIN2
        ENCRYPTED WITH (ENCRYPTION_TYPE = DETERMINISTIC, ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256', COLUMN_ENCRYPTION_KEY = MyCEK),
    Salary MONEY
        ENCRYPTED WITH (ENCRYPTION_TYPE = RANDOMIZED, ALGORITHM = 'AEAD_AES_256_CBC_HMAC_SHA_256', COLUMN_ENCRYPTION_KEY = MyCEK)
);

-- 2. CELL-LEVEL ENCRYPTION (Inside T-SQL)
-- Step 1: Create Database Master Key -> Certificate -> Symmetric Key
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'StrongPassword123!';
CREATE CERTIFICATE SensitiveDataCert WITH SUBJECT = 'Certificate for sensitive data';
CREATE SYMMETRIC KEY SensitiveDataKey WITH ALGORITHM = AES_256 ENCRYPTION BY CERTIFICATE SensitiveDataCert;

-- Step 2: Open key, encrypt during INSERT, and close key
OPEN SYMMETRIC KEY SensitiveDataKey DECRYPTION BY CERTIFICATE SensitiveDataCert;
INSERT INTO dbo.CustomerData (CustomerID, CreditCardNumber)
VALUES (1, ENCRYPTBYKEY(KEY_GUID('SensitiveDataKey'), '4111-1111-1111-1111'));
CLOSE SYMMETRIC KEY SensitiveDataKey;

-- Step 3: Open key, decrypt during SELECT, and close key
OPEN SYMMETRIC KEY SensitiveDataKey DECRYPTION BY CERTIFICATE SensitiveDataCert;
SELECT CustomerID, CONVERT(VARCHAR(20), DECRYPTBYKEY(CreditCardNumber)) AS CardNumber FROM dbo.CustomerData;
CLOSE SYMMETRIC KEY SensitiveDataKey;
```

### 2. Dynamic Data Masking (DDM) & Row-Level Security (RLS)

* **[Dynamic Data Masking](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking?view=sql-server-ver17):** Plaintext on disk; masked in query results unless the user has `UNMASK`. Functions: `default()` (`XXXX` / `0` / `1900-01-01`), `email()`, `partial(prefix, "pad", suffix)`, and `random(start, end)`.
* **[Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security?view=sql-server-ver17):** Inline TVF bound via `SECURITY POLICY`. **`FILTER PREDICATE`** silently hides unauthorized rows on reads/updates/deletes; **`BLOCK PREDICATE`** blocks unauthorized writes with an error.

```sql
-- 1. DYNAMIC DATA MASKING + GRANULAR UNMASK
ALTER TABLE dbo.Customers ALTER COLUMN DateOfBirth ADD MASKED WITH (FUNCTION = 'default()');
ALTER TABLE dbo.Customers ALTER COLUMN DateOfBirth DROP MASKED;

-- Grant UNMASK at schema, table, or single-column level
GRANT UNMASK ON SCHEMA::Sales TO SalesManager;
GRANT UNMASK ON dbo.Customers(Phone) TO TelemarketingTeam;

-- 2. MULTI-TENANT & ROLE-BASED RLS
CREATE SCHEMA Security;
GO
-- Step 1: Create Inline TVF checking SESSION_CONTEXT (or DATABASE_PRINCIPAL_ID() / IS_MEMBER())
CREATE FUNCTION Security.fn_TenantFilter(@TenantID AS INT)
RETURNS TABLE WITH SCHEMABINDING AS
    RETURN SELECT 1 AS fn_result WHERE @TenantID = CAST(SESSION_CONTEXT(N'TenantID') AS INT);
GO
-- Step 2: Bind Filter & Block predicates to table
CREATE SECURITY POLICY Security.TenantPolicy
    ADD FILTER PREDICATE Security.fn_TenantFilter(TenantID) ON dbo.Orders,
    ADD BLOCK PREDICATE Security.fn_TenantFilter(TenantID) ON dbo.Orders AFTER INSERT,
    ADD BLOCK PREDICATE Security.fn_TenantFilter(TenantID) ON dbo.Orders AFTER UPDATE
WITH (STATE = ON);
GO
-- Step 3: App sets session context on connection
EXEC sp_set_session_context @key = N'TenantID', @value = 42;
GO

-- 3. HIERARCHICAL RLS (Managers see their own + all direct/indirect reports' rows)
CREATE FUNCTION Security.fn_HierarchyPredicate(@OwnerID INT)
RETURNS TABLE WITH SCHEMABINDING AS
RETURN
    WITH EmployeeHierarchy AS (
        SELECT EmployeeID, ManagerID FROM dbo.Employees WHERE EmployeeID = DATABASE_PRINCIPAL_ID()
        UNION ALL
        SELECT e.EmployeeID, e.ManagerID FROM dbo.Employees AS e
        INNER JOIN EmployeeHierarchy AS h ON e.ManagerID = h.EmployeeID
    )
    SELECT 1 AS fn_Result WHERE @OwnerID IN (SELECT EmployeeID FROM EmployeeHierarchy);
```

### 3. Permissions, Microsoft Entra Auth, Auditing & Network Isolation

* **Permissions:** Hierarchy is Server → Database → Schema → Object. Granting on a **schema** covers all current *and future* objects. **`DENY` always overrides `GRANT`**.
* **Passwordless Auth:** Use **Microsoft Entra Managed Identity**, **Azure Key Vault**, and [`CREATE DATABASE SCOPED CREDENTIAL`](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-scoped-credential-transact-sql?view=sql-server-ver17).
* **Auditing & Compliance:**
  * **SQL Server Audit:** Extended Events → Files / Windows Logs (`QUEUE_DELAY`, `ON_FAILURE = SHUTDOWN` for strict compliance). Query with `fn_get_audit_file`.
  * **Azure SQL Auditing:** Writes to **Blob Storage**, **Log Analytics** (query with KQL), or **Event Hubs**.
  * **SQL in Fabric:** Uses Fabric Activity Logging + **Microsoft Purview**.
  * **Key Audit Groups:** `SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP`, `FAILED_DATABASE_AUTHENTICATION_GROUP`, `DATABASE_PERMISSION_CHANGE_GROUP`, `DATABASE_ROLE_MEMBER_CHANGE_GROUP`, `BATCH_COMPLETED_GROUP`, `SCHEMA_OBJECT_CHANGE_GROUP`.
  * **Data Classification & Defender for SQL:** Tag sensitive columns (`ADD SENSITIVITY CLASSIFICATION`) and enable **Microsoft Defender for SQL** for threat detection and vulnerability assessments.
* **Network Isolation:** Use `sp_set_firewall_rule` only for **public** IPv4 ranges. For private VNet/App Service traffic (`10.x.x.x`), use **Azure Private Endpoint** and disable public access.

```sql
-- Step 1: Schema-level role permissions + Passwordless Entra Managed Identity
CREATE ROLE DataReaders;
GRANT SELECT ON SCHEMA::Sales TO DataReaders;
CREATE USER [MyWebApp] FROM EXTERNAL PROVIDER;
ALTER ROLE db_datareader ADD MEMBER [MyWebApp];
-- Connection String: Server=tcp:myserver.database.windows.net,1433;Database=mydb;Authentication=Active Directory Managed Identity;Encrypt=True;

-- Step 2: SQL Server Audit Setup & Querying Local Audit Logs
CREATE SERVER AUDIT SecurityAudit
TO FILE (FILEPATH = 'C:\AuditLogs\', MAXSIZE = 100 MB, MAX_ROLLOVER_FILES = 10)
WITH (QUEUE_DELAY = 1000, ON_FAILURE = CONTINUE);
ALTER SERVER AUDIT SecurityAudit WITH (STATE = ON);

CREATE DATABASE AUDIT SPECIFICATION DatabaseAuditSpec FOR SERVER AUDIT SecurityAudit
    ADD (SELECT, INSERT, UPDATE, DELETE ON dbo.SensitiveData BY public),
    ADD (DATABASE_ROLE_MEMBER_CHANGE_GROUP)
WITH (STATE = ON);

SELECT event_time, action_id, succeeded, session_server_principal_name AS UserName, object_name, statement
FROM fn_get_audit_file('C:\AuditLogs\*.sqlaudit', DEFAULT, DEFAULT)
WHERE event_time > DATEADD(DAY, -7, GETUTCDATE())
ORDER BY event_time DESC;

-- Step 3: Firewall Rule (Public IPv4 only; use Private Endpoint for private VNet traffic)
EXECUTE sp_set_firewall_rule @name = N'AllowCorporateOffice', @start_ip_address = '203.0.113.10', @end_ip_address = '203.0.113.20';
```

```kql
// Query Azure SQL Audit Logs in Log Analytics (KQL)
AzureDiagnostics
| where Category == "SQLSecurityAuditEvents"
| where TimeGenerated > ago(7d)
| where action_name_s == "SELECT"
| summarize count() by client_ip_s, server_principal_name_s
| order by count_ desc
```

### 4. Securing AI Endpoints (Managed Identity + Logging)

1. Enable **Managed Identity** on Azure SQL Server and assign it the **`Cognitive Services User`** RBAC role on Azure OpenAI.
2. Create a `DATABASE SCOPED CREDENTIAL` using `IDENTITY = 'Managed Identity'` (`https://cognitiveservices.azure.com/` for Azure OpenAI; `https://ml.azure.com/` for Azure ML).
3. Wrap AI calls in a stored procedure, grant `EXECUTE` only to a dedicated role (`AIFeatureUsers`), and log every call.

```sql
-- Step 1: Create Managed Identity credential and audit log table
CREATE DATABASE SCOPED CREDENTIAL AzureOpenAICredential
WITH IDENTITY = 'Managed Identity', SECRET = '{"resourceId": "https://cognitiveservices.azure.com/"}';

CREATE TABLE dbo.AIEndpointLog (
    LogID INT IDENTITY PRIMARY KEY, CallTimestamp DATETIME2 DEFAULT SYSUTCDATETIME(),
    CallerPrincipal NVARCHAR(128) DEFAULT ORIGINAL_LOGIN(), EndpointName NVARCHAR(256),
    InputLength INT, ResponseStatus INT, DurationMs INT
);
GO

-- Step 2: Secure wrapper procedure with real status logging and JSON_QUERY for embedding array
CREATE PROCEDURE dbo.GetEmbeddingWithLogging
    @InputText NVARCHAR(MAX),
    @Embedding NVARCHAR(MAX) OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @StartTime DATETIME2 = SYSUTCDATETIME(), @response NVARCHAR(MAX), @status INT;

    EXEC @status = sp_invoke_external_rest_endpoint
        @url = N'https://myopenai.openai.azure.com/openai/deployments/text-embedding/embeddings?api-version=2024-02-01',
        @method = 'POST', @payload = JSON_OBJECT('input': @InputText),
        @credential = AzureOpenAICredential, @response = @response OUTPUT;

    INSERT INTO dbo.AIEndpointLog (EndpointName, InputLength, ResponseStatus, DurationMs)
    VALUES ('text-embedding', LEN(@InputText), CASE WHEN @status = 0 THEN 200 ELSE @status END,
            DATEDIFF(MILLISECOND, @StartTime, SYSUTCDATETIME()));

    -- Use JSON_QUERY (not JSON_VALUE!) because an embedding is a JSON array inside $.result
    IF @status = 0
        SET @Embedding = JSON_QUERY(@response, '$.result.data[0].embedding');
END;
GO

-- Step 3: Grant least-privilege EXECUTE via a dedicated AI role
CREATE ROLE AIFeatureUsers;
GRANT EXECUTE ON dbo.GetEmbeddingWithLogging TO AIFeatureUsers;
ALTER ROLE AIFeatureUsers ADD MEMBER [app-service-identity];
```

### 5. Azure SQL Resource Models, Service Tiers, Automatic Tuning & ADR

When configuring [Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/service-tiers-sql-database-vcore), pick **one resource model**, **one service tier**, and **one compute tier**:
* **vCore Model (Recommended):** Choose CPU (vCores), memory, and storage independently. Maps cleanly to on-premises hardware.
* **DTU Model (Legacy/Simple):** Bundles CPU, memory, and I/O into a single unit (**Basic, Standard, Premium**).

| Service Tier (vCore) | Architecture | Best For (Exam Keywords) |
| :--- | :--- | :--- |
| **General Purpose** | Compute node separate from data files on Azure Blob Storage. | Budget-friendly default for most standard business workloads. |
| **Business Critical** | Compute + local SSDs in an Always On Availability Group (3 secondary replicas). | **Lowest I/O latency (1–2 ms)**, highest IOPS, fastest failover, and **1 free read-only replica** for reporting (~2.7× cost of GP). |
| **Hyperscale** | Decoupled storage with page servers & multi-tier cache (0–4 HA replicas + named read replicas). | **Databases over 4 TB (up to 128 TB)**, rapid growth, and fast scaling without copying data. Pay only for allocated storage. |

* **Compute Tiers:** **Provisioned** (fixed vCores, predictable hourly cost) vs. **Serverless** (auto-scales vCores per second; in General Purpose it **auto-pauses** when idle so you pay only for storage).
* **Database Configurations & [Automatic Tuning](https://learn.microsoft.com/en-us/azure/azure-sql/database/automatic-tuning-overview):**
  * `MAXDOP`: Limits CPU threads per query (Azure SQL defaults to `8`).
  * `OPTIMIZE_FOR_AD_HOC_WORKLOADS`: Stores a tiny plan stub on the 1st run of an ad-hoc query to save plan cache memory.
  * Automatic Tuning: `FORCE_LAST_GOOD_PLAN` (**ON by default**), `CREATE_INDEX` (**OFF**), `DROP_INDEX` (**OFF**).
  * **[Accelerated Database Recovery (ADR)](https://learn.microsoft.com/en-us/sql/relational-databases/accelerated-database-recovery-concepts?view=sql-server-ver17):** Always ON in Azure SQL Database for instant crash recovery using the in-database **Persistent Version Store (PVS)**.

```sql
-- Step 1: Configure MAXDOP, Ad-Hoc optimization, and Automatic Tuning
ALTER DATABASE SCOPED CONFIGURATION SET MAXDOP = 4;
ALTER DATABASE SCOPED CONFIGURATION SET OPTIMIZE_FOR_AD_HOC_WORKLOADS = ON;
ALTER DATABASE CURRENT SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON, CREATE_INDEX = ON, DROP_INDEX = OFF);

-- Step 2: Monitor ADR Persistent Version Store (PVS) space in write-heavy workloads
SELECT DB_NAME(database_id) AS DatabaseName, persistent_version_store_size_kb
FROM sys.dm_tran_persistent_version_store_stats;
```

### 6. Transaction Isolation Levels & Optimized Locking

* **Concurrency Bugs:** **Dirty Read** (reading uncommitted data), **Nonrepeatable Read** (same row changes between 2 reads in one transaction), **Phantom Read** (new rows appear on a re-run `WHERE` query).
* **Lock-Based Levels:**
  * `READ UNCOMMITTED` (`NOLOCK`): No read locks, allows dirty reads.
  * `READ COMMITTED`: Prevents dirty reads; allows nonrepeatable and phantom reads.
  * `REPEATABLE READ`: Holds read locks until transaction ends; still allows phantom reads.
  * `SERIALIZABLE`: Strictest—locks key ranges to stop phantoms, but highest blocking/deadlock risk (use only for strict cases like preventing double-booking).
* **Row-Versioning Levels (Uses PVS in Azure SQL):**
  * **[Read Committed Snapshot Isolation (RCSI)](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-transaction-isolation-level-transact-sql?view=sql-server-ver17):** Default in Azure SQL & Fabric. Readers read the last committed version so **readers never block writers and writers never block readers**.
  * **`SNAPSHOT` Isolation:** Freezes data as of transaction start for consistent multi-query reads; raises an **update conflict error** if two transactions update the same row.
* **Optimized Locking (Reduces Write-Write Blocking):**
  * **Transaction ID (TID) Locking:** Locks a single Transaction ID instead of thousands of individual row locks.
  * **Lock After Qualification (LAQ):** Checks `WHERE` against the latest committed version *before* locking, and only locks qualifying rows (requires RCSI).

```sql
-- Step up to SNAPSHOT isolation when multiple queries in one transaction need identical data
SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
BEGIN TRANSACTION;
    SELECT StockQuantity FROM dbo.Products WHERE ProductID = 10;
    SELECT StockQuantity FROM dbo.Products WHERE ProductID = 10; -- Sees exact same value
COMMIT TRANSACTION;
```

### 7. Execution Plans, DMVs, Query Store & Blocking/Deadlocks

* **[Execution Plans](https://learn.microsoft.com/en-us/sql/relational-databases/performance/execution-plans?view=sql-server-ver17):** **Estimated Plan** (`SET SHOWPLAN_XML ON`, doesn't run query) vs. **Actual Plan** (`SET STATISTICS XML ON`, shows real rows & warnings).
  * **4 Key Visual Clues:** (1) **Estimated vs. Actual Row Counts** mismatch = stale statistics; (2) **Key Lookup** = missing `INCLUDE` columns on nonclustered index; (3) **Thick Arrows** = huge row flow (look for Table/Index Scan); (4) **Index Seek** (fast targeted lookup) vs. **Scan** (reads every row).
* **[Query Store](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store?view=sql-server-ver17):** Stores data in **3 internal stores** (Plan Store, Runtime Stats Store, Wait Stats Store). Use **Regressed Queries** after deployments, **Queries With High Variation** for parameter sniffing, and **Query Performance Insight (QPI)** in Azure Portal. Default capture mode is `AUTO`; if it runs out of space, it silently switches to `READ_ONLY`.
* **Blocking & Deadlocks (Error 1205):**
  * **Blocking:** Find head blockers via `sys.dm_exec_requests` where `blocking_session_id <> 0`.
  * **Deadlock:** Circular lock wait. SQL kills the cheapest transaction (**Error 1205**). On-prem: query `system_health` via `sys.dm_xe_sessions`; Azure SQL DB: create an Extended Events session for `sqlserver.database_xml_deadlock_report` and query `sys.dm_xe_database_sessions`. XML sections: `victim-list`, `process-list`, `resource-list`.
  * **Prevent Deadlocks:** Access tables in the same consistent order, keep transactions short, use RCSI, index properly, and **add app retry logic for Error 1205**.

```sql
-- 1. DMV: Top 10 Most Expensive Cached Queries by CPU
SELECT TOP (10) qs.execution_count, qs.total_worker_time / 1000 AS TotalCpuMs, st.text, qp.query_plan
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) AS st
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) AS qp
ORDER BY qs.total_worker_time DESC;

-- 2. DMV: Find Active Blocking & Head Blocker Right Now
SELECT r.session_id AS BlockedID, r.blocking_session_id AS BlockerID, r.wait_type, t.text
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.blocking_session_id <> 0;

-- 3. QUERY STORE: Force Plan, Attach Hints (Fix Parameter Sniffing), and Check Storage State
EXEC sp_query_store_force_plan @query_id = 42, @plan_id = 17;
EXEC sp_query_store_unforce_plan @query_id = 42, @plan_id = 17;
EXEC sp_query_store_set_hints @query_id = 42, @query_hints = N'OPTION (RECOMPILE)';
EXEC sp_query_store_clear_hints @query_id = 42;

SELECT actual_state_desc, readonly_reason, current_storage_size_mb, max_storage_size_mb
FROM sys.database_query_store_options;
```

### 8. Implement CI/CD by Using SQL Database Projects

#### SDK-Style SQL Projects & Building a `.dacpac`
A **[SQL Database Project (`.sqlproj`)](https://learn.microsoft.com/en-us/sql/tools/sql-database-projects/sql-database-projects)** stores your schema as individual `.sql` files in Git. Building it compiles a **`.dacpac`** file—a single, validated model of your entire database.
* **Validation:** Checks T-SQL syntax and object references against a target SQL version (catches missing columns or SQL 2025 vector functions if targeting older `Sql140`).
* **Project Formats:** Legacy **MSBuild / SSDT** (Visual Studio) vs. modern cross-platform **SDK-Style (`Microsoft.Build.Sql`)** used in VS Code and modern CI/CD.

```bash
# Step 1: Create SDK-style SQL project and compile into .dacpac
dotnet new sqlproj -n MyDatabaseProject
dotnet build MyDatabaseProject.sqlproj

# Step 2: Install SqlPackage globally and publish to Azure SQL
dotnet tool install --global microsoft.sqlpackage
sqlpackage /Action:Publish \
  /SourceFile:bin/Debug/MyDatabaseProject.dacpac \
  /TargetConnectionString:"Server=myserver.database.windows.net;Database=mydb;Authentication=Active Directory Default"
```

#### Pre-Deployment, Post-Deployment & Reference Data Scripts
* A project supports **at most one** `PreDeploy` script (runs *before* schema changes) and **at most one** `PostDeploy` script (runs *after* schema changes for reference data).
* Use **SQLCMD `:r`** inside `PostDeploy.sql` to include multiple seed files, mark child seed scripts with `<Build Remove="..." />` and `<None Include="..." />` in `.sqlproj`, and write **idempotent `MERGE`** statements (safe to run on every deploy).

```xml
<!-- Inside MyDatabaseProject.sqlproj -->
<ItemGroup>
    <PreDeploy Include="prep-db.sql" />
    <PostDeploy Include="PostDeploy.sql" />
    <Build Remove="Scripts\PostDeployment\*.sql" />
    <None Include="Scripts\PostDeployment\*.sql" />
</ItemGroup>
```

```sql
-- Inside PostDeploy.sql: pull in multiple seed files
:r .\Scripts\PostDeployment\seed-statuses.sql
:r .\Scripts\PostDeployment\seed-regions.sql

-- Inside seed-statuses.sql: Idempotent MERGE
MERGE INTO dbo.OrderStatuses AS target
USING (VALUES (1, 'Pending'), (2, 'Shipped'), (3, 'Delivered')) AS source (StatusID, StatusName)
    ON target.StatusID = source.StatusID
WHEN MATCHED THEN UPDATE SET target.StatusName = source.StatusName
WHEN NOT MATCHED THEN INSERT (StatusID, StatusName) VALUES (source.StatusID, source.StatusName);
```

#### Schema Drift, Previewing Changes & `DacpacVerify`
**Schema Drift** is any gap between Git and the live database (manual `ALTER TABLE`, 2 AM hotfixes, or ORM changes). Commit **`.scmp`** Schema Compare files to Git for repeatable team drift checks.
* **[`SqlPackage`](https://learn.microsoft.com/en-us/sql/tools/sqlpackage/sqlpackage) Actions:** `/Action:Extract` (pulls live schema to files), `/Action:Script` (generates exact T-SQL without running it), `/Action:DeployReport` (XML report flagging `Create`, `Alter`, `Drop`, and high-risk **`TableDataMotion`**).
* **`DacpacVerify`:** Compares two `.dacpac` files (useful when migrating from legacy SSDT to SDK-style).

```bash
# Extract live schema for drift check, preview T-SQL script, generate DeployReport XML, and compare dacpacs
sqlpackage /Action:Extract /SourceConnectionString:"{conn}" /TargetFile:MyDatabaseProject /p:ExtractTarget=SchemaObjectType
sqlpackage /Action:Script /SourceFile:bin/Debug/MyDatabaseProject.dacpac /TargetConnectionString:"{conn}" /OutputPath:Deployment.sql
sqlpackage /Action:DeployReport /SourceFile:bin/Debug/MyDatabaseProject.dacpac /TargetConnectionString:"{conn}" /OutputPath:report.xml

dotnet tool install -g microsoft.dacpacverify
dacpacverify before.dacpac after.dacpac
```

#### CI/CD Pipelines (GitHub Actions / Azure DevOps), Passwordless OIDC & Governance
* **2-Stage Pattern:** **Build** (compile `.dacpac`) → **Deploy** (publish `.dacpac` through Dev → Staging → Production).
* **GitHub Actions:** Uses **`azure/sql-action`** (when paired with `azure/login`, automatically adds and removes a temporary Azure SQL firewall rule for the runner IP).
* **Azure DevOps:** Uses `DotNetCoreCLI@2` + `PublishBuildArtifacts@1` + **`SqlAzureDacpacDeployment@1`**.
* **Passwordless OIDC:** Authenticates using federated credentials (no stored client secret). Requires `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, and `permissions: id-token: write`. Pull centralized secrets from **Azure Key Vault** and scope production secrets to the `production` environment.
* **Governance:** Configure **Environment Protection Rules** (Required Reviewers, Wait Timers, Deployment Branches = `main` only), **Branch Policies** (Build Validation on PRs, comment resolution), and **`.github/CODEOWNERS`** (`*.sql @db-team @dba-lead`).

```yaml
# .github/workflows/sql-deploy.yml
name: Build and Deploy SQL Project
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  id-token: write    # Required for passwordless OIDC authentication with Azure
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build SQL project
        run: dotnet build ./Database.sqlproj -o ./output
      - name: Upload dacpac artifact
        uses: actions/upload-artifact@v4
        with:
          name: dacpac
          path: ./output/Database.dacpac

  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dacpac
      - uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - uses: azure/sql-action@v2.3
        with:
          connection-string: ${{ secrets.AZURE_SQL_CONNECTION_STRING }}
          path: './Database.dacpac'
          action: 'publish'
```

#### Database Unit & Integration Testing
* **Visual Studio SSDT Unit Tests:** 3-part lifecycle (**Pre-test** seed → **Test** execute → **Post-test** cleanup). Common test conditions: **Row Count**, **Scalar Value**, and **Expected Schema**. Enable *"Automatically deploy the database project before unit tests are run"*.
* **Run in CI/CD:** `VSTest@2` (Azure DevOps) or `dotnet test ./DatabaseTests/DatabaseTests.csproj` (GitHub Actions).
* **`tSQLt`:** T-SQL-native unit testing framework that isolates tests using `tSQLt.FakeTable`.

### 9. Tracking Data Changes: CDC vs. Change Tracking + Functions vs. CES

| Feature | What It Records | Best Exam Scenario |
| :--- | :--- | :--- |
| **[Change Data Capture (CDC)](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-data-capture-sql-server?view=sql-server-ver17)** | **Full before-and-after values** from transaction log. | Compliance/audit records or data warehouse ETL where batch sync is acceptable. |
| **[Change Tracking (CT)](https://learn.microsoft.com/en-us/sql/relational-databases/track-changes/about-change-tracking-sql-server?view=sql-server-ver17)** + **[Azure Functions SQL Trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-azure-sql-trigger)** | **Primary Key only** + operation (`I`, `U`, `D`). | Event-driven microservices or batch re-embedding that only need current values (no history). |
| **[Change Event Streaming (CES)](https://learn.microsoft.com/en-us/sql/sql-server/change-event-streaming/overview?view=sql-server-ver17)** | Streams committed changes as **real-time JSON directly to Azure Event Hubs** (zero polling). | Sub-second latency, high-throughput streaming, and real-time analytics/AI pipelines. |

```sql
-- 1. ENABLE CHANGE TRACKING (Required for CHANGETABLE & Azure Functions SQL Trigger)
ALTER DATABASE [YourDatabase]
SET CHANGE_TRACKING = ON (CHANGE_RETENTION = 2 DAYS, AUTO_CLEANUP = ON);

ALTER TABLE dbo.Orders ENABLE CHANGE_TRACKING;

-- Query Change Tracking manually for batch sync since version 10:
SELECT ct.ProductID, ct.SYS_CHANGE_OPERATION, p.Description
FROM CHANGETABLE(CHANGES dbo.Products, 10) AS ct
LEFT JOIN dbo.Products AS p ON ct.ProductID = p.ProductID;

-- 2. ENABLE CHANGE EVENT STREAMING (CES) TO AZURE EVENT HUBS (System Stored Procedures)
-- Step 1: Enable CES on the database
EXEC sys.sp_enable_event_stream;

-- Step 2: Create an event stream group pointing to Azure Event Hubs
EXEC sys.sp_create_event_stream_group
    @stream_group_name = N'MyOrderStream',
    @destination_type = N'AzureEventHubsAmqp',
    @destination_location = N'my-namespace.servicebus.windows.net/orders-eventhub',
    @destination_credential = [MyEventHubCredential];

-- Step 3: Add the Orders table so committed changes stream immediately as JSON events
EXEC sys.sp_add_object_to_event_stream_group
    @stream_group_name = N'MyOrderStream',
    @object_name = N'dbo.Orders';
```

```csharp
// Azure Functions SQL Trigger (React automatically to Change Tracking events in dbo.Orders)
// Store SqlConnectionString in App Settings via Key Vault reference: @Microsoft.KeyVault(SecretUri=...)
[FunctionName("OrderChangedTrigger")]
public static void Run(
    [SqlTrigger("[dbo].[Orders]", "SqlConnectionString")]
    IReadOnlyList<SqlChange<Order>> changes,
    ILogger log)
{
    foreach (var change in changes)
    {
        log.LogInformation($"Operation: {change.Operation}, Order ID: {change.Item.OrderId}");
        if (change.Operation == SqlChangeOperation.Update)
        {
            ProcessOrderUpdate(change.Item);
        }
    }
}
```

---

## Part 3: Vector Search, Embeddings, Full-Text & Hybrid Search (Domain 3: 25–30%)

### 1. Core AI Concepts, Model Quotas & External Models

* **Tokens:** Models break text into chunks called tokens (e.g., `"hamburger"` → `"ham"`, `"bur"`, `"ger"`). Token limits govern how you chunk text and how much RAG context fits in a prompt.
* **Azure OpenAI / Microsoft Foundry Quotas & Deployment Types:**
  * **Quota:** Rate limits measured in **TPM (Tokens Per Minute)** and **RPM (Requests Per Minute)**. Exceeding TPM returns HTTP **`429` (Too Many Requests)**.
  * **Deployment Types:** **Standard / Global Standard** (pay-per-token; Global routes worldwide for higher throughput; Data Zone stays within EU/US), **Provisioned Throughput (PTU)** (reserved low-latency capacity), and **Global Batch** (async 24h SLA at ~50% lower cost for massive offline embeddings).
* **Database Master Key & Managed Identity Credential:**
  * **Why a Database Master Key?** Acts like a locked safe inside your database. Even with Managed Identity, `CREATE DATABASE SCOPED CREDENTIAL` has a `SECRET` field that Azure SQL must encrypt before saving. Create it once per database.
  * **Why Managed Identity?** Eliminates API keys. One single credential works for both `CREATE EXTERNAL MODEL` (embeddings) and `sp_invoke_external_rest_endpoint` (chat/RAG).
* **External Models ([`CREATE EXTERNAL MODEL`](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-model-transact-sql?view=sql-server-ver17) / `ALTER EXTERNAL MODEL`):** First-class database objects storing endpoint URL, credential, model name, and dimensions. Manageable via permissions and CI/CD pipelines.

```sql
-- Step 1: Create Database Master Key once per database (encrypts credential secrets)
IF NOT EXISTS (SELECT 1 FROM sys.symmetric_keys WHERE name = '##MS_DatabaseMasterKey##')
    CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<StrongPassword123!>';
GO

-- Step 2: Create Passwordless Managed Identity Credential (Preferred over API Keys)
CREATE DATABASE SCOPED CREDENTIAL [https://<resource-name>.cognitiveservices.azure.com/]
WITH IDENTITY = 'Managed Identity',
     SECRET = '{"resourceid":"https://cognitiveservices.azure.com"}';
GO

-- (Alternative: API Key Credential — use only if Managed Identity is unavailable)
-- CREATE DATABASE SCOPED CREDENTIAL [https://<resource-name>.cognitiveservices.azure.com/]
-- WITH IDENTITY = 'HTTPEndpointHeaders', SECRET = '{"api-key":"<your-api-key>"}';

-- Step 3: Register the External Embedding Model
CREATE EXTERNAL MODEL my_external_model
WITH (
    LOCATION   = 'https://<resource-name>.cognitiveservices.azure.com/openai/deployments/text-embedding-3-small/embeddings?api-version=2024-06-01',
    API_FORMAT = 'Azure OpenAI',
    MODEL_TYPE = EMBEDDINGS,
    MODEL      = 'text-embedding-3-small',
    CREDENTIAL = [https://<resource-name>.cognitiveservices.azure.com/],
    PARAMETERS = '{"dimensions":1536}'
);
GO

-- Step 4: Add native VECTOR(1536) column and generate embeddings with AI_GENERATE_EMBEDDINGS
ALTER TABLE dbo.ProductReview ADD ReviewVector VECTOR(1536) NULL;

UPDATE dbo.ProductReview
SET ReviewVector = AI_GENERATE_EMBEDDINGS(ReviewTitle + ': ' + ReviewText USE MODEL my_external_model);
```

### 2. Chunking & The 7 Embedding Maintenance Methods

| Method | How It Works | Best For (Exam Keywords) |
| :--- | :--- | :--- |
| **Table Triggers** | Runs immediately on `INSERT`/`UPDATE`. | Instant updates on low-write tables *(adds latency to writes)*. |
| **Change Tracking** | Tracks changed PKs; batch job refreshes them via `CHANGETABLE`. | Balanced latency + performance for scheduled batch updates. |
| **Change Data Capture (CDC)** | Captures before-and-after values asynchronously. | High-volume workloads needing to know which exact text column changed. |
| **Azure Functions SQL Trigger** | Reacts to Change Tracking outside SQL. | Offloading AI work from SQL with independent serverless scaling. |
| **Azure Logic Apps** | Low-code workflow polling/coordinating updates. | Low-code orchestration across multiple Azure services. |
| **Change Event Streaming (CES)** | Streams DML changes to Azure Event Hubs in near real time. | Zero-impact decoupling with multiple downstream consumers. |
| **Microsoft Foundry** | Centralizes model hosting, selection, and evaluation. | Managing/swapping models while another process handles DB change detection. |

### 3. Vector Data Type, Distance Metrics, Helper Functions & ENN vs. ANN

* **`VECTOR(n)`:** Stores an array of 32-bit floats in binary format (exposed as JSON). `VECTOR(1536)` uses ~**6,148 bytes** per row (`1536 × 4 bytes + 4-byte header`).
* **3 Distance Metrics (Smaller = More Similar):**
  * `'cosine'`: Measures angle (`0` = identical, `2` = opposite). Best default for text.
  * `'euclidean'`: Straight-line distance (`0` to `∞`). Considers magnitude + direction.
  * `'dot'`: Returns **negative dot product** so smaller values still indicate closer matches.
* **Vector Helper Functions:**
  * **[`VECTORPROPERTY(vec, 'Dimensions' | 'BaseType')`](https://learn.microsoft.com/en-us/sql/t-sql/functions/vectorproperty-transact-sql?view=sql-server-ver17):** Inspects vector metadata (great for debugging dimension mismatches).
  * **`VECTOR_NORMALIZE(vec, 'norm2' | 'norm1' | 'norminf')`:** Scales a vector to unit length (`1.0`).
  * **`VECTOR_NORM(vec, 'norm2')`:** Returns a vector's magnitude (e.g., `'[3, 4, 0]'` → `5.0`).
* **`VECTOR_DISTANCE` (Exact / ENN) vs. `VECTOR_SEARCH` (Approximate / ANN):**
  * **[`VECTOR_DISTANCE`](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-distance-transact-sql?view=sql-server-ver17) (ENN):** Compares against **every row** (100% accurate). Best for tables under **50,000 rows** or heavily filtered subsets.
  * **[`VECTOR_SEARCH`](https://learn.microsoft.com/en-us/sql/t-sql/functions/vector-search-transact-sql?view=sql-server-ver17) (ANN with DiskANN):** Uses a DiskANN graph index for millisecond speed over hundreds of thousands or millions of rows. *(Falls back to exact search with a warning if no matching index exists).*
* **DiskANN Index Requirements:** Requires a **single-column integer clustered primary key**, at least 100 rows, cannot be partitioned, and requires **`ALLOW_STALE_VECTOR_INDEX = ON`** to keep the table writable (otherwise the table becomes read-only while the index exists).

```sql
-- Step 1: Validate vector metadata and preview stored embedding
SELECT TOP (1)
    r.ReviewID,
    VECTORPROPERTY(r.ReviewVector, 'Dimensions') AS Dims,      -- Returns 1536
    VECTORPROPERTY(r.ReviewVector, 'BaseType') AS BaseType,    -- Returns 'float'
    DATALENGTH(r.ReviewVector) AS SizeInBytes,                 -- ~6148 bytes
    LEFT(CAST(r.ReviewVector AS NVARCHAR(MAX)), 100) AS Preview
FROM dbo.ProductReview AS r
WHERE r.ReviewVector IS NOT NULL;

-- Step 2: Enable DiskANN vector index while keeping the table writable
ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW_FEATURES = ON;
ALTER DATABASE SCOPED CONFIGURATION SET ALLOW_STALE_VECTOR_INDEX = ON;

CREATE VECTOR INDEX IX_Review_ReviewVector
ON dbo.ProductReview(ReviewVector)
WITH (METRIC = 'cosine', TYPE = 'DISKANN');

-- Step 3: Embed search question once and run ANN search with Iterative Filtering
DECLARE @searchVector VECTOR(1536) = AI_GENERATE_EMBEDDINGS(N'warm gloves for winter' USE MODEL my_external_model);

SELECT TOP (10) WITH APPROXIMATE r.ReviewID, r.ReviewTitle, vs.distance
FROM VECTOR_SEARCH(
    TABLE = dbo.ProductReview AS r, COLUMN = ReviewVector,
    SIMILAR_TO = @searchVector, METRIC = 'cosine'
) AS vs
WHERE r.Rating >= 4
ORDER BY vs.distance ASC;
```

### 4. Full-Text Search Setup (`CONTAINS` vs. `FREETEXT`)

* **`CONTAINS` / `CONTAINSTABLE`:** Precise control—supports **Term** (`'aluminum'`), **Phrase** (`'"mountain bike"'`), **Prefix** (`'"light*"'`), **Inflectional** (`'FORMSOF(INFLECTIONAL, "ride")'`), and **Proximity** (`'NEAR((mountain, bike))'`).
* **`FREETEXT` / `FREETEXTTABLE`:** Meaning-based keyword search—automatically handles inflections (`warm` → `warmth`, `warming`) and drops stopwords (`for`, `the`).

```sql
-- Step 1: Create Full-Text Catalog and Full-Text Index (KEY INDEX = table's Primary Key)
CREATE FULLTEXT CATALOG ProductReviewCatalog AS DEFAULT;

CREATE FULLTEXT INDEX ON dbo.ProductReview (
    ReviewTitle LANGUAGE 1033, -- 1033 = English (enables inflectional matching)
    ReviewText  LANGUAGE 1033
)
KEY INDEX PK_ProductReview
ON ProductReviewCatalog
WITH (CHANGE_TRACKING AUTO);

-- Step 2: Verify index is populated (PopulateStatus = 0 means ready; HasActiveIndex = 1)
SELECT
    OBJECTPROPERTY(OBJECT_ID('dbo.ProductReview'), 'TableFullTextPopulateStatus') AS PopulateStatus,
    OBJECTPROPERTY(OBJECT_ID('dbo.ProductReview'), 'TableHasActiveFulltextIndex') AS HasActiveIndex;

-- Step 3: Ranked proximity search using CONTAINSTABLE (Always join [KEY] to the table's Primary Key!)
SELECT p.ProductID, p.Name, ft.[RANK]
FROM Production.Product AS p
INNER JOIN CONTAINSTABLE(Production.Product, Name, 'NEAR((mountain, bike))') AS ft
    ON p.ProductID = ft.[KEY]
ORDER BY ft.[RANK] DESC;
```

### 5. Hybrid Search (RRF) & Search Quality Metrics

* **Reciprocal Rank Fusion (RRF):** Combines Full-Text BM25 ranks + Vector Search ranks without worrying about different score scales: `RRF_score = 1.0 / (k + keyword_rank) + 1.0 / (k + vector_rank)` (standard `k = 60`).
  * *Example:* Rank #1 in Full-Text (`1/61 = 0.0164`) + Rank #3 in Vector (`1/63 = 0.0159`) = **`0.0323`** (ranks higher than a match in only one list).
* **3 Search Quality Metrics:**
  * **Precision:** % of returned results that are relevant (low noise).
  * **Recall:** % of all relevant documents in the database that were found (few misses).
  * **Mean Reciprocal Rank (MRR):** How high the first relevant result appears at the top of the list.

```sql
DECLARE @searchText NVARCHAR(1000) = N'durable tires that resist punctures on rough terrain';
DECLARE @searchVector VECTOR(1536) = AI_GENERATE_EMBEDDINGS(@searchText USE MODEL my_external_model);
DECLARE @topN INT = 50, @rrfK INT = 60;

WITH keyword_search AS (
    -- Step 1: Top 50 Full-Text keyword matches ranked by BM25 score
    SELECT TOP (@topN) r.ReviewID, RANK() OVER (ORDER BY ft.[RANK] DESC) AS keyword_rank
    FROM dbo.ProductReview AS r
    INNER JOIN FREETEXTTABLE(dbo.ProductReview, (ReviewTitle, ReviewText), @searchText) AS ft
        ON r.ReviewID = ft.[KEY]
),
vector_search AS (
    -- Step 2: Top 50 Vector semantic matches using DiskANN index
    SELECT TOP (@topN) WITH APPROXIMATE r.ReviewID, RANK() OVER (ORDER BY vs.distance ASC) AS vector_rank
    FROM VECTOR_SEARCH(
        TABLE = dbo.ProductReview AS r, COLUMN = ReviewVector,
        SIMILAR_TO = @searchVector, METRIC = 'cosine'
    ) AS vs
),
combined AS (
    -- Step 3: Fuse both ranked lists using RRF (k = 60)
    SELECT
        COALESCE(ks.ReviewID, vs.ReviewID) AS ReviewID,
        ks.keyword_rank, vs.vector_rank,
        COALESCE(1.0 / (@rrfK + ks.keyword_rank), 0.0) +
        COALESCE(1.0 / (@rrfK + vs.vector_rank), 0.0) AS rrf_score
    FROM keyword_search AS ks
    FULL OUTER JOIN vector_search AS vs ON ks.ReviewID = vs.ReviewID
)
-- Step 4: Return top 10 fused results with product details
SELECT TOP (10) p.Name AS ProductName, r.ReviewTitle, r.Rating, c.keyword_rank, c.vector_rank, c.rrf_score
FROM combined AS c
INNER JOIN dbo.ProductReview AS r ON c.ReviewID = r.ReviewID
INNER JOIN SalesLT.Product AS p ON r.ProductID = p.ProductID
ORDER BY c.rrf_score DESC;
```

---

## Part 4: RAG & External REST Endpoints (Domain 3: 25–30%)

### 1. Chunking with [`AI_GENERATE_CHUNKS`](https://learn.microsoft.com/en-us/sql/t-sql/functions/ai-generate-chunks-transact-sql?view=sql-server-ver17)

`CHUNK_SIZE` = characters per chunk; `OVERLAP` = percentage from **`0` to `50`**.

```sql
-- Step 1: Split long documents into overlapping chunks and embed each chunk in one statement
INSERT INTO dbo.DocChunks (DocID, ChunkText, Embedding)
SELECT d.DocID, c.chunk, AI_GENERATE_EMBEDDINGS(c.chunk USE MODEL my_external_model)
FROM dbo.Documents AS d
CROSS APPLY AI_GENERATE_CHUNKS(SOURCE = d.BodyText, CHUNK_TYPE = FIXED, CHUNK_SIZE = 500, OVERLAP = 10) AS c;
```

### 2. Calling LLMs with [`sp_invoke_external_rest_endpoint`](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-invoke-external-rest-endpoint-transact-sql?view=sql-server-ver17)

* **SQL Server 2025 Prerequisite:** `EXEC sp_configure 'external rest endpoint enabled', 1; RECONFIGURE;` (on by default in Azure SQL DB).
* **Permission:** `EXECUTE ANY EXTERNAL ENDPOINT`.
* **Return Value:** `0` = Success (`2xx`); `429` = Throttled; `401`/`403` = Unauthorized.

```sql
DECLARE @question NVARCHAR(500) = N'Which pedals fit the Mountain-500 bike?';
DECLARE @q VECTOR(1536) = AI_GENERATE_EMBEDDINGS(@question USE MODEL my_external_model);

-- Step 1: Retrieve top 5 relevant chunks as JSON
DECLARE @context NVARCHAR(MAX) = (
    SELECT TOP (5) WITH APPROXIMATE c.ChunkText
    FROM VECTOR_SEARCH(TABLE = dbo.DocChunks AS c, COLUMN = Embedding, SIMILAR_TO = @q, METRIC = 'cosine') AS s
    ORDER BY s.distance ASC FOR JSON PATH
);

-- Step 2: Build grounded prompt JSON payload
DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT(
    'messages': JSON_ARRAY(
        JSON_OBJECT('role': 'system', 'content': N'Answer ONLY using the provided JSON context.'),
        JSON_OBJECT('role': 'user',   'content': N'Context: ' + @context + N' Question: ' + @question)
    ),
    'max_tokens': 500, 'temperature': 0.2
);

-- Step 3: Call Azure OpenAI with retry support
DECLARE @response NVARCHAR(MAX), @returnValue INT;
EXEC @returnValue = sp_invoke_external_rest_endpoint
    @url = N'https://my-ai-foundry.openai.azure.com/openai/deployments/gpt-4o/chat/completions?api-version=2024-06-01',
    @method = 'POST', @payload = @payload, @credential = [https://my-ai-foundry.openai.azure.com/],
    @retry_count = 3, @timeout = 30, @response = @response OUTPUT;

-- Step 4: Parse response at $.result.choices[0].message.content
IF @returnValue = 0
    SELECT JSON_VALUE(@response, '$.result.choices[0].message.content') AS GroundedAnswer;
ELSE
    SELECT @returnValue AS HttpStatusCode, JSON_VALUE(@response, '$.response.status.http.description') AS ErrorReason;
```

---

## Part 5: Data API Builder (DAB), Azure Hosting & SQL MCP Server (Domain 2: 35–40%)

### 1. Configuration Anatomy & Multi-Environment Setup

**[Data API Builder (DAB)](https://learn.microsoft.com/en-us/azure/data-api-builder/)** reads one JSON file (`dab-config.json`) to auto-generate **REST** (`/api`), **GraphQL** (`/graphql`), and **MCP** (`/mcp`) endpoints.

* **4 Top-Level Sections:**
  * `$schema`: Enables JSON schema validation and IntelliSense.
  * `data-source`: Database type (`mssql`), connection string (`@env('DATABASE_CONNECTION_STRING')`), and `"options": { "set-session-context": true }` (passes user claims into SQL's `SESSION_CONTEXT()` for **Row-Level Security** and auditing).
  * `runtime`: Controls `/api`, `/graphql` (`allow-introspection`, `depth-limit`, `multiple-mutations`), CORS (`origins`), authentication (`StaticWebApps`, `EntraID`), and global caching.
  * `entities`: Lists exposed `table`, `view`, or `stored-procedure` objects, plus permissions, per-entity caching, and relationships.
* **Multi-Environment Overrides:** Keep shared settings in `dab-config.json` and put overrides in `dab-config.development.json`, `dab-config.staging.json`, and `dab-config.production.json`. Start with `dab start --config dab-config.production.json` (or set `ENV DAB_ENVIRONMENT=production` in Docker).

```json
{
  "$schema": "https://github.com/Azure/data-api-builder/releases/download/v1.1.7/dab.draft.schema.json",
  "data-source": {
    "database-type": "mssql",
    "connection-string": "@env('DATABASE_CONNECTION_STRING')",
    "options": {
      "set-session-context": true
    }
  },
  "runtime": {
    "rest": { "enabled": true, "path": "/api" },
    "graphql": {
      "enabled": true,
      "path": "/graphql",
      "allow-introspection": true,
      "depth-limit": 8,
      "multiple-mutations": { "create": { "enabled": true } }
    },
    "host": {
      "cors": { "origins": ["http://localhost:3000"], "allow-credentials": false },
      "authentication": { "provider": "StaticWebApps" }
    }
  },
  "entities": {}
}
```

### 2. Entities: Caching, REST, Stored Procedures & GraphQL Relationships

* **Entity Types:** `table`, `view` (always requires `--source.key-fields`), or `stored-procedure` (`"actions": ["execute"]`; set GraphQL `"operation": "query"` for reads or `"mutation"` for writes).
* **Caching:** Configure globally in `runtime` or per-entity as a sibling of `rest`/`graphql` (`"cache": { "enabled": true, "ttl-seconds": 60 }`).
* **Row-Level Database Policies:** Restrict rows per role directly in `dab-config.json` (e.g., `"policy": { "database": "@item.IsPublic eq true" }`).

```json
"entities": {
  "Product": {
    "source": { "object": "dbo.Products", "type": "table" },
    "rest": {
      "enabled": true,
      "path": "/products",
      "methods": { "get": true, "post": true, "put": false, "patch": true, "delete": true }
    },
    "graphql": { "enabled": true },
    "cache": { "enabled": true, "ttl-seconds": 60 },
    "permissions": [{ "role": "anonymous", "actions": ["read"] }]
  },
  "GetProductsByPriceRange": {
    "source": {
      "object": "dbo.GetProductsByPriceRange",
      "type": "stored-procedure",
      "parameters": { "MinPrice": "minPrice", "MaxPrice": "maxPrice" }
    },
    "rest": { "enabled": true, "path": "/products/by-price-range", "methods": { "get": true, "post": true } },
    "graphql": { "enabled": true, "operation": "query" },
    "permissions": [{ "role": "authenticated", "actions": ["execute"] }]
  },
  "Order": {
    "source": { "object": "dbo.Orders", "type": "table" },
    "relationships": {
      "customer": { "cardinality": "one", "target.entity": "Customer", "source.fields": ["CustomerID"], "target.fields": ["CustomerID"] },
      "orderDetails": { "cardinality": "many", "target.entity": "OrderDetail", "source.fields": ["OrderID"], "target.fields": ["OrderID"] }
    },
    "permissions": [{ "role": "authenticated", "actions": ["read"] }]
  }
}
```

```http
### Step 1: REST Cursor Pagination ($first and $after)
GET /api/products?$first=10
GET /api/products?$first=10&$after=eyJQcm9kdWN0SUQiOjEwfQ==

### Step 2: REST Filtering (gt, gte, lt, lte, eq, neq, contains, startsWith, endsWith)
GET /api/products?$filter=price gt 100 and stockQuantity gt 0

### Step 3: Calling a Stored Procedure via REST POST
POST /api/products/by-price-range
Content-Type: application/json

{ "minPrice": 10, "maxPrice": 50 }
```

```graphql
# Fetch Orders + Customer + OrderDetails + Product in ONE single GraphQL request
query {
  orders(first: 10) {            # Step 1: Grab top 10 orders
    items {
      orderDate
      customer {                 # Step 2: Follow 1-to-1 relationship to Customer
        companyName
        contactName
      }
      orderDetails {             # Step 3: Follow 1-to-many relationship to OrderDetails
        items {
          quantity
          product {              # Step 4: Follow 1-to-1 relationship to Product
            productName
            unitPrice
          }
        }
      }
    }
  }
}
```

### 3. Packaging, Hosting & Monitoring DAB on Azure

| Azure Hosting Option | Best For (Exam Keywords) | Key Deployment Detail |
| :--- | :--- | :--- |
| **[Azure Container Apps](https://learn.microsoft.com/en-us/azure/data-api-builder/deployment/azure-container-apps)** | **Serverless scale-to-zero** when idle; auto-scales on traffic. | Package `dab-config.json` into official DAB container, expose port `5000`, pass connection string via `--secrets` and `secretref:`. |
| **Azure App Service** | Mature platform with deployment slots & custom domains. | Pull secrets cleanly via **Key Vault references** (`@Microsoft.KeyVault(SecretUri=...)`). |
| **Azure Static Web Apps** | Simplest setup alongside a static frontend. | Built-in **database connections** using `staticwebapps.database.config.json`; auto-exposes `/data-api/` and `/.auth/`. |

```dockerfile
# Multi-environment Dockerfile for Data API Builder
FROM mcr.microsoft.com/azure-databases/data-api-builder:latest
ARG ENVIRONMENT=production
COPY dab-config.json /App/dab-config.json
COPY dab-config.${ENVIRONMENT}.json /App/dab-config.${ENVIRONMENT}.json
ENV DAB_ENVIRONMENT=${ENVIRONMENT}
ENV ASPNETCORE_URLS="http://+:5000"
EXPOSE 5000
```

```bash
# OPTION A: Deploy to Azure Container Apps (Serverless scale-to-zero)
az containerapp create \
  --name dab-api --resource-group myResourceGroup --environment myContainerAppEnv \
  --image myregistry.azurecr.io/dab-api:v1 --target-port 5000 --ingress external \
  --secrets database-conn="<connection-string>" \
  --env-vars DATABASE_CONNECTION_STRING=secretref:database-conn

# OPTION B: Deploy to Azure App Service with Key Vault secret reference
az webapp create --name dab-api --resource-group myResourceGroup --plan myAppServicePlan \
  --deployment-container-image-name mcr.microsoft.com/azure-databases/data-api-builder:latest
az webapp config appsettings set --name dab-api --resource-group myResourceGroup \
  --settings DATABASE_CONNECTION_STRING="@Microsoft.KeyVault(SecretUri=https://myvault.vault.azure.net/secrets/db-connection)"

# OPTION C: Link Azure Static Web Apps Database Connection
az staticwebapp dbconnection create --name myStaticWebApp --resource-group myResourceGroup \
  --db-type mssql --db-resource-id /subscriptions/.../servers/myserver/databases/mydb
```

* **CI/CD for DAB (`.github/workflows/deploy-dab.yml`):** Trigger on `paths: ['dab-config*.json', 'Dockerfile']` → `azure/docker-login@v1` → build & push to Azure Container Registry → `azure/container-apps-deploy-action@v1`.
* **Monitoring:** Set `APPLICATIONINSIGHTS_CONNECTION_STRING` for automatic request/SQL dependency traces; link Container Apps environment to **Log Analytics** (`az containerapp env update --logs-workspace-id <id>`); create metric alerts (`az monitor metrics alert create --condition "avg requests/failed > 5"`).

### 4. SQL MCP Server (AI Agents)

Exposes 6 safe structured tools (`describe_entities`, `read_records`, `create_record`, `update_record`, `delete_record`, `execute_entity`) at `/mcp` with **no DDL / raw SQL**.
* Enforce `azure-identity` auth, restrict `allowedOperations` (omit `delete` from the agent's role permissions in `dab-config.json`), block sensitive tables (`deniedTables`), and cap `maxRowsReturned`.

---

## Quick Exam-Day Cheat Sheet: "If the Question Says X, Pick Y"

| Exam Scenario | Pick This Answer |
| :--- | :--- |
| Auto-pause compute when idle and pay only for storage | **Azure SQL Database (General Purpose Serverless)** |
| Need I/O latency under 2 ms + free read-only reporting replica | **Azure SQL Database (Business Critical)** |
| Database exceeds 4 TB (up to 128 TB) with named read replicas | **Azure SQL Database (Hyperscale)** |
| Need SQL Server Agent, Database Mail, or 3-part cross-DB queries in PaaS | **Azure SQL Managed Instance** |
| Zero-ETL mirroring of operational SQL tables into OneLake Delta Parquet | **SQL Database in Microsoft Fabric** |
| Query past prices as of any point in time | **Temporal Table** (`SYSTEM_VERSIONING = ON` + `FOR SYSTEM_TIME AS OF`) |
| Cryptographically prove to auditors no one altered records | **Ledger Table** (`WITH (LEDGER = ON)`) |
| Encrypt database files & backups on disk automatically | **Transparent Data Encryption (TDE)** |
| Ensure DBAs and cloud admins can never read sensitive data | **Always Encrypted** (CMK in Azure Key Vault) |
| Hide credit card/salary from support staff, let Finance see all | **Dynamic Data Masking** + `GRANT UNMASK` |
| Ensure each tenant or manager only sees their own rows | **Row-Level Security** (`SECURITY POLICY` + Inline TVF) |
| Private `10.x.x.x` VNet access to Azure SQL with no public IPs | **Azure Private Endpoint** |
| Query got slower after a deploy; fix with no code change | **Query Store** (`sp_query_store_force_plan` / `sp_query_store_set_hints`) |
| Spot Key Lookups, stale stats, or Table Scans on one query | **Actual Execution Plan** (`SET STATISTICS XML ON`) |
| Find active head blocker or deadlock victim (Error 1205) | **`sys.dm_exec_requests`** / **`database_xml_deadlock_report`** |
| Preview T-SQL deploy script or flag `TableDataMotion` before prod | **`SqlPackage` `/Action:Script`** & **`/Action:DeployReport`** |
| Passwordless GitHub Actions deploy to Azure SQL | **OIDC (`azure/login@v2` + `id-token: write`)** + **`azure/sql-action`** |
| Ensure DB team reviews every `.sql` PR in GitHub | **`.github/CODEOWNERS`** + **Branch Protection / Build Validation** |
| Pass DAB user claims to SQL `SESSION_CONTEXT()` for RLS | **`"set-session-context": true`** under `data-source.options` |
| Host Data API Builder with serverless scale-to-zero | **Azure Container Apps** |
| React to SQL row changes in serverless microservices (no history needed) | **Change Tracking + Azure Functions `[SqlTrigger]`** |
| Capture both old and new values for ETL/audit | **Change Data Capture (CDC)** |
| Stream row changes with sub-second latency to Azure Event Hubs | **Change Event Streaming (CES)** (`sp_create_event_stream_group`) |
| Debug vector dimension mismatch or inspect vector base type | **`VECTORPROPERTY(vec, 'Dimensions' | 'BaseType')`** |
| Keep a table writable after creating a DiskANN vector index | **`ALTER DATABASE SCOPED CONFIGURATION SET ALLOW_STALE_VECTOR_INDEX = ON`** |
| Exact semantic search on under 50k rows vs. fast ANN on millions | **`VECTOR_DISTANCE` (ENN)** vs. **`CREATE VECTOR INDEX (DiskANN)` + `VECTOR_SEARCH` (ANN)** |
| Combine semantic meaning + exact SKU/keyword search | **Hybrid Search** (`VECTOR_SEARCH` + `FREETEXTTABLE` + **RRF** `1/(60+rank)`) |
| Fetch an order, line items, and customer in one API call | **GraphQL relationships** in Data API builder |
| Let an AI agent read/update SQL safely without DDL | **SQL MCP Server** (`/mcp` in Data API builder) |
