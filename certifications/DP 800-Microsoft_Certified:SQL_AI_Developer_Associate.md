# DP-800 Complete Exam-Ready Study Notes (Unified & Reviewed Edition)

This unified guide covers **Part 0 (Beginner-to-Pro T-SQL & Stored Procedures)**, **Domains 1–3**, and the **Exam-Day Rapid Cheat Sheet** for **Exam DP-800: Developing AI-Enabled Database Solutions** (Microsoft Certified: SQL AI Developer Associate). Everything is written in plain English with **step-by-step execution comments inside every SQL query** and **Exam Trap** callouts.

* **Domain 1:** Design and Develop Database Solutions (**35–40%**)
* **Domain 2:** Secure, Optimize, and Deploy Database Solutions (**35–40%**)
* **Domain 3:** Implement AI Capabilities in Database Solutions (**25–30%**)

---

## Part 0: How to Think Like a T-SQL Pro

### 0.1 How You Write SQL vs. How SQL Actually Runs It

SQL Server does **not** run your query from top to bottom starting with `SELECT`. It always executes clauses in this exact order:

| Step | Clause | What SQL Server Actually Does | Exam Trap This Prevents |
| :--- | :--- | :--- | :--- |
| **1** | `FROM` & `JOIN` | Loads tables and matches rows using `ON`. | Filtering a `LEFT JOIN` table inside `WHERE` instead of `ON` accidentally turns it into an `INNER JOIN`. |
| **2** | `WHERE` | Filters raw rows **before** any grouping happens. | You cannot use `SUM()`, `COUNT()`, or a `SELECT` alias in `WHERE` because `SELECT` hasn't run yet. |
| **3** | `GROUP BY` | Puts surviving rows into buckets (e.g., one bucket per customer). | Every column in `SELECT` must either be in `GROUP BY` or inside an aggregate (`SUM`, `COUNT`). |
| **4** | `HAVING` | Filters the **grouped buckets** after totals are calculated. | Never put normal row filters in `HAVING`—filter raw rows early in `WHERE`. |
| **5** | `SELECT` | Picks columns, runs window functions (`OVER`), and creates aliases. | Aliases created here can **only** be used in Step 6 (`ORDER BY`). |
| **6** | `ORDER BY` & `TOP` | Sorts the final result and limits how many rows return. | Never put `ORDER BY` inside a View unless paired with `TOP` or `OFFSET-FETCH`. |

```sql
-- Follow the Step numbers to see the REAL execution order
SELECT TOP (5)                                    -- Step 5 & 6: Pick columns, create aliases, take top 5
    c.CustomerID,
    c.CustomerName,
    COUNT(o.OrderID)   AS TotalOrders,
    SUM(o.OrderAmount) AS TotalSpent
FROM dbo.Customers AS c                           -- Step 1a: Start with Customers
INNER JOIN dbo.Orders AS o                        -- Step 1b: Match rows in Orders
    ON c.CustomerID = o.CustomerID
WHERE o.OrderDate >= '2026-01-01'                 -- Step 2: Drop old rows BEFORE grouping
GROUP BY c.CustomerID, c.CustomerName             -- Step 3: Put rows into one bucket per customer
HAVING SUM(o.OrderAmount) >= 500.00               -- Step 4: Keep only buckets totaling >= 500
ORDER BY TotalSpent DESC;                         -- Step 6: Sort highest spenders first (alias works here!)
```

---

### 0.2 From Beginner to Pro: How to Write SQL Queries Step by Step

#### Level 1: Beginner — Clean `SELECT`, Filtering & Sorting
* Always include the **schema name** (`dbo.Products`) so SQL reuses cached execution plans.
* Never use **`SELECT *`**—pulling huge `JSON` or `VECTOR(1536)` columns kills performance.
* Filter early in `WHERE` and sort/limit at the end (`ORDER BY` + `TOP`).

```sql
-- Goal: Get the 5 most expensive active bikes
SELECT TOP (5)                                    -- Step 3: Pick exact columns and keep top 5 rows
    ProductID,
    ProductName,
    BasePrice
FROM dbo.Products                                 -- Step 1: Read from the Products table
WHERE Category = N'Bikes'                         -- Step 2a: Keep only Bikes
  AND IsActive = 1                                -- Step 2b: Keep only active items
ORDER BY BasePrice DESC;                          -- Step 4: Sort highest price first
```

#### Level 2: Intermediate — Joining Tables & Grouping Data
* **`INNER JOIN`** returns only matching rows; **`LEFT JOIN`** keeps all rows from the left table and shows `NULL` when there is no match.
* **Exam Trap:** Put `LEFT JOIN` right-table filters in `ON`, not `WHERE`.

```sql
-- Classic Exam Pattern: Find customers who have NEVER placed an order
SELECT c.CustomerID, c.CustomerName               -- Step 3: Return unmatched customers
FROM dbo.Customers AS c                           -- Step 1a: Start with ALL customers
LEFT JOIN dbo.Orders AS o                         -- Step 1b: Try to match orders (NULL if none)
    ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;                          -- Step 2: Keep only rows with no match
```

#### Level 3: Advanced — CTEs (`WITH`), Window Functions (`OVER`) & `EXISTS`
* **CTEs (`WITH`):** Break complex logic into clean, named steps.
* **Window Functions (`OVER`):** Calculate rankings (`ROW_NUMBER`, `RANK`, `DENSE_RANK`) or running totals **without collapsing rows**.
* **`EXISTS` / `NOT EXISTS`:** Faster than `COUNT(*) > 0` and safer than `NOT IN` (**Exam Trap:** `NOT IN` silently returns zero rows if the subquery contains a single `NULL`).

```sql
-- Goal: Rank the top 2 most expensive products in EACH category
WITH RankedProducts AS (
    -- Step 1 (CTE): Assign a rank inside each Category using a Window Function
    SELECT
        Category,
        ProductName,
        BasePrice,
        ROW_NUMBER() OVER (PARTITION BY Category ORDER BY BasePrice DESC) AS PriceRank
    FROM dbo.Products
    WHERE IsActive = 1
)
-- Step 2 (Main Query): Filter on PriceRank (you cannot filter OVER directly in WHERE)
SELECT Category, ProductName, BasePrice, PriceRank
FROM RankedProducts
WHERE PriceRank <= 2
ORDER BY Category, PriceRank;
```

#### Level 4: Pro (DP-800 Level) — Fast, Index-Friendly T-SQL
* **Write SARGable Filters:** Never wrap an indexed column in a function (`YEAR(OrderDate) = 2026` forces a scan). Use ranges (`>=` and `<`) for an **Index Seek**.
* **Handle `NULL` Safely:** Use `IS NULL` / `IS NOT NULL` and `COALESCE(col, 0)`.
* **Match Data Types:** Comparing `NVARCHAR` to `VARCHAR` forces implicit conversions that break Index Seeks.
* **Use `UNION ALL` instead of `UNION`** (skips unnecessary duplicate sorting).
* **Think in Sets, Not Loops:** Replace `WHILE` loops/cursors with set-based `CASE`, `UPDATE`, and `MERGE`.

```sql
-- PRO QUERY: SARGable filters, safe NULL math, NOT EXISTS, and set-based CASE
SELECT
    o.OrderID,
    o.CustomerCode,
    o.OrderDate,
    o.SubTotal + COALESCE(o.TaxAmount, 0.00) AS FinalTotal,  -- Step 3a: Safe math if TaxAmount is NULL
    CASE
        WHEN o.SubTotal >= 1000 THEN 'High Value'            -- Step 3b: Set-based categorization (no loops!)
        WHEN o.SubTotal >= 250  THEN 'Standard'
        ELSE 'Small'
    END AS OrderTier
FROM dbo.Orders AS o                                         -- Step 1: Read Orders table
WHERE o.OrderDate >= '2026-01-01'                            -- Step 2a: SARGable range (Index Seek)
  AND o.OrderDate <  '2027-01-01'
  AND o.CustomerCode LIKE 'VIP%'                             -- Step 2b: Trailing wildcard uses Index Seek
  AND NOT EXISTS (                                           -- Step 2c: Safe with NULLs; stops at 1st match
      SELECT 1 FROM dbo.InactiveReps AS r WHERE r.RepID = o.SalesRepID
  );
```

#### Quick Summary: Beginner vs. Pro Query Mindset

| Habit | Beginner Way (Avoid) | Pro / Exam Way (Always Do) |
| :--- | :--- | :--- |
| **Selecting Columns** | `SELECT * FROM Orders` | `SELECT OrderID, OrderTotal FROM dbo.Orders` |
| **Date Filtering** | `WHERE YEAR(OrderDate) = 2026` | `WHERE OrderDate >= '2026-01-01' AND OrderDate < '2027-01-01'` |
| **Excluding Rows** | `WHERE ID NOT IN (SELECT ID ...)` | `WHERE NOT EXISTS (SELECT 1 ...)` |
| **Checking Existence** | `IF (SELECT COUNT(*) ...) > 0` | `IF EXISTS (SELECT 1 ...)` |
| **Combining Results** | `UNION` (unnecessary sort) | `UNION ALL` (when duplicates aren't an issue) |
| **Complex Logic** | Deeply nested subqueries | Named CTEs (`WITH`) + Window Functions (`OVER`) |
| **Math with `NULL`s** | `SubTotal + TaxAmount` | `SubTotal + COALESCE(TaxAmount, 0.00)` |

---

### 0.3 From Beginner to Pro: How to Write Stored Procedures Step by Step

A **Stored Procedure** is a saved recipe inside SQL Server. It gives you cached execution plans, least-privilege security (grant `EXECUTE` without exposing raw tables), and safe multi-table transactions.

#### Level 1: Beginner — Your First Stored Procedure
* Always use **`CREATE OR ALTER PROCEDURE dbo.Name`** (never prefix with `sp_`, or SQL checks `master` first).
* Always put **`SET NOCOUNT ON;`** at the top to eliminate extra network chatter.

```sql
-- Step 1: Name the procedure and define input parameter
CREATE OR ALTER PROCEDURE dbo.GetProductsByCategory
    @Category NVARCHAR(50)
AS
BEGIN
    -- Step 2: Turn off "(X rows affected)" messages
    SET NOCOUNT ON;

    -- Step 3: Return explicit columns
    SELECT ProductID, ProductName, BasePrice
    FROM dbo.Products
    WHERE Category = @Category
    ORDER BY BasePrice DESC;
END;
GO

EXEC dbo.GetProductsByCategory @Category = N'Bikes';
```

#### Level 2: Intermediate — Optional Parameters, Variables & `OUTPUT`
* Give parameters default values (`@Discount = 0.00`) to make them optional.
* Use **`SCOPE_IDENTITY()`**—never `@@IDENTITY`—to safely capture the ID created by *your* `INSERT`.

```sql
CREATE OR ALTER PROCEDURE dbo.AddNewProduct
    @ProductName  NVARCHAR(100),
    @BasePrice    DECIMAL(10,2),
    @Discount     DECIMAL(4,2) = 0.00,   -- Optional parameter
    @NewProductID INT OUTPUT             -- Returns new ID to caller
AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @FinalPrice DECIMAL(10,2) = @BasePrice - (@BasePrice * @Discount);

    INSERT INTO dbo.Products (ProductName, BasePrice)
    VALUES (@ProductName, @FinalPrice);

    SET @NewProductID = SCOPE_IDENTITY(); -- Step 1: Capture ID from THIS insert only
END;
GO

DECLARE @CreatedID INT;
EXEC dbo.AddNewProduct
    @ProductName  = N'Trail Helmet',
    @BasePrice    = 80.00,
    @NewProductID = @CreatedID OUTPUT;
SELECT @CreatedID AS CreatedProductID;
```

#### Level 3: Pro — The 6-Step Bulletproof Blueprint
1. **Define the Contract** (schema name + inputs + `OUTPUT`).
2. **Turn On Safety Switches** (`SET NOCOUNT ON;` + `SET XACT_ABORT ON;`).
3. **Validate Inputs First (Fail Fast)** using `THROW` *before* opening a transaction.
4. **Open `BEGIN TRY` and `BEGIN TRANSACTION`** for multi-table writes.
5. **Run Core Logic Safely** (set-based SQL, `WITH (UPDLOCK)` to stop concurrent overselling, `SCOPE_IDENTITY()`).
6. **Commit or Rollback (`BEGIN CATCH`)** (`IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION; THROW;`).

```sql
CREATE OR ALTER PROCEDURE dbo.PlaceCustomerOrder
    @CustomerID INT,
    @ProductID  INT,
    @Quantity   INT,
    @NewOrderID INT OUTPUT
AS
BEGIN
    -- STEP 1 & 2: Safety switches
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    -- STEP 3: Fail fast BEFORE opening a transaction
    IF @CustomerID IS NULL OR @CustomerID <= 0 THROW 50001, 'Invalid CustomerID.', 1;
    IF @Quantity   IS NULL OR @Quantity   <= 0 THROW 50002, 'Quantity must be > 0.', 1;

    DECLARE @UnitPrice DECIMAL(10,2), @CurrentStock INT;

    -- STEP 4: Protect multi-table writes with TRY...CATCH + Transaction
    BEGIN TRY
        BEGIN TRANSACTION;

            -- STEP 5a: Lock product row with UPDLOCK so two users cannot oversell stock
            SELECT @UnitPrice = BasePrice, @CurrentStock = StockQuantity
            FROM dbo.Products WITH (UPDLOCK)
            WHERE ProductID = @ProductID;

            IF @UnitPrice IS NULL        THROW 50003, 'Product not found.', 1;
            IF @CurrentStock < @Quantity THROW 50004, 'Not enough stock.', 1;

            -- STEP 5b: Insert order & capture ID
            INSERT INTO dbo.Orders (CustomerID, OrderDate, OrderTotal, OrderStatus)
            VALUES (@CustomerID, GETUTCDATE(), @UnitPrice * @Quantity, 'Pending');
            SET @NewOrderID = SCOPE_IDENTITY();

            -- STEP 5c: Deduct inventory
            UPDATE dbo.Products
            SET StockQuantity = StockQuantity - @Quantity
            WHERE ProductID = @ProductID;

        -- STEP 6a: Save all changes
        COMMIT TRANSACTION;
    END TRY
    BEGIN CATCH
        -- STEP 6b: Rollback open transaction and re-throw original error
        IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
        THROW;
    END CATCH
END;
```

#### Level 4: DP-800 Pro Rules (Dynamic SQL, Temp Tables & AI Calls)
* **Keep Transactions Short:** Never run external AI/REST calls (`sp_invoke_external_rest_endpoint`) inside `BEGIN TRANSACTION`—call the API first, then open a short transaction to save results.
* **`#TempTables` vs. `@TableVariables`:** Use `#TempTables` for large datasets; `@TableVariables` only for tiny sets (~100 rows or fewer).
* **Prevent SQL Injection:** Never concatenate user input into dynamic SQL—always use **`sp_executesql`** with typed parameters (and double-check AI-generated dynamic SQL).

```sql
-- Safe Dynamic SQL with sp_executesql (Zero SQL Injection Risk)
DECLARE @sql NVARCHAR(MAX) = N'SELECT OrderID, OrderTotal FROM dbo.Orders WHERE CustomerID = @CustID;';
EXEC sp_executesql @stmt = @sql, @params = N'@CustID INT', @CustID = 42;
```

#### Quick Summary: Beginner vs. Pro Stored Procedure Mindset

| Habit | Beginner Way (Avoid) | Pro / Exam Way (Always Do) |
| :--- | :--- | :--- |
| **Creating / Updating** | `DROP PROCEDURE` then `CREATE` | `CREATE OR ALTER PROCEDURE dbo.Name` |
| **Network Traffic** | Leaves default row counts on | `SET NOCOUNT ON;` |
| **Error Handling** | No `TRY...CATCH`; silent partial writes | `SET XACT_ABORT ON;` + `TRY...CATCH` + `ROLLBACK` + `THROW` |
| **Grabbing New ID** | `@@IDENTITY` | `SCOPE_IDENTITY()` |
| **Dynamic Queries** | `EXEC('SELECT ... ' + @Input)` | `EXEC sp_executesql` with typed parameters |
| **AI / REST Calls** | Inside `BEGIN TRANSACTION` | **Outside** `BEGIN TRANSACTION` (keep locks short) |

---

## Domain 1: Design & Develop Database Solutions (35–40%)

### 1.1 Choosing the Right SQL Platform

| Platform | Service Type | Pick It When the Exam Says... |
| :--- | :--- | :--- |
| **Azure SQL Database** | PaaS (Single DB) | Modern cloud apps, **Serverless** (auto-pauses when idle—pay only for storage), or **Hyperscale** (up to 128 TB). |
| **Azure SQL Managed Instance** | PaaS (Instance) | **SQL Server Agent**, **Database Mail**, **Service Broker**, **Linked Servers**, or 3-part cross-DB queries (`DB.Schema.Table`). |
| **SQL Server on Azure VM** | IaaS (OS + SQL) | Full Windows/Linux OS control, SQL IaaS Agent Extension, or Always On AG / FCI. |
| **SQL Database in Microsoft Fabric** | SaaS | **Zero-ETL** automatic mirroring to **OneLake (Delta Parquet)** and querying via the read-only **SQL Analytics Endpoint**. |

---

### 1.2 Special Table Types

* **Temporal Tables (`SYSTEM_VERSIONING = ON`):** Automatically track point-in-time row history.
  * **Exam Trap (Boundary Clauses):** `AS OF` (exact instant), `FROM start TO end` (**excludes** rows starting at `end`), `BETWEEN start AND end` (**includes** rows starting at `end`), `CONTAINED IN (start, end)` (only rows both opened and closed inside the window).
* **Ledger Tables (`LEDGER = ON`):** Cryptographic tamper-evident proof verified via `sp_verify_database_ledger_from_digest_storage`.
  * **Exam Trap:** **Updatable Ledger** (`SYSTEM_VERSIONING = ON, LEDGER = ON`) allows updates/deletes with history; **Append-Only Ledger** (`LEDGER = ON (APPEND_ONLY = ON)`) **blocks `UPDATE` and `DELETE` completely**.
* **Graph Tables (`AS NODE` / `AS EDGE`):** Model networks and fraud rings.
  * **Exam Traps:** Always insert `$node_id` (not business IDs) into `$from_id`/`$to_id`; use separate edge aliases (`f1`, `f2`) for multi-hop `MATCH`; add **`FOR PATH`** on participating tables for **`SHORTEST_PATH`**.
* **In-Memory OLTP (`MEMORY_OPTIMIZED = ON`):** Lock-free RAM tables on Business Critical / SQL Server for extreme throughput.
* **External Tables:** Query Parquet/CSV files directly in cloud storage without copying.

```sql
-- 1. TEMPORAL TABLE
CREATE TABLE dbo.Products (
    ProductID   INT PRIMARY KEY,
    ProductName NVARCHAR(100) NOT NULL,
    Price       DECIMAL(10,2) NOT NULL,
    ValidFrom   DATETIME2 GENERATED ALWAYS AS ROW START HIDDEN NOT NULL,
    ValidTo     DATETIME2 GENERATED ALWAYS AS ROW END   HIDDEN NOT NULL,
    PERIOD FOR SYSTEM_TIME (ValidFrom, ValidTo)
) WITH (SYSTEM_VERSIONING = ON (HISTORY_TABLE = dbo.ProductsHistory));

SELECT ProductID, Price FROM dbo.Products FOR SYSTEM_TIME AS OF '2026-10-01T12:00:00';

-- 2. APPEND-ONLY LEDGER TABLE (Blocks UPDATE and DELETE)
CREATE TABLE dbo.AuditEvents (
    EventID   BIGINT IDENTITY PRIMARY KEY,
    EventTime DATETIME2 NOT NULL,
    Payload   NVARCHAR(MAX) NOT NULL
) WITH (LEDGER = ON (APPEND_ONLY = ON));

-- 3. GRAPH SHORTEST_PATH (Requires FOR PATH + WITHIN GROUP (GRAPH PATH))
SELECT
    p1.Name AS StartPerson,
    STRING_AGG(p2.Name, ' -> ') WITHIN GROUP (GRAPH PATH) AS ConnectionPath
FROM dbo.Person AS p1,
     dbo.Friends FOR PATH AS f,
     dbo.Person FOR PATH AS p2
WHERE MATCH(SHORTEST_PATH(p1(-(f)->p2)+))
  AND p1.Name = 'Alice';
```

---

### 1.3 Keys, Sequences, Indexes & Table Partitioning

* **`IDENTITY` vs. `SEQUENCE`:** `IDENTITY` is tied to one table; `SEQUENCE` can be **shared across tables** and read before inserting via `NEXT VALUE FOR`.
* **Foreign Key Trap:** SQL Server does **not** automatically index Foreign Key columns—create nonclustered indexes on them yourself.
* **Index Types:** Clustered (1 per table), Nonclustered, **Covering (`INCLUDE`)** (eliminates Key Lookups), **Filtered (`WHERE`)**, and **Nonclustered Columnstore Index (NCCI)** (real-time analytics on OLTP tables).
* **Table Partitioning:** Use **`RANGE RIGHT`** for dates (boundary date lands in the newer/right partition; 4 boundaries = 5 partitions). **Exam Trap:** The Primary Key (and every unique index) **must include the partitioning column**.

```sql
-- Step 1: Partition Function (4 boundaries = 5 partitions) + Partition Scheme
CREATE PARTITION FUNCTION PF_OrderDate (DATE)
AS RANGE RIGHT FOR VALUES ('2025-01-01', '2025-04-01', '2025-07-01', '2025-10-01');

CREATE PARTITION SCHEME PS_OrderDate
AS PARTITION PF_OrderDate ALL TO ([PRIMARY]);

-- Step 2: Partitioned Table (OrderDate MUST be part of the Primary Key)
CREATE TABLE dbo.OrdersPartitioned (
    OrderID     BIGINT IDENTITY(1,1),
    OrderDate   DATE NOT NULL,
    TotalAmount DECIMAL(12,2) NOT NULL,
    CONSTRAINT PK_OrdersPartitioned PRIMARY KEY (OrderID, OrderDate)
) ON PS_OrderDate(OrderDate);

-- Step 3: Check row distribution per partition
SELECT $PARTITION.PF_OrderDate(OrderDate) AS PartitionNum, COUNT(*) AS RowsInPartition
FROM dbo.OrdersPartitioned
GROUP BY $PARTITION.PF_OrderDate(OrderDate);
```

---

### 1.4 Programmability, Recursive CTEs, Native JSON, Regex & Copilot

* **Views:** Hide joins or sensitive columns; add `WITH CHECK OPTION` to block writes violating the view's `WHERE` filter.
* **Inline TVFs (iTVFs):** Parameterized views called per row with `CROSS APPLY`. Avoid scalar UDFs in `WHERE` on large tables unless inlined.
* **Triggers:** Run inside the write transaction (`inserted`/`deleted` virtual tables)—**never** put slow HTTP/AI calls inside a trigger.
* **Recursive CTEs:** T-SQL does **not** use `WITH RECURSIVE`; combine Anchor + `UNION ALL` + Recursive member, and override default depth (100) with `OPTION (MAXRECURSION 50)`.
* **Native `JSON` Type:** Auto-validates and stores binary JSON. Use `.modify()` for in-place updates, `JSON_VALUE()` for scalars, `JSON_QUERY()` for arrays/objects, `OPENJSON()` to shred arrays, `JSON_CONTAINS()` to filter arrays, and `JSON_OBJECT()` / `JSON_ARRAYAGG()` to build JSON.
* **Regex & Fuzzy Matching:** Pick lightest first (`LIKE` → Full-Text → Regex → Fuzzy → Vector). Always narrow rows with an indexed filter before running `JARO_WINKLER_SIMILARITY` (`1.0` = exact) or `EDIT_DISTANCE` (`0` = exact).
* **AI-Assisted Authoring:** GitHub Copilot in SSMS/VS Code uses **`.github/copilot-instructions.md`** (repo-wide rules), **`.github/prompts/*.prompt.md`** (reusable prompts), and **`.vscode/mcp.json`** (MCP config).

```sql
-- Native JSON: Persisted Computed Column Index + In-Place .modify() + OPENJSON
CREATE TABLE dbo.CustomerProfiles (
    CustomerID  INT PRIMARY KEY,
    ProfileData JSON NOT NULL,
    City AS JSON_VALUE(ProfileData, '$.city') PERSISTED
);
CREATE NONCLUSTERED INDEX IX_CustomerProfiles_City ON dbo.CustomerProfiles (City);

-- Step 1: Update one JSON property in-place
UPDATE dbo.CustomerProfiles
SET ProfileData.modify('$.theme', 'dark')
WHERE CustomerID = 42;

-- Step 2: Filter JSON arrays and shred elements into rows
SELECT c.CustomerID, JSON_VALUE(c.ProfileData, 'lax $.city') AS City, j.Tag
FROM dbo.CustomerProfiles AS c
CROSS APPLY OPENJSON(c.ProfileData, '$.interests') WITH (Tag NVARCHAR(50) '$') AS j
WHERE JSON_CONTAINS(c.ProfileData, 'Running', '$.interests[*]') = 1;
```

---

## Domain 2: Secure, Optimize & Deploy Database Solutions (35–40%)

### 2.1 Data Protection: Encryption, Masking & Row-Level Security

| Feature | What It Protects | Key Exam Trap |
| :--- | :--- | :--- |
| **TDE** | Data files, logs & backups **at rest on disk**. | **Does NOT stop DBAs** or authorized users from reading plaintext via `SELECT`. |
| **Cell-Level Encryption** | Specific columns via `ENCRYPTBYKEY` / `DECRYPTBYKEY`. | SQL Server handles keys/decryption inside T-SQL. |
| **Always Encrypted** | Data at rest, in transit & in memory (**client driver** encrypts). | **DBAs never see plaintext.** `DETERMINISTIC` (needs `BIN2` collation) supports `=` & joins; `RANDOMIZED` needs **Secure Enclaves** for `LIKE` or `>`/`<`. |
| **Dynamic Data Masking (DDM)** | Masks output on screen (`default()`, `email()`, `partial()`, `random()`). | Plaintext on disk! Grant `UNMASK` at schema, table, or column level. |
| **Row-Level Security (RLS)** | Isolates rows per user/tenant via Inline TVF + `SECURITY POLICY`. | `FILTER PREDICATE` silently hides rows; `BLOCK PREDICATE` blocks unauthorized writes with an error. |

```sql
-- Multi-Tenant RLS using SESSION_CONTEXT
CREATE SCHEMA Security;
GO

-- Step 1: Inline TVF checking SESSION_CONTEXT
CREATE FUNCTION Security.fn_TenantFilter(@TenantID INT)
RETURNS TABLE WITH SCHEMABINDING AS
    RETURN SELECT 1 AS fn_result
           WHERE @TenantID = CAST(SESSION_CONTEXT(N'TenantID') AS INT);
GO

-- Step 2: Bind FILTER (reads) and BLOCK (writes) predicates
CREATE SECURITY POLICY Security.TenantPolicy
    ADD FILTER PREDICATE Security.fn_TenantFilter(TenantID) ON dbo.Orders,
    ADD BLOCK PREDICATE  Security.fn_TenantFilter(TenantID) ON dbo.Orders AFTER INSERT,
    ADD BLOCK PREDICATE  Security.fn_TenantFilter(TenantID) ON dbo.Orders AFTER UPDATE
WITH (STATE = ON);
GO

-- Step 3: App sets session context after opening connection
EXEC sp_set_session_context @key = N'TenantID', @value = 42;
```

---

### 2.2 Identity, Networking, Auditing & Securing AI Endpoints

* **Permissions:** `DENY` always overrides `GRANT`. Schema-level `GRANT` covers current *and future* objects.
* **Passwordless Auth:** Use **Microsoft Entra Managed Identity** (`CREATE USER [MyWebApp] FROM EXTERNAL PROVIDER`).
* **Network Isolation:** `sp_set_firewall_rule` is only for **public IPv4** ranges. For private VNet traffic (`10.x.x.x`), use **Azure Private Endpoint** and disable public access.
* **Auditing & Compliance:** On-prem uses SQL Server Audit (`fn_get_audit_file`); Azure SQL writes to **Blob Storage, Log Analytics (KQL), or Event Hubs**. Tag columns with `ADD SENSITIVITY CLASSIFICATION` and enable **Microsoft Defender for SQL**.
* **Securing AI Calls:** Assign the Azure SQL Managed Identity the **`Cognitive Services User`** RBAC role on Azure OpenAI, wrap calls in a stored procedure with logging, and grant `EXECUTE` only to a dedicated role (`AIFeatureUsers`).

---

### 2.3 Service Tiers, Concurrency, Execution Plans & Query Store

* **vCore Service Tiers:** **General Purpose** (default; supports **Serverless** auto-pause), **Business Critical** (**1–2 ms latency**, local SSDs, **1 free read-only replica**), **Hyperscale** (up to **128 TB**, named read replicas).
* **Concurrency & Locking:**
  * **RCSI** (default in Azure SQL & Fabric): Uses the **Persistent Version Store (PVS)** so **readers never block writers and writers never block readers**.
  * **`SNAPSHOT` Isolation:** Consistent transaction-start view; raises an update conflict error on write-write collisions.
  * **Optimized Locking:** **TID Locking** (1 lock per transaction) + **LAQ (Lock After Qualification)** (filters rows *before* locking; requires RCSI).
  * **ADR (Accelerated Database Recovery):** Always ON in Azure SQL for instant crash recovery/rollback via PVS.
* **Performance Diagnostics:**
  * **Actual Execution Plan (`SET STATISTICS XML ON`):** Spot stale stats (Estimated vs. Actual row mismatch), **Key Lookups** (add `INCLUDE` columns), and Table/Index Scans.
  * **Parameter Sniffing Fixes:** **Parameter Sensitive Plan (PSP) Optimization** (automatic multi-plan caching) or **Query Store** (`sp_query_store_force_plan` / `sp_query_store_set_hints` with `OPTION (RECOMPILE)`—zero code changes).
  * **Automatic Tuning:** `FORCE_LAST_GOOD_PLAN` is **ON by default**; `CREATE_INDEX` and `DROP_INDEX` are **OFF**.
  * **Deadlocks (Error 1205):** Access tables in consistent order, keep transactions short, use RCSI, add app retry logic, and capture XML in Azure SQL via `sqlserver.database_xml_deadlock_report`.

```sql
-- Step 1: Find active head blocker right now
SELECT r.session_id AS BlockedID, r.blocking_session_id AS BlockerID, r.wait_type, t.text
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.blocking_session_id <> 0;

-- Step 2: Fix a regressed query in Query Store without touching application code
EXEC sp_query_store_force_plan @query_id = 42, @plan_id = 17;
EXEC sp_query_store_set_hints  @query_id = 42, @query_hints = N'OPTION (RECOMPILE)';
```

---

### 2.4 CI/CD with SQL Database Projects (`.sqlproj` & `.dacpac`)

* **SDK-Style (`Microsoft.Build.Sql`):** Cross-platform format; `dotnet build` validates T-SQL against target SQL version and builds a **`.dacpac`**.
* **Pre/Post-Deploy Scripts:** Max **one** `PreDeploy` and **one** `PostDeploy` per project. Use SQLCMD `:r .\seed.sql` for child scripts and **idempotent `MERGE`** for reference data.
* **Schema Drift & Verification:** Use `.scmp` Schema Compare files, `SqlPackage` (`/Action:Extract`, `/Action:Script`, `/Action:DeployReport` to spot `TableDataMotion`), and `DacpacVerify`.
* **Passwordless CI/CD & Governance:** GitHub Actions uses **OIDC** (`permissions: id-token: write` + `azure/login@v2`) + **`azure/sql-action`** (auto-manages temporary firewall rules). Enforce PR reviews with **`.github/CODEOWNERS`** and run SSDT Unit Tests (`dotnet test` / `VSTest@2`) or **`tSQLt`** (`tSQLt.FakeTable`).

```bash
# Step 1: Build .dacpac and preview exact T-SQL / DeployReport XML
dotnet build MyDatabaseProject.sqlproj -c Release
sqlpackage /Action:Script       /SourceFile:bin/Release/MyDb.dacpac /TargetConnectionString:"{conn}" /OutputPath:Deploy.sql
sqlpackage /Action:DeployReport /SourceFile:bin/Release/MyDb.dacpac /TargetConnectionString:"{conn}" /OutputPath:Report.xml

# Step 2: Publish safely to production (block data loss & preserve extra prod objects)
sqlpackage /Action:Publish \
  /SourceFile:bin/Release/MyDb.dacpac \
  /TargetConnectionString:"{conn}" \
  /p:BlockOnPossibleDataLoss=true \
  /p:DropObjectsNotInSource=false
```

---

### 2.5 Tracking Data Changes (CT vs. CDC vs. CES)

| Feature | What It Captures | Pick It When the Exam Says... |
| :--- | :--- | :--- |
| **Change Tracking (CT)** | **Primary Key only** + `I`/`U`/`D` flag. | Lightweight sync, **Azure Functions `[SqlTrigger]`**, or re-embedding without needing old values. |
| **Change Data Capture (CDC)** | **Full before & after values** from transaction log. | Compliance audit history or warehouse ETL needing every historical change. |
| **Change Event Streaming (CES)** | Streams committed changes as **real-time JSON to Azure Event Hubs**. | **Sub-second latency**, zero polling, high-throughput streaming (`sp_enable_event_stream`, `sp_create_event_stream_group`, `sp_add_object_to_event_stream_group`). |

---

### 2.6 Data API Builder (DAB), Azure Hosting & SQL MCP Server

* **Core Config (`dab-config.json`):** Auto-generates **REST (`/api`)**, **GraphQL (`/graphql`)**, and **MCP (`/mcp`)**. Set `"set-session-context": true` under `data-source.options` to flow claims into SQL's `SESSION_CONTEXT()` for **RLS**.
* **Entities & Policies:** Views require `--source.key-fields`; stored procedures use `"actions": ["execute"]`. Hide sensitive columns with `"fields": { "exclude": ["InternalCost"] }` and enforce row policies with `"policy": { "database": "@item.TenantID eq @claims.tid" }`.
* **Azure Hosting:** **Azure Container Apps** (serverless scale-to-zero), **Azure App Service** (slots + Key Vault references), **Azure Static Web Apps** (built-in `/data-api/`).
* **SQL MCP Server (`/mcp`):** Gives AI agents 6 safe structured tools (`describe_entities`, `read_records`, `create_record`, `update_record`, `delete_record`, `execute_entity`) with **no raw SQL or DDL**. Restrict `delete` via role permissions in `dab-config.json`.

```bash
# Core DAB CLI workflow
dab init --database-type mssql --connection-string "@env('DATABASE_CONNECTION_STRING')" --host-mode Production
dab add Product --source dbo.Products --permissions "anonymous:read"
dab add ActiveOrders --source dbo.vActiveOrders --source.type view --source.key-fields "OrderID" --permissions "authenticated:read"
dab validate && dab start
```

---

## Domain 3: Implement AI Capabilities in Database Solutions (25–30%)

### 3.1 Quotas, Credentials, External Models & Maintenance

* **Quotas:** Measured in **TPM** and **RPM** (exceeding returns HTTP **`429`**). Deployment types: **Standard / Global Standard** (pay-per-token), **PTU** (reserved low-latency), **Global Batch** (async 24h at ~50% lower cost).
* **Standardized Credential:** Use the **URL prefix** as the credential name (`[https://myopenai.openai.azure.com]`) and lowercase `{"resourceid":"https://cognitiveservices.azure.com"}` so one Managed Identity credential works for **both** `CREATE EXTERNAL MODEL` and `sp_invoke_external_rest_endpoint`.
* **7 Embedding Maintenance Methods:** Triggers (low-write instant), Change Tracking (batch), CDC (column-level history), Azure Functions SQL Trigger (serverless offload), Logic Apps (low-code), CES (sub-second Event Hubs), and Microsoft Foundry (model lifecycle).

```sql
-- Step 1: Create Database Master Key once per database
IF NOT EXISTS (SELECT 1 FROM sys.symmetric_keys WHERE name = '##MS_DatabaseMasterKey##')
    CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<StrongPassword123!>';
GO

-- Step 2: Create Passwordless Managed Identity Credential
CREATE DATABASE SCOPED CREDENTIAL [https://myopenai.openai.azure.com]
WITH IDENTITY = 'Managed Identity',
     SECRET = '{"resourceid":"https://cognitiveservices.azure.com"}';
GO

-- Step 3: Register External Embedding Model & generate VECTOR(1536) embeddings
CREATE EXTERNAL MODEL my_embedding_model
WITH (
    LOCATION   = 'https://myopenai.openai.azure.com/openai/deployments/text-embedding-3-small/embeddings?api-version=2024-06-01',
    API_FORMAT = 'Azure OpenAI',
    MODEL_TYPE = EMBEDDINGS,
    MODEL      = 'text-embedding-3-small',
    CREDENTIAL = [https://myopenai.openai.azure.com],
    PARAMETERS = '{"dimensions":1536}'
);
GO

UPDATE dbo.ProductReview
SET ReviewVector = AI_GENERATE_EMBEDDINGS(ReviewTitle + ': ' + ReviewText USE MODEL my_embedding_model);
```

---

### 3.2 Vector Search: Metrics, ENN vs. ANN & DiskANN

* **Distance Metrics (Smaller = Closer):** `'cosine'` (best default for text; `0` = identical, `2` = opposite), `'euclidean'` (straight-line), `'dot'` (negative dot product).
* **Helpers:** `VECTORPROPERTY(vec, 'Dimensions' | 'BaseType')`, `VECTOR_NORMALIZE(vec, 'norm2')`, `VECTOR_NORM(vec, 'norm2')`.
* **ENN vs. ANN:**
  * **`VECTOR_DISTANCE` (ENN):** Scans every row (100% accurate). Pick for **< 50,000 rows** or heavily filtered subsets.
  * **`VECTOR_SEARCH` (ANN with DiskANN):** Millisecond search over **millions of rows**; requires **`TOP_N`** inside `VECTOR_SEARCH(...)`.
* **DiskANN Index Requirements:** Single-column integer clustered PK, at least 100 rows, non-partitioned, and **`ALLOW_STALE_VECTOR_INDEX = ON`** to keep the table writable.

```sql
-- Step 1: Enable DiskANN while keeping the table writable
ALTER DATABASE SCOPED CONFIGURATION SET PREVIEW_FEATURES = ON;
ALTER DATABASE SCOPED CONFIGURATION SET ALLOW_STALE_VECTOR_INDEX = ON;

CREATE VECTOR INDEX IX_Review_Vector
ON dbo.ProductReview(ReviewVector)
WITH (METRIC = 'cosine', TYPE = 'DISKANN');

-- Step 2: Embed query once and run ANN search with required TOP_N
DECLARE @qVec VECTOR(1536) = AI_GENERATE_EMBEDDINGS(N'warm winter gloves' USE MODEL my_embedding_model);

SELECT r.ReviewID, r.ReviewTitle, vs.distance
FROM VECTOR_SEARCH(
    TABLE      = dbo.ProductReview AS r,
    COLUMN     = ReviewVector,
    SIMILAR_TO = @qVec,
    METRIC     = 'cosine',
    TOP_N      = 10
) AS vs
WHERE r.Rating >= 4
ORDER BY vs.distance ASC;
```

---

### 3.3 Full-Text Search & Hybrid Search (RRF)

* **`CONTAINS` / `CONTAINSTABLE`:** Exact terms, phrases, prefixes (`"light*"`), `NEAR((a, b))`, `FORMSOF(INFLECTIONAL, "ride")`.
* **`FREETEXT` / `FREETEXTTABLE`:** Meaning-based keyword search (auto-inflections + drops stopwords). Always join `ft.[KEY]` to the table's Primary Key.
* **Hybrid Search with RRF (Reciprocal Rank Fusion):** Fuses Full-Text + Vector ranks via `1.0 / (60 + keyword_rank) + 1.0 / (60 + vector_rank)`.
* **Metrics:** **Precision** (low noise), **Recall** (few misses), **MRR** (how close to #1 the first relevant hit appears).

```sql
DECLARE @qText NVARCHAR(500) = N'durable puncture resistant bike tires';
DECLARE @qVec  VECTOR(1536)  = AI_GENERATE_EMBEDDINGS(@qText USE MODEL my_embedding_model);
DECLARE @k INT = 60;

WITH KeywordMatches AS (
    -- Step 1: Top 50 Full-Text keyword matches
    SELECT TOP (50) r.ReviewID, RANK() OVER (ORDER BY ft.[RANK] DESC) AS kw_rank
    FROM dbo.ProductReview AS r
    INNER JOIN FREETEXTTABLE(dbo.ProductReview, (ReviewTitle, ReviewText), @qText) AS ft
        ON r.ReviewID = ft.[KEY]
),
VectorMatches AS (
    -- Step 2: Top 50 DiskANN semantic matches
    SELECT r.ReviewID, RANK() OVER (ORDER BY vs.distance ASC) AS vec_rank
    FROM VECTOR_SEARCH(
        TABLE = dbo.ProductReview AS r, COLUMN = ReviewVector,
        SIMILAR_TO = @qVec, METRIC = 'cosine', TOP_N = 50
    ) AS vs
)
-- Step 3: Fuse both lists with RRF (k = 60)
SELECT TOP (10)
    COALESCE(k.ReviewID, v.ReviewID) AS ReviewID,
    COALESCE(1.0 / (@k + k.kw_rank),  0.0) +
    COALESCE(1.0 / (@k + v.vec_rank), 0.0) AS rrf_score
FROM KeywordMatches AS k
FULL OUTER JOIN VectorMatches AS v ON k.ReviewID = v.ReviewID
ORDER BY rrf_score DESC;
```

---

### 3.4 End-to-End RAG in SQL (Chunking, Grounding & Semantic Caching)

* **Chunking (`AI_GENERATE_CHUNKS`):** Splits long text (`CHUNK_SIZE` in chars, `OVERLAP` from **`0` to `50`%**).
* **Formatting Context (`FOR JSON PATH`):** Use `WITHOUT_ARRAY_WRAPPER` for a single row, `INCLUDE_NULL_VALUES` when nulls matter, and `ROOT('Name')` to label arrays.
* **Prompting & REST Calls:** Put grounding rules in `system`, use low `temperature` (`0.2–0.5`), and call **`sp_invoke_external_rest_endpoint`** (requires `EXECUTE ANY EXTERNAL ENDPOINT`; on SQL Server 2025 enable via `sp_configure 'external rest endpoint enabled', 1; RECONFIGURE;`). Extract the answer from **`$.result.choices[0].message.content`**.
* **Semantic Caching:** Check a `SemanticCache` table via `VECTOR_DISTANCE < 0.08` *before* calling Azure OpenAI to cut latency and TPM costs.

```sql
-- Step 0: Chunk long documents and generate embeddings in one query
INSERT INTO dbo.DocChunks (DocID, ChunkText, Embedding)
SELECT d.DocID, c.chunk, AI_GENERATE_EMBEDDINGS(c.chunk USE MODEL my_embedding_model)
FROM dbo.Documents AS d
CROSS APPLY AI_GENERATE_CHUNKS(SOURCE = d.BodyText, CHUNK_TYPE = FIXED, CHUNK_SIZE = 500, OVERLAP = 10) AS c;
GO

CREATE OR ALTER PROCEDURE dbo.AskProductQuestion
    @Question NVARCHAR(1000),
    @Answer   NVARCHAR(MAX) OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @qVec VECTOR(1536), @context NVARCHAR(MAX), @payload NVARCHAR(MAX), @resp NVARCHAR(MAX), @rc INT;

    -- Step 1: Embed question using the SAME model used for the table
    SET @qVec = AI_GENERATE_EMBEDDINGS(@Question USE MODEL my_embedding_model);

    -- Step 2: Semantic Cache check — skip LLM call if a nearly identical question was already answered
    SELECT TOP (1) @Answer = AnswerText
    FROM dbo.SemanticCache
    WHERE VECTOR_DISTANCE('cosine', QuestionVector, @qVec) < 0.08
    ORDER BY VECTOR_DISTANCE('cosine', QuestionVector, @qVec) ASC;
    IF @Answer IS NOT NULL RETURN;

    -- Step 3: Retrieve top 5 closest reviews via DiskANN and format as JSON
    SET @context = (
        SELECT r.ReviewTitle, r.Rating, r.ReviewText
        FROM VECTOR_SEARCH(
            TABLE = dbo.ProductReview AS r, COLUMN = ReviewVector,
            SIMILAR_TO = @qVec, METRIC = 'cosine', TOP_N = 5
        ) AS vs
        ORDER BY vs.distance ASC
        FOR JSON PATH
    );
    IF @context IS NULL BEGIN SET @Answer = N'No matching reviews found.'; RETURN; END

    -- Step 4: Build grounded JSON prompt (low temperature = factual)
    SET @payload = JSON_OBJECT(
        'messages': JSON_ARRAY(
            JSON_OBJECT('role': 'system', 'content': N'Answer ONLY using the provided reviews. If unsure, say so.'),
            JSON_OBJECT('role': 'user',   'content': N'Reviews: ' + @context + CHAR(10) + N'Question: ' + @Question)
        ),
        'max_tokens': 500,
        'temperature': 0.3
    );

    -- Step 5: Call Azure OpenAI via Managed Identity with retry support
    EXEC @rc = sp_invoke_external_rest_endpoint
        @url         = N'https://myopenai.openai.azure.com/openai/deployments/gpt-4.1-mini/chat/completions?api-version=2025-01-01-preview',
        @method      = 'POST',
        @payload     = @payload,
        @credential  = [https://myopenai.openai.azure.com],
        @retry_count = 3,
        @timeout     = 30,
        @response    = @resp OUTPUT;

    -- Step 6: Extract answer or handle throttling (429) / auth (401/403) errors
    IF @rc = 0        SET @Answer = JSON_VALUE(@resp, '$.result.choices[0].message.content');
    ELSE IF @rc = 429 SET @Answer = N'AI service is throttled (TPM limit). Retry shortly.';
    ELSE              SET @Answer = N'AI call failed. Status: ' + CAST(@rc AS NVARCHAR(10));
END;
```

---

## Exam-Day Rapid Cheat Sheet: "If the Question Says X → Pick Y"

| Exam Keyword / Scenario | Pick This Answer |
| :--- | :--- |
| Auto-pause when idle, pay only for storage | **Azure SQL DB (General Purpose Serverless)** |
| 1–2 ms latency + 1 free read-only replica | **Azure SQL DB (Business Critical)** |
| Over 4 TB (up to 128 TB) + named read replicas | **Azure SQL DB (Hyperscale)** |
| SQL Agent, DB Mail, Linked Servers, 3-part cross-DB | **Azure SQL Managed Instance** |
| Zero-ETL mirroring to OneLake Delta Parquet | **SQL Database in Microsoft Fabric** |
| Query past prices as of any point in time | **Temporal Table** (`FOR SYSTEM_TIME AS OF`) |
| Tamper-evident logs that block `UPDATE`/`DELETE` | **Append-Only Ledger Table** (`APPEND_ONLY = ON`) |
| Variable-length graph traversal | **`SHORTEST_PATH`** + **`FOR PATH`** |
| Encrypt files/backups on disk automatically | **TDE** |
| Stop DBAs from reading sensitive columns | **Always Encrypted** (CMK in Key Vault) |
| Mask data for support, show full data to Finance | **Dynamic Data Masking** + `GRANT UNMASK` |
| Isolate tenants/managers to their own rows | **Row-Level Security** (`FILTER` + `BLOCK` predicates) |
| Private `10.x.x.x` VNet access, no public IPs | **Azure Private Endpoint** |
| Fix slow query after deploy with zero code change | **Query Store** (`sp_query_store_force_plan` / `set_hints`) |
| Prevent data loss during `SqlPackage` publish | **`/p:BlockOnPossibleDataLoss=true`** |
| Passwordless GitHub Actions `.dacpac` deploy | **OIDC (`id-token: write`)** + **`azure/sql-action`** |
| React to row changes in serverless Functions (no history) | **Change Tracking + Azure Functions `[SqlTrigger]`** |
| Full before-and-after values for ETL/audit | **Change Data Capture (CDC)** |
| Sub-second streaming of changes to Event Hubs | **Change Event Streaming (CES)** |
| Pass DAB user claims to SQL `SESSION_CONTEXT()` | **`"set-session-context": true`** |
| Scale-to-zero hosting for Data API Builder | **Azure Container Apps** |
| Safe AI agent DB access with no raw SQL/DDL | **SQL MCP Server** (`/mcp` in DAB) |
| Exact vector search (< 50k rows) vs. fast ANN (millions) | **`VECTOR_DISTANCE` (ENN)** vs. **`VECTOR_SEARCH` (`TOP_N`) + DiskANN** |
| Keep table writable after creating DiskANN index | **`ALLOW_STALE_VECTOR_INDEX = ON`** |
| Combine semantic meaning + exact SKU/keyword search | **Hybrid Search** (`VECTOR_SEARCH` + `FREETEXTTABLE` + **RRF**) |
| Cut LLM latency & TPM costs for repeat questions | **Semantic Caching** (`VECTOR_DISTANCE < 0.08`) |
| Extract grounded LLM reply from REST call | **`JSON_VALUE(@response, '$.result.choices[0].message.content')`** |
