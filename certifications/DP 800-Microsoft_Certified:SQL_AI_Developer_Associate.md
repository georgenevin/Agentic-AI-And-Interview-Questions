# DP-800 Complete Exam-Ready Study Notes (Full Uncompressed Edition)

This comprehensive guide covers **Part 0 (Beginner-to-Pro T-SQL & Stored Procedures)**, **Domains 1–3** (aligned with the official Microsoft DP-800 Study Guide), and the **Exam-Day Rapid Cheat Sheet** for **Exam DP-800: Developing AI-Enabled Database Solutions** (Microsoft Certified: SQL AI Developer Associate). Everything is written in plain English with **step-by-step execution comments inside every SQL query** and **Exam Trap** callouts.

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

### 1.3 Table Constraints, Sequences, Indexes & Table Partitioning

#### A. Table Constraints (Clear Definitions & Exam Rules)
Constraints are **rules enforced directly by the SQL Server engine** so bad or inconsistent data can never enter your tables—no matter which app, API, or AI agent writes to the database.

| Constraint | Plain-English Definition | Key Exam Rules & Traps |
| :--- | :--- | :--- |
| **`PRIMARY KEY` (PK)** | Uniquely identifies every row in a table (like a passport number). | Only **one** PK per table. **Never allows `NULL`s**. Automatically creates a **Clustered Index** (unless one already exists). |
| **`FOREIGN KEY` (FK)** | Enforces **referential integrity** by ensuring a value in a child table (e.g., `Orders.CustomerID`) matches an existing PK or `UNIQUE` key in a parent table (`Customers.CustomerID`). | **Exam Trap:** SQL Server does **NOT** automatically create an index on FK columns—always add a nonclustered index manually for fast joins. Supports cascading actions: `ON DELETE NO ACTION` (default—blocks delete), `ON DELETE CASCADE` (deletes child rows), `ON DELETE SET NULL` (sets child FK to `NULL`), and `ON DELETE SET DEFAULT`. |
| **`UNIQUE`** | Guarantees no two rows have the same value in a column (e.g., `Email` or `SKU`). | Unlike `PRIMARY KEY`, you can have **multiple** `UNIQUE` constraints per table, and in SQL Server a `UNIQUE` constraint allows **at most one `NULL`** value. Automatically creates a **Nonclustered Index**. |
| **`CHECK`** | Validates that column values meet a custom boolean rule (e.g., `Price > 0` or `Rating BETWEEN 1 AND 5`). | Rejects `INSERT`/`UPDATE` if the condition evaluates to `FALSE`. **Exam Trap:** `NULL` evaluates to `UNKNOWN` (not `FALSE`), so `CHECK` allows `NULL` unless you also add `NOT NULL`. |
| **`DEFAULT`** | Automatically inserts a preset value when a column is omitted from an `INSERT` statement (e.g., `GETUTCDATE()` or `'Pending'`). | Does **not** trigger if the caller explicitly inserts `NULL`—it only fires when the column is left out of the `INSERT` list. |
| **`NOT NULL`** | Requires every row to contain a real value (forbids missing/unknown values). | Always apply to key columns, timestamps, and required business fields so `NULL`s don't break math or `NOT IN` queries. |

```sql
-- Complete Example: All 6 Constraints Working Together
CREATE TABLE dbo.CustomerOrders (
    OrderID      INT IDENTITY(1,1) NOT NULL,
    CustomerID   INT NOT NULL,
    OrderCode    VARCHAR(20) NOT NULL,
    OrderTotal   DECIMAL(10,2) NOT NULL,
    OrderStatus  VARCHAR(20) NOT NULL CONSTRAINT DF_CustomerOrders_Status DEFAULT ('Pending'),
    CreatedAt    DATETIME2   NOT NULL CONSTRAINT DF_CustomerOrders_Created DEFAULT (GETUTCDATE()),

    -- Step 1: Primary Key (uniquely identifies each order, no NULLs)
    CONSTRAINT PK_CustomerOrders PRIMARY KEY CLUSTERED (OrderID),

    -- Step 2: Unique Constraint (no duplicate OrderCodes; auto-creates nonclustered index)
    CONSTRAINT UQ_CustomerOrders_Code UNIQUE (OrderCode),

    -- Step 3: Check Constraint (blocks negative totals and invalid statuses)
    CONSTRAINT CK_CustomerOrders_Total  CHECK (OrderTotal >= 0.00),
    CONSTRAINT CK_CustomerOrders_Status CHECK (OrderStatus IN ('Pending', 'Paid', 'Shipped', 'Cancelled')),

    -- Step 4: Foreign Key (links to dbo.Customers; blocks deleting a customer who still has orders)
    CONSTRAINT FK_CustomerOrders_Customer FOREIGN KEY (CustomerID)
        REFERENCES dbo.Customers (CustomerID)
        ON DELETE NO ACTION
);

-- Step 5: Manually index the Foreign Key column (SQL Server does NOT do this automatically!)
CREATE NONCLUSTERED INDEX IX_CustomerOrders_CustomerID ON dbo.CustomerOrders (CustomerID);
```

#### B. `IDENTITY` vs. `SEQUENCE`, Indexes & Table Partitioning
* **`IDENTITY` vs. `SEQUENCE`:** `IDENTITY` is tied to one table; `SEQUENCE` can be **shared across tables** and read before inserting via `NEXT VALUE FOR`.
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

### 1.4 Programmability, Recursive CTEs, Native JSON & Regex/Fuzzy Search

* **Views:** Hide joins or sensitive columns; add `WITH CHECK OPTION` to block writes violating the view's `WHERE` filter.
* **Inline TVFs (iTVFs):** Parameterized views called per row with `CROSS APPLY`. Avoid scalar UDFs in `WHERE` on large tables unless inlined.
* **Triggers:** Run inside the write transaction (`inserted`/`deleted` virtual tables)—**never** put slow HTTP/AI calls inside a trigger.
* **Recursive CTEs:** T-SQL does **not** use `WITH RECURSIVE`; combine Anchor + `UNION ALL` + Recursive member, and override default depth (100) with `OPTION (MAXRECURSION 50)`.
* **Native `JSON` Type:** Auto-validates and stores binary JSON. Use `.modify()` for in-place updates, `JSON_VALUE()` for scalars, `JSON_QUERY()` for arrays/objects, `OPENJSON()` to shred arrays, `JSON_CONTAINS()` to filter arrays, and `JSON_OBJECT()` / `JSON_ARRAYAGG()` to build JSON.
* **Regex & Fuzzy Matching:** Pick lightest first (`LIKE` → Full-Text → Regex → Fuzzy → Vector). Always narrow rows with an indexed filter before running `JARO_WINKLER_SIMILARITY` (`1.0` = exact) or `EDIT_DISTANCE` (`0` = exact).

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

### 1.5 Enabling & Securing AI-Assisted Tools (Copilot & MCP)

#### A. How to Enable Each Copilot (Procedural Exam Questions)
* **GitHub Copilot in SSMS (22+):** Open **Visual Studio Installer** → click **Modify** on SSMS → **Workloads** tab → select **AI Assistance** → install, then sign in via the Copilot badge in the top-right corner.
* **GitHub Copilot in VS Code:** Open Extensions (`Ctrl+Shift+X`) → install the **GitHub Copilot** extension → sign in with an active Copilot subscription (Individual, Business, or Enterprise).
* **Microsoft Copilot in Fabric:** Requires **three** prerequisites:
  1. A **Fabric capacity (F2 or higher)** or Power BI Premium capacity (**P1 or higher**).
  2. Copilot enabled at the **tenant level** by your Fabric administrator.
  3. Appropriate permissions in your Fabric workspace.

#### B. Repo Configuration & Security Impact
* **Team Standards:** Store repo-wide T-SQL rules in **`.github/copilot-instructions.md`**, reusable task prompts in **`.github/prompts/*.prompt.md`**, and VS Code MCP endpoints in **`.vscode/mcp.json`**.
* **Security Impact:** Prompts, open code files, and **database schema metadata** are sent to cloud-based LLMs. Never paste passwords, connection strings, or customer PII into prompts. Always review AI-generated T-SQL for **SQL injection** (`sp_executesql`) and unintended `DROP`/`DELETE` statements.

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

### 2.3 Service Tiers, Compatibility Level, Concurrency, Execution Plans & Query Store

* **vCore Service Tiers:** **General Purpose** (default; supports **Serverless** auto-pause), **Business Critical** (**1–2 ms latency**, local SSDs, **1 free read-only replica**), **Hyperscale** (up to **128 TB**, named read replicas).
* **Database Compatibility Level (`COMPATIBILITY_LEVEL = 170`):** Controls which T-SQL syntax and **Intelligent Query Processing (IQP)** features (like Parameter Sensitive Plan Optimization and Scalar UDF Inlining) are active.
  * **Exam Trap:** After migrating an older database, new T-SQL/IQP features stay off until you raise the Compatibility Level. Always enable **Query Store** before upgrading it so you can force a previous plan if any query regresses.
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
-- Step 1: Check and upgrade Compatibility Level to unlock modern IQP & T-SQL features
SELECT name, compatibility_level FROM sys.databases WHERE name = DB_NAME();
ALTER DATABASE CURRENT SET COMPATIBILITY_LEVEL = 170;

-- Step 2: Find active head blocker right now
SELECT r.session_id AS BlockedID, r.blocking_session_id AS BlockerID, r.wait_type, t.text
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS t
WHERE r.blocking_session_id <> 0;

-- Step 3: Fix a regressed query in Query Store without touching application code
EXEC sp_query_store_force_plan @query_id = 42, @plan_id = 17;
EXEC sp_query_store_set_hints  @query_id = 42, @query_hints = N'OPTION (RECOMPILE)';
```

---

### 2.4 CI/CD with SQL Database Projects, Git Branching & `SqlPackage`

* **SDK-Style (`Microsoft.Build.Sql`):** Cross-platform format; `dotnet build` validates T-SQL against target SQL version and builds a **`.dacpac`**.
* **Git Branching, PRs & Conflict Resolution:**
  * Developers work in short-lived **feature branches** (`feature/add-vector-col`) off `main` and open a **Pull Request (PR)** back to `main`.
  * SDK-style projects automatically include `*.sql` files, **eliminating most `.sqlproj` XML merge conflicts** compared to legacy SSDT projects.
  * If two developers edit the same `.sql` file, resolve the conflict locally in Git, run **`dotnet build`** to verify zero broken object references, and push the resolved commit.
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

### 2.6 Data API Builder (DAB), Securing Endpoints, Azure Hosting & SQL MCP Server

* **Core Config (`dab-config.json`):** Auto-generates **REST (`/api`)**, **GraphQL (`/graphql`)**, and **MCP (`/mcp`)**. Set `"set-session-context": true` under `data-source.options` to flow claims into SQL's `SESSION_CONTEXT()` for **RLS**.
* **Securing REST, GraphQL & MCP Endpoints:**
  * **Disable GraphQL Introspection in Production:** Set `"allow-introspection": false` in `dab-config.production.json` so attackers cannot map your schema.
  * **Lock Down CORS:** Replace `"origins": ["*"]` with your exact frontend domain (`["https://app.contoso.com"]`).
  * **Field & Row Policies:** Hide sensitive columns with `"fields": { "exclude": ["InternalCost"] }` and enforce row policies with `"policy": { "database": "@item.TenantID eq @claims.tid" }`.
  * **Least-Privilege Roles:** Never grant `anonymous` write/delete permissions. For **MCP (`/mcp`)**, assign the AI agent a dedicated role that omits `delete` and excludes sensitive tables/columns.
* **Entities:** Views require `--source.key-fields`; stored procedures use `"actions": ["execute"]`.
* **Azure Hosting:** **Azure Container Apps** (serverless scale-to-zero), **Azure App Service** (slots + Key Vault references), **Azure Static Web Apps** (built-in `/data-api/`).
* **SQL MCP Server (`/mcp`):** Gives AI agents 6 safe structured tools (`describe_entities`, `read_records`, `create_record`, `update_record`, `delete_record`, `execute_entity`) with **no raw SQL or DDL**.

```bash
# Core DAB CLI workflow
dab init --database-type mssql --connection-string "@env('DATABASE_CONNECTION_STRING')" --host-mode Production
dab add Product --source dbo.Products --permissions "anonymous:read"
dab add ActiveOrders --source dbo.vActiveOrders --source.type view --source.key-fields "OrderID" --permissions "authenticated:read"
dab validate && dab start
```

---

## Domain 3: Implement AI Capabilities in Database Solutions (25–30%)

### 3.1 Quotas, Credentials, External Models, Column Selection & Maintenance

* **Quotas:** Measured in **TPM** and **RPM** (exceeding returns HTTP **`429`**). Deployment types: **Standard / Global Standard** (pay-per-token), **PTU** (reserved low-latency), **Global Batch** (async 24h at ~50% lower cost).
* **Standardized Credential:** Use the **URL prefix** as the credential name (`[https://myopenai.openai.azure.com]`) and lowercase `{"resourceid":"https://cognitiveservices.azure.com"}` so one Managed Identity credential works for **both** `CREATE EXTERNAL MODEL` and `sp_invoke_external_rest_endpoint`.
* **Choosing Which Columns to Embed (Exam Objective):**
  * **INCLUDE:** Descriptive text users search by (`ProductName`, `Category`, `Description`, `ReviewTitle`, `ReviewText`). Concatenate them with labels (e.g., `'Product: ' + Name + ' | Details: ' + Description`).
  * **EXCLUDE:** Surrogate keys/GUIDs (`ProductID`), high-churn operational numbers (`StockQuantity`, `LastLoginDate`—filter these in `WHERE` instead), and sensitive PII (`SSN`, `Salary`).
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

### 3.4 End-to-End RAG in SQL (Use Cases, Chunking, Grounding & Semantic Caching)

* **When to Pick RAG vs. Standard SQL:**
  * **Pick RAG:** Natural-language questions over unstructured/semi-structured text (reviews, tickets, manuals, policies) needing a **synthesized, grounded answer** from live database rows.
  * **Do NOT pick RAG:** Exact math (`SUM(Sales)`), strict aggregations, or deterministic ID/SKU lookups—use standard T-SQL or Full-Text Search.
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
| Enable Microsoft Copilot in Fabric | **F2+/P1+ capacity** + **Tenant-level setting ON** |
| Encrypt files/backups on disk automatically | **TDE** |
| Stop DBAs from reading sensitive columns | **Always Encrypted** (CMK in Key Vault) |
| Mask data for support, show full data to Finance | **Dynamic Data Masking** + `GRANT UNMASK` |
| Isolate tenants/managers to their own rows | **Row-Level Security** (`FILTER` + `BLOCK` predicates) |
| Private `10.x.x.x` VNet access, no public IPs | **Azure Private Endpoint** |
| Unlock modern IQP features after migrating older DB | **Upgrade `COMPATIBILITY_LEVEL`** (with Query Store ON) |
| Fix slow query after deploy with zero code change | **Query Store** (`sp_query_store_force_plan` / `set_hints`) |
| Prevent data loss during `SqlPackage` publish | **`/p:BlockOnPossibleDataLoss=true`** |
| Passwordless GitHub Actions `.dacpac` deploy | **OIDC (`id-token: write`)** + **`azure/sql-action`** |
| React to row changes in serverless Functions (no history) | **Change Tracking + Azure Functions `[SqlTrigger]`** |
| Full before-and-after values for ETL/audit | **Change Data Capture (CDC)** |
| Sub-second streaming of changes to Event Hubs | **Change Event Streaming (CES)** |
| Pass DAB user claims to SQL `SESSION_CONTEXT()` | **`"set-session-context": true`** |
| Stop attackers from mapping DAB GraphQL schema in prod | **`"allow-introspection": false`** |
| Scale-to-zero hosting for Data API Builder | **Azure Container Apps** |
| Safe AI agent DB access with no raw SQL/DDL | **SQL MCP Server** (`/mcp` in DAB) |
| Which columns to exclude from vector embeddings | **Surrogate IDs/GUIDs, high-churn numbers, and PII** |
| Exact vector search (< 50k rows) vs. fast ANN (millions) | **`VECTOR_DISTANCE` (ENN)** vs. **`VECTOR_SEARCH` (`TOP_N`) + DiskANN** |
| Keep table writable after creating DiskANN index | **`ALLOW_STALE_VECTOR_INDEX = ON`** |
| Combine semantic meaning + exact SKU/keyword search | **Hybrid Search** (`VECTOR_SEARCH` + `FREETEXTTABLE` + **RRF**) |
| Cut LLM latency & TPM costs for repeat questions | **Semantic Caching** (`VECTOR_DISTANCE < 0.08`) |
| Extract grounded LLM reply from REST call | **`JSON_VALUE(@response, '$.result.choices[0].message.content')`** |





# DP-800 Study Guide: Developing AI-Enabled Database Solutions

---

## Domain 1: Design & Develop Database Solutions (35–40%)

### 1. T-SQL Query Logic, Joins & Filtering
* **Joins & Filtering Trap:** Putting a `WHERE` filter on the right-hand table of a `LEFT JOIN` silently turns it into an `INNER JOIN` (because unmatched `NULL` rows get filtered out). Always put right-table conditions inside the `ON` clause, or filter for `IS NULL` when finding missing records.
* **CTEs (`WITH`):** Use Common Table Expressions to break complex queries into clean, named, readable steps.
* **Aggregations & `HAVING`:** Functions like `SUM()` and `COUNT()` collapse rows into one bucket per group. Use `WHERE` *before* grouping to filter raw rows, and `HAVING` *after* `GROUP BY` to filter aggregated buckets.
* **Window Functions:** `ROW_NUMBER()` assigns a strict `1, 2, 3...` sequence per partition (always unique, even on ties), whereas `RANK()` and `DENSE_RANK()` assign equal numbers to ties.
* **`NOT EXISTS` vs. `NOT IN`:** Always use `NOT EXISTS` instead of `NOT IN`. If a `NOT IN` subquery returns even a single `NULL`, the entire outer query returns **zero rows**.
* **Existence Checks:** Use `IF EXISTS (SELECT 1 ...)` for fast existence checks without retrieving actual column data.
* **Set Operators & Comparisons:** `UNION` removes duplicates (slower); `UNION ALL` keeps all rows (faster). `<>` means "not equal to".
* **Dynamic SQL & Error Handling:**
  * Build dynamic queries with `DECLARE @sql NVARCHAR(MAX) = N'...'` and run them safely with `EXEC sp_executesql`. Always pass external values as parameters to prevent SQL injection.
  * `SET XACT_ABORT ON` forces the entire transaction to roll back immediately on a runtime error.
  * `TRY...CATCH` catches errors with severity 11–19, but **skips** warnings and informational messages (severity 10 or lower).
  * Avoid non-deterministic functions like `GETDATE()` inside critical transactional logic or computed columns where deterministic behavior is required.
* **Programmability Objects:**
  * **Schemas:** Logical containers for objects (`Security.fn_CheckUser` = `Schema.Object`).
  * **Procedures & Views:** Use `CREATE OR ALTER` for idempotent deployments. Avoid multi-statement Table-Valued Functions (TVFs)—they act as a "black box" to the query optimizer and cause poor execution plans.
  * **Indexed Views:** Require `WITH SCHEMABINDING` (locks underlying table columns so they cannot be dropped) and `COUNT_BIG(*)` so SQL Server can maintain aggregations automatically without recomputing.

### 2. Specialized Tables & Partitioning
* **Temporal Tables (`SYSTEM_VERSIONING = ON`):** Automatically tracks full row history in a paired history table using two `DATETIME2 GENERATED ALWAYS AS ROW START/END HIDDEN NOT NULL` columns (`SysStartTime`, `SysEndTime`).
  * Query a point in time: `FOR SYSTEM_TIME AS OF '2026-01-01'`
  * Query all history: `FOR SYSTEM_TIME ALL`
* **Ledger Tables (`LEDGER = ON`):** Cryptographically protects data against tampering. `APPEND_ONLY = ON` blocks updates and deletes. Verify integrity against stored digests using `sys.sp_verify_database_ledger_from_digest_storage`.
* **Graph Tables (`AS NODE` / `AS EDGE`):** Models many-to-many relationships using internal `$node_id`, `$from_id`, and `$to_id` columns. Traverse relationships with `MATCH(p1-(k1)->p2-(k2)->p3)`. Use `ON DELETE CASCADE` on edge tables to automatically remove edges when a connected node is deleted.
* **Temp Objects:** Stored in `tempdb`.
* **Table Partitioning (The Cupboard Analogy):** Splits one massive table into smaller physical units ("drawers") while keeping it looking like one logical table.
  1. **Partition Function (`CREATE PARTITION FUNCTION`):** Defines the split boundary values.
     * `RANGE RIGHT`: Boundary value becomes the **first** value of the **next** partition (e.g., `'2026-02-01'` goes into Drawer 2).
     * `RANGE LEFT`: Boundary value becomes the **last** value of the **earlier** partition.
     * *Formula:* Number of partitions = `Number of split points + 1`.
  2. **Partition Scheme (`CREATE PARTITION SCHEME`):** Maps each partition to filegroups (e.g., `ALL TO ([PRIMARY])`). Never drop a partition scheme to delete old data—it defines storage layout and will break the table.
  3. **Maintenance Operations:** Check partition placement with `$PARTITION.FunctionName(value)`. Add boundaries with `SPLIT` (after `ALTER PARTITION SCHEME ... NEXT USED`), remove boundaries with `MERGE`, empty a single partition fast with `TRUNCATE`, or move a partition instantly to another table with `SWITCH`.
  4. **Indexing Rule:** Any unique non-clustered index on a partitioned table **must include the partition column** in its key.

### 3. Indexing & Storage Architecture
| Index Type | Best Use Case | Key Behavior |
| :--- | :--- | :--- |
| **Clustered Rowstore (B-Tree)** | OLTP single-row lookups, point updates, small table joins. | Orders the physical table by the key. |
| **Non-Clustered Rowstore** | Filtering/sorting on non-key columns. | Put equality (`=`) columns first, range/sort columns second, and display-only columns in `INCLUDE` to avoid **Key Lookups** and **Sort** operators. |
| **Filtered Non-Clustered** | Indexing only a subset of rows (e.g., `WHERE TaxNumber IS NOT NULL`). | Enables unique indexes that ignore `NULL`s; smaller and faster. |
| **Clustered Columnstore** | Data warehousing, large table scans, batch loads, aggregations. | High compression, batch-mode execution, aggregate pushdown. Small inserts land in a rowstore **Delta Store** until a tuple mover compresses a full rowgroup. |
| **Non-Clustered Columnstore** | Real-time operational analytics (HTAP) on a live OLTP table. | Analytics queries read the columnstore copy without blocking OLTP rowstore writes. |

### 4. JSON, Regular Expressions, Fuzzy Matching & Full-Text Search
* **Native `JSON` Data Type:** Stores JSON in binary format (`ALTER TABLE Product ADD Desc JSON`). Validate text columns with `CHECK (ISJSON(col) = 1)`.
* **JSON Functions:**
  * `JSON_VALUE(col, '$.path')`: Extracts a single scalar value (`NVARCHAR(4000)`). Use `strict $.path` to throw an error if missing; default `lax` mode returns `NULL`.
  * `JSON_QUERY(col, '$.path')`: Extracts nested JSON objects or arrays.
  * `OPENJSON(payload, '$.items')` with `CROSS APPLY`: Shreds a JSON array into relational rows.
  * `WITHOUT_ARRAY_WRAPPER`: Removes outer `[` `]` brackets when formatting JSON output.
  * **Indexing JSON:** Create a computed column using `JSON_VALUE(...) PERSISTED` so SQL Server materializes the value on disk and allows standard B-Tree indexing without re-parsing JSON on every scan.
* **Regular Expressions (SQL Server 2025 / Azure SQL):**
  * Functions: `REGEXP_LIKE`, `REGEXP_SUBSTR` (extract match), `REGEXP_INSTR` (match position), `REGEXP_SPLIT_TO_TABLE` (split string into rows).
  * **Data Type Trap:** Regex functions do **not** support `NVARCHAR(MAX)`—cast to `NVARCHAR(4000)` first.
  * **Patterns:** `^` (start), `$` (end), `\d` (digit), `\D` (non-digit), `^\d{10}$` (exact 10 digits), `\+.*@` (literal `+` up to `@`).
* **String Similarity & Dates:**
  * `EDIT_DISTANCE`: Minimum character edits to turn one string into another. `EDIT_DISTANCE_SIMILARITY`: Similarity score from `0` to `100`.
  * `DATEDIFF(datepart, start, end)`: Counts boundary crossings (`year`, `quarter`, `month`, `week`, `day`, `hour`, `minute`, `second`).
  * `DATETIMEOFFSET`: Stores date, time, and UTC time zone offset together.
* **Full-Text Search:**
  * `CONTAINSTABLE`: Exact/prefix keyword search; returns a `RANK` score (`0` to `1000`).
  * `FREETEXTTABLE`: Meaning-based search matching inflectional word forms and synonyms.

### 5. AI-Assisted Development & MCP
* **GitHub Copilot in SSMS / VS:** Runs strictly under the **developer's active database connection and login identity**—it has no elevated background service permissions.
* **Custom Instructions Precedence:** Personal instructions override repository instructions (`.github/copilot-instructions.md`). Repository instructions can be disabled in editor settings (`extensions` -> `github.copilot`). Path-specific `.instructions.md` files use `applyTo` globs; omitting `.instructions.md` prevents recognition.
* **MCP (Model Context Protocol):**
  * Configure repository-scoped MCP servers in `.mcp.json` (e.g., `api.githubcopilot.com/mcp` to authenticate via OAuth and access repo tools).
  * In Microsoft Fabric, an MCP endpoint binds a connection directly to a specific warehouse/database item.
  * Fabric Copilot requires two admin switches: **Copilot usage** (turns it on) and **Cross-geo processing** (if Azure OpenAI processes data outside your region).

---

## Domain 2: Secure, Optimize, & Deploy Solutions (35–40%)

### 1. Security Layers (Who Sees What & Where)
| Feature | What It Protects | Key Exam Rules |
| :--- | :--- | :--- |
| **Transparent Data Encryption (TDE)** | Data files, transaction logs, and backups **at rest on disk**. | Zero app changes; anyone with query access still sees plaintext rows. |
| **Dynamic Data Masking (DDM)** | Obfuscates column values in query output for non-privileged users. | Data is still stored in **plaintext** on disk; privileged users see real values. |
| **Row-Level Security (RLS)** | Filters which **rows** a user can access. | Uses an inline TVF (`1` or `0`) + Security Policy (`FILTER PREDICATE` for reads/updates/deletes; `BLOCK PREDICATE` for writes) referencing `USER_NAME()` or `SESSION_CONTEXT()`. **Evaluated before DDM.** |
| **Always Encrypted** | Protects sensitive columns in transit, at rest, and in memory—**even from DBAs**. | Keys sit outside SQL Server (e.g., Azure Key Vault / app server). App needs `Column Encryption Setting=Enabled` and must pass comparison values as **parameters**. <br>• **Deterministic:** Same ciphertext for same plaintext; supports `=`, `JOIN`, `GROUP BY`, `DISTINCT`.<br>• **Randomized:** Highest security; supports display only (no filtering/grouping). |

### 2. Identity, RBAC, Auditing & Networking
* **Azure RBAC vs. Database Access:**
  * RBAC follows `Who (Identity) + What (Role) + Where (Scope: Management Group -> Subscription -> Resource Group -> Resource)`. Inheritance flows downward.
  * **SQL DB Contributor:** Manages Azure infrastructure (create/delete/scale DBs) but **cannot** log in or read/write table data.
  * **Entra ID Auth:** Map contained DB users with `CREATE USER [name] FROM EXTERNAL PROVIDER` and assign roles (`db_datareader`, `db_datawriter`, `db_ddladmin`, or custom roles). `DENY` always overrides `GRANT`.
  * **Granular Permissions:** `GRANT SELECT ON SCHEMA::Sales TO [AnalystRole]`; `GRANT EXECUTE ON dbo.usp_GetOrders TO [AppRole]`; `GRANT VIEW SERVER PERFORMANCE STATE` (for support agents viewing DMVs).
* **Auditing & Compliance:**
  * Server-level (`ALTER SERVER AUDIT SPECIFICATION`) and database-level (`ALTER AUDIT SPECIFICATION`) track events like `BATCH_COMPLETED`, `LOGIN_CHANGE`, and `SCHEMA_OBJECT_ACCESS` to Log Analytics, Storage (`Retention = 0` means unlimited), or Event Hubs.
  * Azure SQL includes Microsoft Defender for SQL (SQL injection/anomaly threat detection), Data Classification (sensitivity labels), Vulnerability Assessments, and Azure Policy (GDPR/HIPAA/SOC2 compliance).
* **Firewall Rule (`0.0.0.0` to `0.0.0.0`):** Enables **"Allow Azure services and resources to access this server"** (required for services like Azure Container Apps hosting DAB to reach Azure SQL).

### 3. Azure Diagnostic Settings (Monitoring & Routing Telemetry)
An Azure **Diagnostic Setting** is a control-plane configuration on a source Azure resource (such as an Azure SQL Database) that routes **resource logs** and **platform metrics** to monitoring destinations. Resource logs are **not** collected by default until you create a diagnostic setting.

* **Direction & Limits:** Diagnostic settings always route **from a source resource to a destination** (`Log Analytics Workspace`, `Storage Account`, or `Event Hub`). A destination must already exist, a single setting allows at most one of each destination type, and each resource supports up to **5** diagnostic settings.
* **Cost Control:** Select only needed log categories, and avoid exporting `AllMetrics` to Log Analytics unless you need log queries on metric data (platform metrics are already available in Metrics Explorer without a diagnostic setting).
* **Configured via Azure Control Plane (not T-SQL):** Use Azure CLI, PowerShell, Bicep/ARM, or Azure Policy rather than T-SQL.

```bash
# Create a diagnostic setting on an Azure SQL Database sending logs and metrics to Log Analytics
az monitor diagnostic-settings create \
  --name "sqldb-diag-to-law" \
  --resource "/subscriptions/<sub-id>/resourceGroups/<rg-name>/providers/Microsoft.Sql/servers/<server-name>/databases/<db-name>" \
  --workspace "/subscriptions/<sub-id>/resourceGroups/<rg-name>/providers/Microsoft.OperationalInsights/workspaces/<law-name>" \
  --logs '[{"categoryGroup":"allLogs","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'

# Verify configured diagnostic settings on the resource
az monitor diagnostic-settings list \
  --resource "/subscriptions/<sub-id>/resourceGroups/<rg-name>/providers/Microsoft.Sql/servers/<server-name>/databases/<db-name>"
```

### 4. Concurrency, Deadlocks & Performance Troubleshooting
* **Isolation Levels:**
  * **Read Committed (Default):** Releases shared read locks immediately after reading each row (consistent only per statement).
  * **Read Committed Snapshot (RCSI):** Uses row versioning in `tempdb`—readers never block writers and writers never block readers across the database.
  * **Repeatable Read:** Holds read locks until the transaction ends (prevents updates/deletes on read rows, but allows new phantom inserts).
  * **Serializable:** Holds **range locks**, blocking even new inserts within the queried range.
  * **Snapshot:** Gives the entire transaction a consistent point-in-time copy of data without blocking writers.
* **Deadlocks (Error 1205):**
  * Caused by two sessions updating tables in opposite orders.
  * **Fix:** Access tables in the **exact same order** in every stored procedure, and keep transactions short and atomic (do not split commits). `DEADLOCK_PRIORITY` only chooses the victim; it does not prevent deadlocks.
* **Diagnostic DMVs & Tools:**
  * `sys.dm_exec_sessions`: All connected sessions and logins (`status = 'sleeping'` + `open_transaction_count = 1` = idle blocker holding an open transaction).
  * `sys.dm_exec_requests`: Active running requests, CPU time, logical reads, wait types (`LCK_M_X` = waiting for exclusive write lock; `LCK_M_S` = waiting for shared read lock), and `blocking_session_id`.
  * `sys.dm_exec_sql_text(sql_handle)` & `sys.dm_exec_input_buffer(session_id, NULL)`: Retrieve the actual SQL text/command via `OUTER APPLY`.
  * `sys.dm_exec_query_stats`: Cumulative CPU/IO stats for cached query plans.
  * `sys.dm_db_missing_index_details` / `sys.dm_db_wait_stats`: Aggregated missing index hints and server wait bottlenecks.
  * **Query Store:** Captures query text, plans, and runtime stats (`sys.query_store_runtime_stats_interval`, `avg_cpu_time`). Force a known-good plan with `EXEC sp_query_store_force_plan` or enable `FORCE_LAST_GOOD_PLAN` automatic tuning.
  * **Execution Plans & Integrity:** `SET SHOWPLAN_XML ON` returns estimated plans without running the query. `MAXDOP = 8` caps parallelism per query. `DBCC CHECKDB` verifies physical/logical database corruption.

### 5. Change Capture & Event-Driven Pipelines
| Mechanism | How It Works | Best For |
| :--- | :--- | :--- |
| **Triggers (`AFTER` / `INSTEAD OF`)** | Runs synchronously **inside** the write transaction (`DISABLE TRIGGER` turns off without dropping; DDL triggers fire on schema changes). | Immediate validation or blocking (`INSTEAD OF` replaces the original statement). **Avoid** calling external APIs inside triggers or `BEGIN TRANSACTION`—it holds locks and slows OLTP writes. |
| **Change Tracking (CT)** | Lightweight tracker recording **which** rows changed (`ALTER DATABASE ... SET CHANGE_TRACKING = ON`, then `ALTER TABLE ... ENABLE CHANGE_TRACKING`). | Incremental syncs (e.g., regenerating embeddings for changed rows) and **Azure Functions SQL Triggers** (configured via `Sql_Trigger_PollingIntervalMs` and `Sql_Trigger_MaxBatchSize`). |
| **Change Data Capture (CDC)** | Asynchronously reads transaction logs to capture **before/after** row values without blocking writes (`EXEC sys.sp_cdc_enable_db`, `@support_net_changes = 1`). Available on Azure SQL S3+. | Full audit history, ETL pipelines, and streaming incremental updates to external systems. |
| **Change Event Streaming (CES)** | Streams row changes directly to **Azure Event Hubs** in near real time (requires **Azure Event Hubs Data Sender** RBAC role). | Cloud-native event-driven architectures without polling. |

### 6. CI/CD (SDK-Style SQL Projects) & Data API Builder (DAB)
* **SDK-Style SQL Projects & `SqlPackage`:**
  * Compiled with `dotnet build` to produce a `.dacpac` and validate schema models at build time.
  * Reference system objects using `Microsoft.SqlServer.Dacpacs.Azure.Master` (Azure SQL) or `Microsoft.SqlServer.Dacpacs.Master` (SQL Server). Cross-database views use SQLCMD variables (`$(OtherDb)`).
  * Pre-deployment scripts can include other files using `:r .\script.sql`.
  * **GitHub Actions:** Trigger workflows with `on: pull_request:` or check branch with `if: github.ref == 'refs/heads/main'`. Create PRs via CLI with `gh pr create`.
  * **`SqlPackage.exe` Actions:**
    * `/Action:Extract` -> Generates a `.dacpac` from a live database.
    * `/Action:DriftReport` -> Detects manual schema changes made outside CI/CD.
    * `/Action:DeployReport` -> Previews planned changes before publishing.
    * `/Action:Publish` -> Incrementally updates target schema (use `/p:DoNotDropObjectTypes=Users` to preserve environment-specific users).
* **Data API Builder (DAB) & Fabric GraphQL:**
  * Initialize config: `dab init --database-type mssql --connection-string "..."`. Override settings per environment using `dab-config.<DAB_ENVIRONMENT>.json`.
  * **Endpoints:** REST (`https://<base>/api/<entity>`) and GraphQL (`operation` property maps stored procedures to `query` or `mutation`).
  * **Auth & Roles:** Built-in `anonymous` (no token; default for local `stdio` MCP) and `authenticated` (valid Entra ID token). Custom roles require the role claim in the JWT **and** the HTTP header `X-MS-API-ROLE: <RoleName>`.
  * **Permissions & Policies:** Tables support `read, create, update, delete`; stored procedures support `execute`. Use `fields.exclude` to hide columns from responses, and `policy.database` (e.g., `@item.SellerId eq @claims.userId`) to inject automatic `WHERE` filters (tables only).
  * **Telemetry & Caching:** Configure `runtime.telemetry.application-insights` for logs; use **L1+L2** cache levels when sharing cached responses across multiple container instances (`L1` alone is single-instance memory only).
  * **Fabric GraphQL Permissions:** Users need **Execute** (to run queries/mutations) plus **Read/Write** on the underlying warehouse/database; **View/Edit** permissions allow modifying the GraphQL API item itself.

---

## Domain 3: Implement AI Capabilities in Database Solutions (25–30%)

### 1. External Models & Authentication
* **Creating External Models:** `CREATE EXTERNAL MODEL` defines an embedding endpoint (currently accepts `MODEL_TYPE = EMBEDDINGS`).
  * Requires `ALTER ANY EXTERNAL MODEL` to create/modify and `GRANT EXECUTE ON EXTERNAL MODEL::[name] TO [user]` to run.
  * **Security Best Practice:** Use `WITH (IDENTITY = 'MANAGED IDENTITY', SECRET = '{"resource-id":"..."}')` (passing the canonical Azure resource ID) instead of hardcoding plaintext API keys.
  * **Local Inference (SQL Server 2025):** Supports local **ONNX Runtime** deployment pointing to a local disk model path for air-gapped or low-latency embedding generation.

### 2. Chunking, Vectors & Normalization
* **Chunking Text:** `AI_GENERATE_CHUNKS` splits long text into segments using `chunk_size` (exact character count per chunk) and overlap parameters.
* **Native `VECTOR` Data Type:**
  * Stores dense float arrays (`VECTOR(1536)`). Defaults to `float32` (**4 bytes per dimension**; e.g., 1,536 dims = ~6 KB, up to 64 KB max) unless `float16` is specified.
  * Check vector magnitude with `VECTOR_NORM(embedding, 'norm2')` (Euclidean L2 norm = `1.0` for normalized vectors).

### 3. Vector Search (ENN vs. ANN) & Evaluation Metrics
| Approach | T-SQL Function | Index Required? | Accuracy & Speed Trade-off |
| :--- | :--- | :--- | :--- |
| **Exact Nearest Neighbor (ENN / kNN)** | `VECTOR_DISTANCE('cosine', col, @vec)` (used in `SELECT`, `WHERE`, `ORDER BY`) | **No** | Compares every row (**100% exact**). Smaller value = more similar. Best for small tables or pre-filtered subsets. |
| **Approximate Nearest Neighbor (ANN)** | `VECTOR_SEARCH(TABLE = ..., COLUMN = ..., SIMILAR_TO = @vec, METRIC = 'cosine')` (used in `FROM` clause) | **Yes** (`CREATE VECTOR INDEX ... ON table(vector_col)`) | Uses DiskANN graph index for **very fast** search on large tables with slight recall trade-off. *(Note: `TOP_N` parameter is deprecated—use `SELECT TOP(n)` instead).* |

* **Search Evaluation Metrics:**
  * **Precision:** Percentage of returned results that are relevant.
  * **Mean Reciprocal Rank (MRR):** Measures how high the **first** relevant hit ranks (`1 / rank`).
* **Azure AI Search Semantic Ranker (Related Pattern):** Requires both `queryType = semantic` and a `semanticConfiguration` targeting the index. Returns **extractive** captions and **extractive** answers (verbatim passages pulled from top documents, not newly generated text).

### 4. Hybrid Search with Reciprocal Rank Fusion (RRF)
Hybrid search combines **lexical/keyword search** (Full-Text Search via `FREETEXTTABLE` or `CONTAINSTABLE`, which uses BM25 ranking) with **semantic vector search** (`VECTOR_SEARCH` or `VECTOR_DISTANCE`). **Reciprocal Rank Fusion (RRF)** merges both ranked lists by **rank position** rather than raw scores, using the formula:

$$\text{RRF Score} = \sum \frac{1}{k + \text{rank}}$$

where $k$ is a smoothing constant (commonly `60`).

* **Why RRF instead of adding raw scores?** Full-text `RANK` is higher-is-better (`0`–`1000`), whereas vector distance is lower-is-better—adding raw numbers directly mixes incompatible scales and directions.
* **Use `FULL OUTER JOIN`:** Keeps items that rank well in *only* keyword search or *only* vector search, treating missing rank contributions as `0`.
* **Apply filters inside each branch:** Put domain filters (such as category, tenant, or active status) in each branch before ranking so both lists score eligible rows.

```sql
DECLARE @query_text NVARCHAR(400) = N'waterproof trail running shoes';
DECLARE @query_vec VECTOR(1536) = AI_GENERATE_EMBEDDINGS(@query_text USE MODEL MyEmbeddingModel);

WITH KeywordRanked AS (
    SELECT
        ft.[KEY] AS ProductId,
        ROW_NUMBER() OVER (ORDER BY ft.[RANK] DESC) AS kw_rank
    FROM FREETEXTTABLE(dbo.Products, Description, @query_text) AS ft
    INNER JOIN dbo.Products AS p ON p.ProductId = ft.[KEY]
    WHERE p.IsActive = 1
),
VectorRanked AS (
    SELECT
        v.ProductId,
        ROW_NUMBER() OVER (ORDER BY v.distance ASC) AS vec_rank
    FROM (
        SELECT TOP (50) WITH APPROXIMATE
            p.ProductId,
            r.distance
        FROM VECTOR_SEARCH(
            TABLE = dbo.Products AS p,
            COLUMN = Embedding,
            SIMILAR_TO = @query_vec,
            METRIC = 'cosine'
        ) AS r
        WHERE p.IsActive = 1
        ORDER BY r.distance ASC
    ) AS v
)
SELECT TOP (10)
    COALESCE(k.ProductId, v.ProductId) AS ProductId,
    p.ProductName,
    COALESCE(1.0 / (60 + k.kw_rank), 0.0) + COALESCE(1.0 / (60 + v.vec_rank), 0.0) AS rrf_score
FROM KeywordRanked AS k
FULL OUTER JOIN VectorRanked AS v
    ON k.ProductId = v.ProductId
INNER JOIN dbo.Products AS p
    ON p.ProductId = COALESCE(k.ProductId, v.ProductId)
ORDER BY rrf_score DESC;
```

### 5. Database-Driven RAG with `sp_invoke_external_rest_endpoint`
`sp_invoke_external_rest_endpoint` lets T-SQL call external HTTPS REST APIs directly—such as an Azure OpenAI chat completion endpoint to generate a grounded RAG answer from retrieved rows. It is enabled by default in Azure SQL Database and SQL database in Fabric, while SQL Server 2025 / Azure SQL Managed Instance requires enabling `external rest endpoint enabled` via `sp_configure`.

* **Never run inside an open transaction (`BEGIN TRANSACTION`):** Holding locks or open transactions while waiting on an external network call blocks concurrency and can exhaust connection/worker resources.
* **Authentication (`@credential`):** Reference a `DATABASE SCOPED CREDENTIAL` (often using `IDENTITY = 'Managed Identity'` or `'HTTPEndpointHeaders'`) rather than hardcoding API keys in SQL code.
* **Important Parameters:** `@url` (`NVARCHAR(4000)`), `@method` (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`; default `POST`), `@payload` (`NVARCHAR(MAX)`), `@headers`, `@timeout` (`1` to `230` seconds; default `30`), `@retry_count` (`0` to `10`; default `0`), and `@response OUTPUT` (`NVARCHAR(MAX)`).

```sql
-- 1. Create a database-scoped credential (example using Managed Identity)
CREATE DATABASE SCOPED CREDENTIAL [https://my-openai.openai.azure.com]
    WITH IDENTITY = 'Managed Identity';
GO

-- 2. Call outside any explicit transaction for a RAG prompt
DECLARE @url NVARCHAR(4000) = N'https://my-openai.openai.azure.com/openai/deployments/gpt-4o/chat/completions?api-version=2024-06-01';
DECLARE @payload NVARCHAR(MAX) = JSON_OBJECT(
    'messages': JSON_ARRAY(
        JSON_OBJECT('role': 'system', 'content': 'Answer using only the provided context.'),
        JSON_OBJECT('role': 'user', 'content': 'Context: DiskANN provides approximate nearest neighbor search. Question: What does VECTOR_SEARCH use?')
    ),
    'temperature': 0.2
);
DECLARE @response NVARCHAR(MAX);
DECLARE @return_code INT;

EXEC @return_code = sys.sp_invoke_external_rest_endpoint
    @url = @url,
    @method = N'POST',
    @payload = @payload,
    @credential = [https://my-openai.openai.azure.com],
    @timeout = 60,
    @retry_count = 2,
    @response = @response OUTPUT;

-- 3. Parse HTTP status and model reply from JSON response
SELECT
    @return_code AS proc_return_code,
    JSON_VALUE(@response, '$.result.choices[0].message.content') AS rag_answer;
```
A schema is a logical container used to organize database objects, such as:

Tables
Views
Stored procedures
Functions

Think of a schema like a folder inside your database.
SQL Server already provides a common default schema called dbo.

Without our custom schema, we might create:

dbo.Documents
dbo.DocumentChunks
dbo.Vendors
dbo.PurchaseOrders
dbo.Products

Everything would be grouped under dbo.

That's valid SQL, but it becomes harder to organize a large ERP application.

With separate schemas:

ai.Documents
ai.DocumentChunks
 
procurement.Vendors
procurement.PurchaseOrders
 
inventory.Products
