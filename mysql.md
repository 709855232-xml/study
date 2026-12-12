# MySQL 面试复习资料

> 面向 Java 后端面试，按出现频率排序。每个知识点按「一句话结论 → 原理展开 → 常见追问」组织，例子尽量贴近电商下单/结算场景。
>
> 重点优先级：索引 > 事务与锁 > 日志 > SQL 优化 > 架构高可用 > 基础 > 手写 SQL

---

## 目录

1. [索引（最高频）](#一索引最高频)
2. [事务与锁（高频）](#二事务与锁高频)
3. [日志体系（高频）](#三日志体系高频)
4. [SQL 优化与执行计划（高频）](#四sql-优化与执行计划高频)
5. [架构与高可用（中高频）](#五架构与高可用中高频)
6. [基础必会](#六基础必会)
7. [手写 SQL 常见题型](#七手写-sql-常见题型)
8. [高频追问链速查（含简答）](#八高频追问链速查含简答)

---

## 一、索引（最高频）

### 1.1 为什么用 B+ 树

**一句话结论**：B+ 树矮胖（3~4 层可存千万级数据）、非叶子节点只存键不存数据、叶子节点用双向链表串联，磁盘 IO 少且天然支持范围查询，最匹配数据库"按页读磁盘"的存储模型。

**原理展开**：

- InnoDB 以**页（16KB）**为磁盘读写的最小单位。索引树每个节点就是一页，一次 IO 读一页。
- 非叶子节点只存 `键 + 页指针`，假设 bigint 主键 8B + 指针 6B = 14B，一页能放约 1170 个键；叶子节点存整行数据，假设一行 1KB，一页放 16 行。
- **3 层 B+ 树容量 ≈ 1170 × 1170 × 16 ≈ 2000 万行**。查一行只需 3 次页 IO，且根节点常驻内存（Buffer Pool），实际往往只有 1~2 次磁盘 IO。

**对比其他结构（必会）**：

| 结构 | 为什么不用 |
|---|---|
| 哈希表 | 等值查询 O(1) 很快，但**不支持范围查询和排序**（Memory 引擎/自适应哈希内部在用） |
| 二叉树/红黑树 | 每个节点只有两个分叉，树太高，千万数据要 20+ 层，每层一次磁盘 IO |
| B 树 | 非叶子节点也存数据，导致单页能放的键变少、树变高；范围查询要来回回溯，不如 B+ 树叶子链表顺序扫 |
| 跳表 | 写友好（LSM 系如 RocksDB 在用），但纯内存结构对磁盘页不友好，层数期望更高 |

**常见追问**：
- *一页 16KB 能改吗？* 能，`innodb_page_size`，但一般不动。
- *B+ 树和 B 树区别再说一遍？* ①数据全在叶子 ②叶子有双向链表 ③非叶子只存键 → 更矮、范围查询更快、查询性能稳定（每次都走到叶子）。

### 1.2 聚簇索引 vs 二级索引、回表、覆盖索引

**一句话结论**：InnoDB 主键索引的叶子节点存**整行数据**（聚簇索引），二级索引叶子节点存**索引列 + 主键值**；用二级索引查非索引列需要拿主键再查一次主键索引，这就是**回表**；如果查询的列全部包含在索引里就不用回表，这就是**覆盖索引**。

**原理展开**：

```sql
CREATE TABLE orders (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  order_no VARCHAR(32) NOT NULL,
  user_id BIGINT NOT NULL,
  status TINYINT NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  create_time DATETIME NOT NULL,
  UNIQUE KEY uk_order_no (order_no),
  KEY idx_user_status (user_id, status)
) ENGINE=InnoDB;
```

- `SELECT * FROM orders WHERE order_no = 'X'`：走 uk_order_no 找到主键 id → 回表到聚簇索引取整行。**两次树查找**。
- `SELECT id, order_no FROM orders WHERE order_no = 'X'`：二级索引叶子上就有 id 和 order_no，**覆盖索引，不回表**，explain 的 Extra 显示 `Using index`。
- `SELECT status FROM orders WHERE user_id = 100`：idx_user_status 包含 user_id、status、id，覆盖索引。

**为什么二级索引存主键值而不是行指针（物理地址）？**
行会因页分裂、更新变长而移动物理位置，存主键值则只需维护聚簇索引一处，二级索引不用跟着改。

**常见追问**：
- *没有主键怎么办？* InnoDB 依次找：第一个非空唯一索引 → 都没有则内部生成隐藏的 6 字节 row_id 作聚簇索引。
- *为什么推荐自增主键？* 自增插入总是追加到最右叶子页，避免**页分裂**和碎片；UUID/雪花 ID 无序（雪花趋势递增可以用），随机主键会导致频繁页分裂、写放大、Buffer Pool 命中率下降。
- *回表一定慢吗？* 回表是随机 IO，返回行数多时优化器可能直接放弃索引走全表扫描（顺序 IO），这就是"区分度低不建索引"的原因。

### 1.3 联合索引与最左前缀原则

**一句话结论**：联合索引 `(a, b, c)` 按 a → b → c 依次排序，只有从最左列开始连续匹配才能用上索引；**范围查询会中断后续列的使用**（但 MySQL 5.6+ 有索引下推兜底）。

**原理展开**：

索引 `(user_id, status, create_time)` 的排序规则：先按 user_id 排，user_id 相同再按 status 排，再相同才按 create_time 排。所以：

| 查询条件 | 能否走索引 | 说明 |
|---|---|---|
| `user_id = 1` | ✅ 用到 user_id | |
| `user_id = 1 AND status = 2` | ✅ 用到两列 | |
| `user_id = 1 AND status = 2 AND create_time > '...'` | ✅ 三列全用 | 范围列自己是最后一个，没问题 |
| `user_id = 1 AND create_time > '...'` | ⚠️ 只用到 user_id 定位 | status 断了，create_time 在索引内无序；但 ICP 可在索引层过滤 create_time |
| `status = 2` | ❌（除非覆盖索引全扫） | 缺最左列 |
| `user_id > 1 AND status = 2` | ⚠️ 只用 user_id 范围 | 范围后的 status 无法精确定位，靠 ICP 过滤 |
| `status = 2 AND user_id = 1` | ✅ | **where 里写的顺序无所谓**，优化器会重排，看的是列有没有连续匹配 |

**索引下推（ICP，Index Condition Pushdown，5.6+）**：
`WHERE user_id > 1 AND status = 2`，虽然 status 不能用于定位，但 status 就在索引里，**在遍历索引时就地过滤**，不满足的直接跳过、不回表。Extra 显示 `Using index condition`。没有 ICP 时每条索引记录都要回表后由 Server 层过滤。

**常见追问**：
- *like 'abc%' 能走索引吗？* 能，前缀匹配相当于范围查询；`like '%abc'` 不能（无法定位起点），除非覆盖索引做全索引扫描。
- *联合索引怎么设计列顺序？* ①等值查询列在前、范围列在后 ②区分度高的在前 ③尽量让高频查询被覆盖 ④`(a,b)` 存在时通常不需要再单建 `(a)`。

### 1.4 索引失效场景（必背）

以 `KEY idx_user_status (user_id, status)`、`KEY idx_create_time (create_time)` 为例：

1. **对索引列做函数或运算**
   ```sql
   WHERE DATE(create_time) = '2026-12-07'   -- 失效
   WHERE create_time >= '2026-12-07 00:00:00'
     AND create_time <  '2026-12-08 00:00:00'  -- 改写，走索引
   WHERE id + 1 = 100                        -- 失效，改 id = 99
   ```
   （MySQL 8.0.13+ 支持函数索引，可补救但面试按经典口径答）

2. **隐式类型转换**
   ```sql
   -- order_no 是 varchar
   WHERE order_no = 20261207001   -- 失效！字符串列 = 数字，MySQL 把列转数字，相当于对列做函数
   WHERE order_no = '20261207001' -- 走索引
   -- 反过来：user_id 是 bigint，WHERE user_id = '100' 能走索引（转换发生在常量侧）
   ```
   规则：**字符串列和数字比较 → 索引失效；数字列和字符串比较 → 不失效**。

3. **隐式字符集/排序规则转换**：join 两表关联列字符集不一致（utf8 vs utf8mb4），被驱动表的索引失效。

4. **前导模糊**：`LIKE '%keyword'`、`LIKE '%keyword%'` 无法定位。

5. **OR 两侧有无索引列**：`WHERE user_id = 1 OR remark = 'x'`（remark 无索引）→ 全表扫描。两侧都有索引可能走 index_merge。

6. **联合索引不满足最左前缀**（见 1.3）。

7. **优化器主动放弃**：预估回表行数占比过高（经验值 20%~30% 以上）、统计信息不准时，直接全表扫描更快。`!=`、`NOT IN`、`IS NOT NULL` 常被归为"失效"，本质多是这一条——**不是语法上不能用，而是代价上不划算**。

**追问：怎么强制走索引？** `FORCE INDEX(idx_name)`，但优先修统计信息（`ANALYZE TABLE`）或改写 SQL，强制索引是最后手段。

### 1.5 其他索引考点

- **前缀索引**：`KEY idx_email (email(12))`，省空间，但**无法覆盖索引、无法用于 order by/group by**。用区分度选长度：`SELECT COUNT(DISTINCT LEFT(email,12))/COUNT(*) FROM users`，越接近 1 越好。
- **唯一索引 vs 普通索引怎么选？** 查询性能几乎无差（唯一索引找到第一条就停，普通索引多读一条判断，都在同一页内）；**写性能普通索引更好**——普通索引更新可以用 change buffer（页不在内存时先缓存变更，避免随机读），唯一索引必须读页校验唯一性，用不了 change buffer。写多读少的日志类表倾向普通索引。
- **change buffer** 只用于**非唯一二级索引**的写操作，合并时机：下次读该页、后台线程、正常 shutdown。
- **索引设计原则**：区分度高；频繁更新的列少建；where/order by/group by/join 列优先；单表索引数量控制在 5 个左右（每个索引都是一棵独立的树，占空间、拖慢写入）；长字符串考虑前缀索引或哈希列。
- **自增 ID 用完了/删除后重启**：bigint 基本用不完；InnoDB 8.0 自增值持久化到 redo log，重启不会回退（5.7 及以前重启后取 max(id)+1，可能复用已删除的 id，经典坑）。

---

## 二、事务与锁（高频）

### 2.1 ACID 及实现原理（必背）

**一句话结论**：原子性靠 **undo log**，持久性靠 **redo log**，隔离性靠 **锁 + MVCC**，一致性是最终目的（由前三者 + 业务约束共同保证）。

| 特性 | 含义 | 实现 |
|---|---|---|
| 原子性 Atomicity | 要么全成功要么全回滚 | undo log 记录反向操作，回滚时逆序执行 |
| 一致性 Consistency | 数据从一个合法状态到另一个合法状态 | 目的，由 AID + 约束 + 业务代码保证 |
| 隔离性 Isolation | 并发事务互不干扰 | 写-写靠锁，写-读靠 MVCC |
| 持久性 Durability | 提交后宕机不丢 | redo log（WAL：先写日志再刷脏页） |

**追问：为什么持久性不直接刷数据页？** 数据页是随机写且一页 16KB 可能只改几字节；redo log 是顺序追加写，快得多。这就是 WAL（Write-Ahead Logging）。

### 2.2 隔离级别与并发问题（必背）

| 隔离级别 | 脏读 | 不可重复读 | 幻读 |
|---|---|---|---|
| 读未提交 READ UNCOMMITTED | ✅有 | ✅有 | ✅有 |
| 读已提交 READ COMMITTED（Oracle/PG 默认） | ❌ | ✅有 | ✅有 |
| 可重复读 REPEATABLE READ（**InnoDB 默认**） | ❌ | ❌ | 基本解决（见下） |
| 串行化 SERIALIZABLE | ❌ | ❌ | ❌（读加共享锁，并发最差） |

- **脏读**：读到别的事务未提交的数据。
- **不可重复读**：同一事务内两次读**同一行**，值变了（别人 update 并提交）。
- **幻读**：同一事务内两次**范围查询**，行数变了（别人 insert 并提交）。强调"多出来的行"。

**RR 如何解决幻读（高频追问）**：
- **快照读**（普通 select）：MVCC，事务内一直用第一次读生成的 ReadView，看不到新插入的行 → 无幻读。
- **当前读**（`select ... for update / lock in share mode`、update、delete）：**临键锁（Next-Key Lock = 行锁 + 间隙锁）**锁住范围及间隙，阻止其他事务在范围内插入 → 无幻读。
- **RR 没有完全解决幻读**，两个经典反例：
  1. 快照读之后，别的事务插入并提交，本事务再 `update` 那个范围（当前读会看到新行并更新它），之后再快照读——被自己更新过的行版本变了、对本事务可见，"幻影"出现。
  2. 事务 A 快照读没看到行，事务 B 插入提交，A 再 insert 同一主键 → 报主键冲突，"明明没有却插不进去"。

**追问：为什么很多互联网公司把隔离级别改成 RC？**
①RR 的间隙锁锁范围大，并发下死锁概率高；②RC 只有行锁、语句结束就释放不满足条件的锁，并发更好；③binlog 用 row 格式后 RC 也不会主从不一致（历史上 statement 格式 + RC 会乱序，这是 RR 成为默认的历史原因）。

### 2.3 MVCC（必背，追问重灾区)

**一句话结论**：MVCC = **隐藏列 + undo log 版本链 + ReadView**，让"读不加锁、读写不冲突"，快照读通过 ReadView 的可见性规则沿版本链找到自己该看的版本。

**三个隐藏列**：
- `trx_id`：最近修改该行的事务 ID
- `roll_pointer`：指向 undo log 中的上一个版本 → 串成**版本链**
- `row_id`：无主键时的隐藏主键（与 MVCC 无关）

**ReadView 四要素**：
- `m_ids`：生成 ReadView 时**活跃（未提交）**事务 ID 集合
- `min_trx_id`：m_ids 中最小值
- `max_trx_id`：下一个将分配的事务 ID（当前最大 + 1）
- `creator_trx_id`：创建该 ReadView 的事务自己的 ID

**可见性判断**（拿版本链上某版本的 trx_id 比较，从最新版本开始）：
1. `trx_id == creator_trx_id` → 自己改的，可见
2. `trx_id < min_trx_id` → 生成 ReadView 前已提交，可见
3. `trx_id >= max_trx_id` → 生成 ReadView 后才开启的事务，不可见
4. `min <= trx_id < max`：在 m_ids 中 → 当时还没提交，不可见；不在 → 已提交，可见
5. 不可见就沿 roll_pointer 找上一版本重复判断，直到找到可见版本或链尾（则该行对本事务不可见）

**RC 与 RR 的唯一区别**：
- **RC：每条 select 都生成新 ReadView** → 能看到两次读之间别人提交的数据 → 不可重复读。
- **RR：只在事务内第一次 select 时生成 ReadView，之后复用** → 整个事务看到同一快照 → 可重复读。

**追问**：
- *update 是当前读还是快照读？* 当前读。update 必须基于最新已提交版本改，否则会覆盖别人的修改（丢失更新）。`UPDATE t SET stock = stock - 1` 这种原子写法在当前读基础上加行锁，天然防超卖。
- *begin 之后立刻生成 ReadView 吗？* 不是，**第一次快照读**才生成。想立刻拍快照用 `START TRANSACTION WITH CONSISTENT SNAPSHOT`。
- *undo log 什么时候删？* 没有事务再需要该版本时由 purge 线程清理。**长事务导致版本链堆积、undo 膨胀**——这是"为什么要避免长事务"的核心答案之一。

### 2.4 锁体系与临键锁（详细版）

**全局框架（按粒度）**：

```
全局锁：FTWRL 全库只读，逻辑备份用
        （InnoDB 用 mysqldump --single-transaction 靠 MVCC 拿一致性快照，不用全局锁）
表级锁：表锁、MDL 元数据锁、意向锁 IS/IX、AUTO-INC 锁
行级锁：InnoDB 特有，加在索引上 ← 面试重点全在这
```

MDL 高频事故题：DML 加 MDL 读锁、DDL 加 MDL 写锁，**大表 DDL 会被长事务的 MDL 读锁卡住，并堵死后续所有查询**（写锁排队时后面的读锁也进不来）。

**行锁三种形态**：

| 锁 | 锁的是什么 | 作用 |
|---|---|---|
| Record Lock 记录锁 | 索引上的**一条记录** | 不许别人改/删这行 |
| Gap Lock 间隙锁 | 两条记录之间的**空隙**（开区间） | 不许别人往空隙里**插入** |
| **Next-Key Lock 临键锁** | **记录 + 它前面的间隙**（左开右闭） | 上面两个的合体 |

#### 临键锁是什么（带数值例子）

**一句话：临键锁 = 间隙锁 + 记录锁，锁住"(前一条记录, 当前记录]"这个左开右闭区间，是 RR 级别下当前读的默认加锁单位。**

假设订单表主键有这些值：

```
id:  5,  10,  15,  20

索引上天然存在的间隙（开区间）：
(-∞,5)  (5,10)  (10,15)  (15,20)  (20,+∞)

临键锁区间（左开右闭）：
(-∞,5]  (5,10]  (10,15]  (15,20]  (20,+∞)
```

RR 级别下执行（id 为**普通索引**）：

```sql
SELECT * FROM orders WHERE id = 10 FOR UPDATE;
```

加临键锁 `(5,10]`，效果：
- id=10 这行不能改、不能删（记录锁部分）
- id=6、7、8、9 插不进来（间隙锁部分）
- id=5 本身可以改（开区间不含 5），id=11 不归这把锁管

若 id 是**主键/唯一索引**且记录存在 → 临键锁**退化为记录锁**，只锁 id=10 一行：唯一索引等值命中后不可能再插入重复值，没必要锁间隙。

#### 为什么要发明间隙锁？——为了幻读

只有记录锁不够，看这个场景（RR）：

```sql
-- 事务 A
SELECT * FROM orders WHERE id BETWEEN 10 AND 20 FOR UPDATE;
-- 查到 10、15、20 三行，锁住这三行

-- 事务 B
INSERT INTO orders(id) VALUES(12);   -- 若只有记录锁，12 没被锁，插入成功！

-- 事务 A 再查 → 变成 4 行 → 幻读
```

记录锁只能锁"已存在的行"，锁不住"还不存在的行"，所以把**行与行之间的空隙也锁住**，让范围内插不进新行——这就是间隙锁/临键锁的存在意义。

**两个关键性质（必背）**：
1. **间隙锁只在 RR 级别存在**。RC 没有间隙锁 → RC 防不了幻读，但并发更好、死锁更少（很多公司用 RC 的原因）。
2. **间隙锁之间互相兼容**！两个事务可以同时持有同一间隙的间隙锁——诉求一致（都不许插入），不冲突。真正冲突的是"间隙锁 vs 插入意向锁"。这个性质是经典死锁的根源（见 2.5）。

#### 加锁规则（RR，五条）

**规则 1：唯一索引等值查询，记录存在 → 退化为记录锁**
```sql
-- id 是主键
WHERE id = 10 FOR UPDATE;   -- 只锁 id=10 一行
```

**规则 2：唯一索引等值查询，记录不存在 → 退化为间隙锁**
```sql
WHERE id = 12 FOR UPDATE;   -- 12 不存在，锁间隙 (10,15)
-- 别人插 11、12、13、14 都会被堵
```

**规则 3：非唯一索引等值查询 → 临键锁 + 向右多锁一个间隙**
```sql
-- user_id 是普通索引，有值 5, 10, 10, 15
WHERE user_id = 10 FOR UPDATE;
-- 锁 (5,10] 和 (10,15)：普通索引可能有重复值，
-- 必须向右遍历到第一个不等于 10 的值（15）才能确认没有更多 10，
-- 最后那个临键锁 (10,15] 退化为间隙锁 (10,15)
```

**规则 4：范围查询 → 覆盖到的临键锁不简化**
```sql
WHERE id >= 10 AND id < 15 FOR UPDATE;
-- 锁 (5,10] 和 (10,15]；范围查询中即使命中 id=10，(5,10] 也不退化
```

**规则 5：没走索引 → 灾难**
```sql
UPDATE orders SET status = 2 WHERE remark = 'x';  -- remark 无索引
-- 全表扫描，扫到哪锁到哪：所有行 + 所有间隙 ≈ 锁全表
-- （Server 层过滤后会提前释放不匹配行的记录锁，但 RR 下间隙锁不释放）
-- 所以 update/delete 的条件必须走索引！
```

**通用记法**：加锁基本单位是临键锁（左开右闭），只在"唯一索引等值"这种确定不需要防插入的场景才退化。

#### 锁的模式（S/X）与意向锁

范围（记录/间隙/临键）之外还有**模式**维度，两者组合（如"间隙上的 S 锁"）：

- **S 共享锁**：`SELECT ... FOR SHARE`（5.7 写 `LOCK IN SHARE MODE`），S 与 S 兼容
- **X 排他锁**：`SELECT ... FOR UPDATE`、update、delete，与任何锁互斥
- **普通 select 不加任何锁**——走 MVCC 快照读，"读写不阻塞"的关键

**意向锁 IS/IX**（表级标记）："表里有行加了 S/X 锁"。别人想加**表锁**时看一眼意向锁即可，不用逐行检查。意向锁之间不互斥，只和表级 S/X 冲突。

**插入意向锁**：insert 前在目标间隙加的特殊锁，表明"我要往这个间隙插"。它与**其他事务持有的间隙锁冲突**（防插入的实现）；两个插入意向锁之间只要插入位置不同就不冲突。

#### 乐观锁 vs 悲观锁（业务层，电商必问）

```sql
-- 悲观锁：下单扣库存
SELECT stock FROM sku WHERE id = 1 FOR UPDATE;
UPDATE sku SET stock = stock - 1 WHERE id = 1;

-- 乐观锁：版本号 / CAS 条件
UPDATE sku SET stock = stock - 1, version = version + 1
WHERE id = 1 AND version = #{oldVersion};
-- 或防超卖写法（无需 version）：
UPDATE sku SET stock = stock - 1 WHERE id = 1 AND stock >= 1;
-- 影响行数为 0 则重试或失败
```
高并发热点行悲观锁排队严重，实践常配合 Redis 预扣 + DB 最终扣减。

### 2.5 死锁

**产生**：两个事务互相持有对方要的锁。最直观：事务 A 先锁行 1 再锁行 2，事务 B 反序。

**经典间隙锁死锁（"先查后插"防重逻辑，必背时间线）**：

```sql
-- 表里没有 order_no = 'X'
-- 事务 A                                -- 事务 B
SELECT ... WHERE order_no='X' FOR UPDATE;
-- 拿到间隙锁 (a,b)
                                         SELECT ... WHERE order_no='X' FOR UPDATE;
                                         -- 也拿到间隙锁 (a,b) —— 间隙锁兼容，成功！
INSERT INTO ... order_no='X';
-- 插入意向锁，等 B 的间隙锁释放...
                                         INSERT INTO ... order_no='X';
                                         -- 插入意向锁，等 A 的间隙锁释放...
-- A 等 B，B 等 A → 死锁，InnoDB 检测后回滚一个
```

**解法**：不要"先查后插"，直接 insert 靠唯一索引兜底、捕获重复键异常；或 `INSERT ... ON DUPLICATE KEY UPDATE`。

**InnoDB 处理**：
- 死锁检测 `innodb_deadlock_detect=ON`（默认）：发现环立即回滚**代价小**（undo 量少）的事务，另一个继续。
- 锁等待超时 `innodb_lock_wait_timeout`（默认 50s）兜底。
- 热点行高并发下死锁检测本身 O(n²) 耗 CPU，可关检测靠超时，或业务侧排队/合并扣减。

**排查**：`SHOW ENGINE INNODB STATUS` 的 LATEST DETECTED DEADLOCK 段；`information_schema.innodb_trx / data_locks / data_lock_waits`（8.0）。

**预防**：固定加锁顺序；事务尽量短小；走索引避免锁升级成扫全表；降低隔离级别到 RC 减少间隙锁。

**面试一句话总结**：
> InnoDB 行锁加在索引上，三种形态：记录锁锁行、间隙锁锁空隙防插入、临键锁是合体（左开右闭），为 RR 下当前读的默认加锁单位。间隙锁为解决幻读而生——记录锁锁不住"不存在的行"。唯一索引等值命中退化为记录锁，查不到退化为间隙锁。RC 无间隙锁，并发好但防不了幻读。普通 select 走 MVCC 不加锁，for update/update/delete 是当前读才加锁。

---

## 三、日志体系（高频）

### 3.1 三大日志对比（必背）

| | redo log | undo log | binlog |
|---|---|---|---|
| 层级 | InnoDB 引擎层 | InnoDB 引擎层 | **Server 层**，所有引擎共有 |
| 内容 | 物理日志：某页某偏移做了什么修改 | 逻辑日志：反向操作（insert→delete） | 逻辑日志：statement / row / mixed |
| 作用 | **crash-safe 持久性** | **回滚 + MVCC** | **主从复制 + 归档恢复** |
| 写法 | 循环写，固定大小文件组，写满覆盖 | 随事务生成，purge 清理 | 追加写，写满切下一个文件 |

**追问：有了 binlog 为什么还要 redo log？**
①binlog 是逻辑日志，**没有 crash-safe 能力**——它不知道哪些修改已刷到数据页，恢复时无法判断从哪重放；redo log 记录物理页变更 + checkpoint 机制，崩溃后能精确恢复未落盘的页。②redo log 是 InnoDB 特有，binlog 是 Server 层的归档，职责不同，历史原因（InnoDB 是插件引擎）也是答案的一部分。

### 3.2 redo log 与 WAL

- 修改先写 redo log（顺序 IO），数据页改在 Buffer Pool 里成为**脏页**，后台异步刷盘。
- redo log 文件组循环写，`write pos` 追赶 `checkpoint`；追上说明必须推进 checkpoint（刷一批脏页）才能继续写——此时表现为**更新抖动**。
- **刷盘策略 `innodb_flush_log_at_trx_commit`**：
  - `1`（默认）：每次提交 fsync 到磁盘，**不丢数据**，最慢
  - `0`：提交只写内存，后台每秒刷，崩溃丢 1 秒
  - `2`：提交写到 OS page cache，每秒 fsync，MySQL 进程崩溃不丢、**机器断电丢 1 秒**
- **双 1 配置**：`innodb_flush_log_at_trx_commit=1` + `sync_binlog=1`，金融/订单场景标配。

### 3.3 binlog 三种格式

| 格式 | 内容 | 优缺点 |
|---|---|---|
| statement | 原始 SQL | 日志小；`now()`、`limit` 无 order by 等**主从可能不一致** |
| **row（默认，推荐）** | 每行变更前后的值 | 绝对一致；日志大（批量 update 百万行就记百万条） |
| mixed | 自动切换 | 折中 |

追问：*row 格式下删全表日志多大？* 每行一条 delete 事件。可用 `binlog_row_image=minimal` 减小（只记主键+变更列），但影响某些数据订阅工具（canal 等需要 full）。

### 3.4 两阶段提交（必背）

**一句话结论**：为保证 redo log 与 binlog 逻辑一致，提交时 redo log 先写 **prepare**，再写 binlog，最后 redo log 置 **commit**。

```
1. 执行器改数据，引擎写 redo log，状态 = prepare
2. 执行器写 binlog 并 fsync（sync_binlog=1 时）
3. 引擎把 redo log 标记为 commit
```

**崩溃恢复规则**：
- redo 是 commit → 直接恢复
- redo 是 prepare：
  - binlog **完整**（有结束标记/XID event）→ 提交事务
  - binlog 不完整 → 回滚事务

**为什么必须两阶段（反证法，面试标准答法）**：
- 先写 redo 后写 binlog，中间崩溃：主库靠 redo 恢复了这条更新，**从库/备份靠 binlog 却没有** → 主从不一致。
- 先写 binlog 后写 redo，中间崩溃：主库没有这条更新，从库重放 binlog 却多了 → 同样不一致。
- 两阶段以 **binlog 写成功与否**作为事务持久化的判定标准，两边对齐。

**追问**：*binlog 怎么判断完整？* statement 格式看 COMMIT 标记，row 格式看 XID event。*组提交了解吗？* binlog group commit 把多个事务的 fsync 合并，`binlog_group_commit_sync_delay` 故意等一小会攒批，提升高并发吞吐。

### 3.5 一条 update 的完整流程（串讲题）

```
连接器（鉴权）→ 分析器（词法语法）→ 优化器（选索引）→ 执行器
→ 读目标页（Buffer Pool 没有则从磁盘读）
→ 写 undo log → 改内存页（脏页）→ 写 redo log(prepare)
→ 写 binlog → redo log(commit) → 返回客户端
→ 后台择机刷脏页
```
（8.0 已移除查询缓存——命中率太低，表一更新全失效，面试提一句是加分项）

**脏页什么时候刷**：redo 写满推进 checkpoint、Buffer Pool 不足淘汰脏页、MySQL 空闲时、正常关闭时。

---

## 四、SQL 优化与执行计划（高频）

### 4.1 explain 关键字段（必背）

**type（访问类型），从好到差**：
```
system > const > eq_ref > ref > range > index > ALL
```
- `const`：主键/唯一索引等值，最多一行
- `eq_ref`：join 时被驱动表用主键/唯一索引等值匹配
- `ref`：普通索引等值
- `range`：索引范围（between、>、in）
- `index`：全索引扫描（遍历整棵二级索引树，常见于覆盖索引但无 where）
- `ALL`：全表扫描
- **底线：OLTP 核心查询至少 range，争取 ref**。

**其他字段**：
- `key`：实际用的索引；`possible_keys`：候选
- `key_len`：用了联合索引的前几列可由此算出（int 4B、bigint 8B，可 NULL +1，varchar utf8mb4 = 4×长度+2）
- `rows`：预估扫描行数（统计信息估算，不精确）
- `filtered`：过滤后剩余百分比
- **Extra 重点**：
  - `Using index`：覆盖索引 ✅
  - `Using index condition`：索引下推 ✅
  - `Using where`：Server 层还要过滤
  - `Using filesort`：额外排序 ❌ 需优化
  - `Using temporary`：用了临时表（group by/distinct 常见）❌ 需优化
  - `Using join buffer`：join 无索引，8.0 会用 hash join

### 4.2 慢查询定位流程（实战口径）

1. 监控/报警发现接口 RT 升高 → 链路定位到 SQL
2. 开慢日志：`slow_query_log=ON`，`long_query_time=0.5`（按业务定），`log_queries_not_using_indexes` 酌情
3. `mysqldumpslow` / pt-query-digest 聚合分析 Top SQL
4. `explain` 看执行计划 → 索引问题（失效/缺失/选错）or SQL 写法问题 or 数据量问题
5. 优化：加/改索引、改写 SQL、减少回表、分页优化；必要时 `optimizer_trace` 看优化器为什么选错索引
6. 仍慢 → 架构手段：缓存、读写分离、归档历史数据、分库分表

### 4.3 深分页优化（必背）

```sql
-- 慢：沿主键叶子链表顺序读过前 1000020 行整行（无回表，但扫描量大），丢弃前 100 万
SELECT * FROM orders ORDER BY id LIMIT 1000000, 20;

-- 方案一：游标/连续翻页（记住上一页最后的 id，最优）
SELECT * FROM orders WHERE id > #{lastId} ORDER BY id LIMIT 20;

-- 方案二：延迟关联（先覆盖索引拿主键，再回表 20 次）
SELECT o.* FROM orders o
JOIN (SELECT id FROM orders ORDER BY id LIMIT 1000000, 20) t
ON o.id = t.id;
```
业务口径：C 端订单列表禁止跳页只给"下一页"（游标）；运营后台确需跳页用延迟关联 + 限制最大页数；导出场景走异步任务分批捞。

### 4.4 count 的区别（必背）

**性能排序（InnoDB）**：`count(*) ≈ count(1) > count(主键) > count(普通字段)`

- `count(*)`：优化器专门优化，不取值，选**最小的可用索引树**遍历计数。
- `count(1)`：每行放个常量 1，不取字段，与 count(*) 几乎等价。
- `count(id)`：取出每行 id 返回给 Server 层判断非空再计数，多了取值开销。
- `count(col)`：取每行该列（可能回表）+ 判 NULL，最慢。
- **语义**：`count(*)/count(1)` 统计所有行；`count(col)` 只统计 col 非 NULL 的行。
- *为什么 InnoDB 不像 MyISAM 存总行数？* MVCC 下不同事务同一时刻看到的行数不同，没法存一个统一值。
- 大表精确 count 慢的替代：业务计数表/Redis 计数（注意与 DB 一致性）、`explain` 估算值（展示"约 xx 条"场景）。

### 4.5 order by / group by 优化

- 排序尽量利用索引天然有序：`WHERE user_id = 1 ORDER BY create_time` 配 `(user_id, create_time)` 联合索引 → 免 filesort。
- 排序字段与索引方向不一致（8.0 前）会 filesort；8.0 支持**降序索引**。
- filesort 两种模式：**全字段排序**（取所有 select 列进 sort_buffer 排完直接返回）vs **rowid 排序**（只排 排序列+id，排完回表；select 列总长超 `max_length_for_sort_data` 时用）。前者少一次回表但耗内存。
- `sort_buffer_size` 不够时用磁盘临时文件归并排序 → 慢。
- group by 默认不排序（8.0），5.7 会隐式排序，不需要时加 `ORDER BY NULL`（5.7）。
- order by rand() 全表排序，大表禁用，业务层随机取。

### 4.6 join 优化

- 驱动表选**小结果集**（不是小表，是过滤后行数少的），被驱动表关联列**必须有索引**。
- NLJ（Index Nested-Loop）：驱动表每行去被驱动表索引查，高效。
- 无索引时 5.7 用 BNL（Block Nested-Loop，join buffer 批量比对，扫描次数多）；**8.0.18+ 用 hash join** 替代 BNL。
- `straight_join` 可强制驱动顺序（慎用）。
- 阿里规范"超过三表禁止 join"——互联网场景倾向单表查 + 业务层组装，配合缓存。

### 4.7 其他高频小题

- **in vs exists**：外层大内层小用 in（8.0 对 in 有半连接优化，多数场景差异不大，答"看驱动关系 + explain 验证"最稳）。
- **union vs union all**：union 去重（临时表+排序），确定无重复或允许重复用 union all。
- **delete / truncate / drop**：delete 逐行删可回滚（DML）；truncate 重建表不可回滚快（DDL）；drop 连表结构删。大表删历史数据要**分批 delete**（limit 1000 循环），避免大事务、锁表、主从延迟。
- **大表加字段/加索引**：Online DDL（`ALGORITHM=INPLACE, LOCK=NONE`）仍有短暂 MDL 写锁 + 主从延迟风险；生产用 **gh-ost / pt-online-schema-change** 影子表方案，低峰执行。
- **insert 优化**：批量 insert（一条多 values）、事务包裹批量提交、`LOAD DATA` 最快；自增主键顺序写。

---

## 五、架构与高可用（中高频）

### 5.1 主从复制原理（必背）

```
主库：事务提交 → 写 binlog
从库三个线程：
  ① IO 线程：连主库拉 binlog → 写本地 relay log（中继日志）
  ② SQL 线程：读 relay log 重放 → 数据落从库
主库侧：dump 线程负责推送 binlog
```

**复制模式**：
- **异步**（默认）：主库提交不等从库，主库宕机可能丢已提交数据
- **半同步**：至少一个从库 ACK 收到 binlog 才返回客户端（5.7 AFTER_SYNC 无损半同步：binlog 落从库后才引擎 commit）
- 全同步/MGR 组复制：多数派确认

**GTID**：全局事务 ID，从库自动定位复制位点，替代手工 file+position，故障切换更简单。

### 5.2 主从延迟（必背，结合项目）

**原因**：
1. 从库单 SQL 线程重放，主库并发写 → 追不上（最主要）
2. 大事务：主库执行 10 分钟的批量 delete，从库同样要 10 分钟
3. 大表 DDL
4. 从库机器差 / 从库还承担大量读查询
5. 网络、从库刷盘参数同样双 1 拖慢重放

**解决**：
- **并行复制**：5.7 基于组提交（LOGICAL_CLOCK），8.0 WRITESET 按行冲突检测，粒度更细
- 拆大事务、批量操作分批
- 从库扩容 / 一主多从分摊读
- 业务侧兜底（见下）

**写后读一致性（电商必问：下单成功跳订单详情查不到）**：
1. **强制读主**：关键路径（下单后详情、支付回调后查单）走主库——你们 Redis 那套"默认读主"口径可以互相印证
2. 会话级：写后短时间内该用户的读路由主库（记录 GTID/位点，从库追上才读）
3. 缓存兜底：下单成功把订单快照写 Redis，详情先查缓存
4. 半同步 + 延迟监控，延迟超阈值摘除该从库读流量

### 5.3 读写分离

- 代理层：ShardingSphere-Proxy、MyCat、MaxScale；客户端：ShardingSphere-JDBC（Java 主流，无额外网络跳数）
- 注意：事务内的读默认走主库；`HintManager` 可强制路由
- 负载均衡 + 延迟感知剔除

### 5.4 分库分表（中高频）

**什么时候分**：单表建议 500 万~2000 万行或容量 2GB 左右作为**预警线**（不是硬阈值，B+ 树 3 层能撑 2000 万），先考虑归档/缓存/索引优化，**能不拆就不拆**。

**垂直 vs 水平**：
- 垂直分库：按业务拆（订单库/用户库/商品库），微服务标配
- 垂直分表：宽表冷热列拆开（大 text 字段独立表）
- 水平分表/分库：按行拆，同一结构多份

**分片键选择（订单表经典题）**：
- 买家维度查询占绝对多数 → `user_id` 分片，同一买家订单落同一片
- **卖家/运营维度怎么办**：①异构索引表（按 seller_id 再存一份映射，binlog/canal 同步）②ES 承接多维查询 ③基因法：order_no 里嵌入 user_id 后 N 位，**用订单号查询也能直接路由**（避免全片扫描）

**带来的问题（必背四件套）**：
1. **分布式 ID**：雪花算法（时钟回拨问题：等待/备用位/美团 Leaf、百度 UidGenerator）、号段模式、数据库自增步长
2. **跨片查询**：分页要各片取 offset+limit 再归并（深分页灾难）→ 业务禁止跳页/二次查询法/ES
3. **分布式事务**：跨库转账 → Seata AT、TCC、本地消息表 + MQ 最终一致（电商主流是最终一致）
4. **扩容迁移**：一致性哈希或成倍扩容 + 双写迁移；范围分片易热点、哈希分片扩容难，取模 → 建议一开始按 2 的幂规划库表数

**工具**：ShardingSphere-JDBC（客户端，Java 生态首选）、ShardingSphere-Proxy、MyCat。NewSQL（TiDB/OceanBase）是"不想自己拆"的替代方案，提一句加分。

**口径补充：2 亿行不拆为什么也快（反八股，加分素材）**

先纠正两个数字的记法：阿里手册原文是"超过 500 万行或 2GB **才推荐**分库分表"（没到别过早拆，很多人记反）；2000 万来自 3 层 B+ 树容量估算，且**完全取决于行大小**——一行 100B 的窄表 3 层能撑上亿行，一行 10KB 几百万就到 4 层。

2 亿行不分库分表照样快，原因叠加：

1. **树高只多一层**：2 亿行也就 4 层（4 层容量 ≈ 2000 万 × 1170 ≈ 200 亿）。根节点和大部分非叶子节点常驻 Buffer Pool，真正落磁盘的往往只有最后 1 次叶子页 IO，和 3 层树体感几乎无差。
2. **查询都走索引**：订单查询基本是 user_id / order_no / 主键等值或小范围，每次只碰几条记录。**B+ 树点查成本 O(log n)，n 从 2000 万涨到 2 亿只是 log 里多一点，摊上缓存几乎无感**。表大小影响的是"扫全表"，不影响"点查"。
3. **内存够大**：Buffer Pool 几十上百 GB，热点（近期订单）全在内存，历史冷数据在盘上但很少被查。
4. **写入顺序**：自增/趋势递增主键，insert 永远追加最右页，2 亿行和 200 万行插入成本一样。
5. **冷热分离**：C 端只查近 3 个月订单，历史数据同表但索引范围扫描根本不碰。

什么时候才真的疼：①不走索引的查询（运营后台任意筛选、模糊搜索）→ 2 亿全表扫是灾难；②单机写入 TPS / 磁盘容量 / 连接数到顶（这是**分库**的理由，与行数无关）；③DDL 即使用 gh-ost 也要跑很久；④count、深分页、大范围统计。

**面试口径**：
> "我们订单表 2 亿没拆，因为查询全是 user_id/订单号的索引点查，B+ 树 4 层但非叶子节点都在内存，实际就 1 次磁盘 IO；主键趋势递增写入也是顺序的。真正的瓶颈不在行数，在于有没有烂 SQL 和单机写入上限。评估分库分表的驱动因素是写入量/多维查询/DDL 成本，而不是行数本身。"

一句话：**分库分表解决的是单机资源和查询模式问题，不是"行数恐惧"。**

### 5.5 高可用简述

- 主从 + **MHA/Orchestrator** 自动故障切换；VIP/DNS/代理切流
- **MGR**（组复制）：Paxos 多数派，自动选主
- 备份：mysqldump（逻辑，小库）/ XtraBackup（物理，大库热备）+ binlog 增量 → 恢复到任意时间点
- 误删数据恢复：全量备份 + binlog 重放（`mysqlbinlog --start-position ... --stop-position`），delete 误删可用 binlog2sql 闪回；**truncate/drop 无法闪回**，只能备份恢复

---

## 六、基础必会

### 6.1 InnoDB vs MyISAM（必背）

| | InnoDB（5.5+ 默认） | MyISAM |
|---|---|---|
| 事务 | ✅ | ❌ |
| 锁粒度 | 行锁（+表锁） | 只有表锁 |
| 外键 | ✅ | ❌ |
| crash-safe | ✅ redo log | ❌ 崩溃可能损坏需 repair |
| 索引结构 | 聚簇（数据在主键叶子） | 非聚簇（叶子存行指针，数据独立文件） |
| count(*) | 遍历统计 | 存了总行数，O(1)（无 where 时） |
| 适用 | OLTP 默认无脑选 | 几乎淘汰，只读报表场景历史遗留 |

### 6.2 数据类型选择

- **char vs varchar**：char 定长（尾部空格填充，比较时忽略尾空格），适合定长如手机号、MD5；varchar 变长（1~2 字节记长度），省空间。varchar(255) 是分界（长度字节 1→2）。
- **datetime vs timestamp**：datetime 8B（5.6.4 后 5B），范围 1000~9999 年，**存的字面值不随时区变**；timestamp 4B，1970~**2038 年问题**，存 UTC 读按会话时区转换。跨国业务用 timestamp 或 bigint 存毫秒。
- **金额用 decimal**，禁 float/double（二进制浮点无法精确表示 0.1，累加误差）；或 bigint 存"分"。
- **int(11) 的 11 不是长度限制**，是显示宽度（配合 zerofill 才有意义，8.0.17 弃用），int 永远 4B，范围 ±21 亿。状态字段 tinyint 够。
- **为什么尽量 NOT NULL**：NULL 使索引统计和比较更复杂（count(col) 漏行、`!=` 不含 NULL 行）、每行需 NULL 位图、优化器估算受影响。
- **utf8 vs utf8mb4**：MySQL 的 utf8 最多 3 字节，**存不了 emoji 和部分生僻字**，无脑 utf8mb4。
- IP 存 int（INET_ATON）或 varchar(45)（兼容 IPv6）；订单号 varchar 不用 bigint（可能超范围/前导零/含字母）。

### 6.3 范式与反范式

- **1NF**：列不可再分（别把地址省市区塞一个字段还要按市查询）
- **2NF**：非主属性完全依赖主键（联合主键场景，别把只依赖半个主键的列放进来）
- **3NF**：非主属性不传递依赖（订单表别存用户手机号，用户表存）
- **反范式**：冗余换性能。订单表冗余**下单时刻**的商品名/价格/收货地址——这不是违反设计，而是**快照语义**：商品改价不能影响历史订单。面试拿这个例子答"什么时候反范式"最贴电商。

### 6.4 一条 SQL 的执行流程

```
客户端 → 连接器（TCP/鉴权/权限）
→ [8.0 前查询缓存，8.0 移除]
→ 分析器（词法/语法解析）
→ 优化器（选索引、join 顺序、改写）
→ 执行器（校验权限，逐行调引擎接口）
→ InnoDB（Buffer Pool / undo / redo / 锁）
```
- 长连接内存涨：定期断连或 8.0 `mysql_reset_connection`
- 权限校验：执行器阶段还会再查一次表级权限

### 6.5 Buffer Pool（加分项）

- InnoDB 内存缓存，数据页/索引页/undo 页/change buffer 都在里面，默认 128M，生产设物理内存 60%~75%。
- **改良 LRU**：链表分 young（5/8）+ old（3/8）区，新页插 old 区头部，**在 old 区停留超 1 秒（`innodb_old_blocks_time`）再被访问才进 young**——防止全表扫描/预读把热数据冲掉（缓存污染）。young 区前 1/4 被访问不移动，减少链表操作。
- 命中率：`SHOW STATUS LIKE 'Innodb_buffer_pool_read%'`，reads/read_requests 应低于 1%。

---

## 七、手写 SQL 常见题型

示例表：
```sql
orders(id, user_id, amount, status, create_time)
user_login(user_id, login_date)   -- 已按天去重
score(student_id, subject, score)
```

### 7.1 分组 TopN（窗口函数，8.0）

```sql
-- 每个用户金额最高的 3 笔订单
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC) rn
  FROM orders
) t WHERE rn <= 3;
```
追问三兄弟区别：`ROW_NUMBER` 1,2,3,4；`RANK` 1,2,2,4（跳号）；`DENSE_RANK` 1,2,2,3（不跳号）。
5.7 无窗口函数：关联子查询 `WHERE (SELECT COUNT(*) FROM orders b WHERE b.user_id=a.user_id AND b.amount>a.amount) < 3`。

### 7.2 连续登录 N 天（经典中的经典）

```sql
-- 思路：日期 - 行号 = 基准日，连续日期差值相同
SELECT user_id
FROM (
  SELECT user_id, login_date,
         DATE_SUB(login_date, INTERVAL ROW_NUMBER() OVER
           (PARTITION BY user_id ORDER BY login_date) DAY) AS grp
  FROM user_login
) t
GROUP BY user_id, grp
HAVING COUNT(*) >= 3;
```

### 7.3 行列转换

```sql
-- 行转列：每人各科成绩一行
SELECT student_id,
  MAX(CASE WHEN subject='语文' THEN score END) AS chinese,
  MAX(CASE WHEN subject='数学' THEN score END) AS math
FROM score GROUP BY student_id;
-- 列转行：UNION ALL 各列
```

### 7.4 left join 条件放 on vs where（必考）

```sql
-- on：join 阶段过滤右表，不匹配仍保留左表行（右列 NULL）
SELECT u.*, o.id FROM users u
LEFT JOIN orders o ON o.user_id = u.id AND o.status = 1;

-- where：join 完成后过滤，o.status=1 会把 NULL 行干掉 → 退化成 inner join
SELECT u.*, o.id FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.status = 1;
```

### 7.5 留存/复购类

```sql
-- 次日留存：当日登录且次日也登录
SELECT a.login_date,
       COUNT(DISTINCT b.user_id) / COUNT(DISTINCT a.user_id) AS retention
FROM user_login a
LEFT JOIN user_login b
  ON a.user_id = b.user_id
 AND b.login_date = DATE_ADD(a.login_date, INTERVAL 1 DAY)
GROUP BY a.login_date;
```

### 7.6 其他常见小题

**① 第 N 高薪水（注意并列语义）**

```sql
-- 并列算同一名次（100,100,90 → 第 2 高是 90）：DENSE_RANK
SELECT DISTINCT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) rk
  FROM employee
) t WHERE rk = 2;   -- 第 N 高改 rk = N

-- 不去重直接取第 N 行（无并列时等价）：注意 LIMIT 偏移是 N-1
SELECT DISTINCT salary FROM employee ORDER BY salary DESC LIMIT 1, 1;  -- 第 2 高
-- 不存在第 N 高时要返回 NULL，外面包一层：
SELECT (SELECT DISTINCT salary FROM employee ORDER BY salary DESC LIMIT 1,1) AS SecondHighestSalary;
```

**② 每个用户最新一笔订单**

```sql
-- 窗口函数（推荐，同一时间多单也只取一笔）
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY create_time DESC, id DESC) rn
  FROM orders
) t WHERE rn = 1;

-- 5.7 写法：先聚合再关联（注意同一 create_time 有多单时会返回多行，需再按 id 去重）
SELECT o.* FROM orders o
JOIN (SELECT user_id, MAX(create_time) mt FROM orders GROUP BY user_id) t
  ON o.user_id = t.user_id AND o.create_time = t.mt;
```

**③ 累计求和（每个用户按时间的累计消费）**

```sql
SELECT user_id, create_time, amount,
       SUM(amount) OVER (PARTITION BY user_id ORDER BY create_time, id
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS cum_amount
FROM orders;
-- 默认 RANGE 帧会把同一 create_time 的行一起累加，加 ROWS 才是逐行累计
```

**④ 环比（本月销售额及环比增长率）**

```sql
SELECT month, total,
       LAG(total) OVER (ORDER BY month) AS last_month,
       ROUND((total - LAG(total) OVER (ORDER BY month))
             / LAG(total) OVER (ORDER BY month) * 100, 2) AS growth_pct
FROM (SELECT DATE_FORMAT(create_time,'%Y-%m') AS month, SUM(amount) AS total
      FROM orders GROUP BY 1) t;
-- 同比用 LAG(total, 12)，首月无上月数据 LAG 返回 NULL
```

**⑤ 查找 / 删除重复数据**

```sql
-- 查找 order_no 重复的记录
SELECT order_no, COUNT(*) c FROM orders GROUP BY order_no HAVING c > 1;

-- 删除重复、每组保留最小 id（自 join，删大留小）
DELETE a FROM orders a
JOIN orders b ON a.order_no = b.order_no AND a.id > b.id;

-- 大表分批版（避免大事务）：先查出要删的 id 再按主键分批删
DELETE FROM orders WHERE id IN (...) LIMIT 1000;  -- 循环执行
```

**⑥ 互转补充：having vs where**

```sql
-- where 在分组前过滤行，不能用聚合函数；having 在分组后过滤组，可以用聚合函数
SELECT user_id, SUM(amount) s FROM orders
WHERE status = 1          -- 先只统计已支付行
GROUP BY user_id
HAVING s > 1000;          -- 再筛出消费超 1000 的用户
```

---

## 八、高频追问链速查（含简答）

> 面试官的典型追问路径 + 一句话答案。先自测能否答出，卡壳的回到对应章节精读。

**链 1：索引**（详见第一章）
- 为什么用索引？→ 用空间和写代价换读速度，把全表扫描变成 3~4 次页 IO 的树查找。
- 为什么 B+ 树？→ 矮胖 IO 少；数据全在叶子 + 叶子双向链表，范围查询顺序扫。
- 和 B 树/哈希区别？→ B 树非叶子也存数据、树更高、范围要回溯；哈希不支持范围和排序。
- 三层树存多少数据？→ 约 2000 万行（1170 × 1170 × 16，按 bigint 主键 + 1KB 行估算）。
- 聚簇/二级索引？→ 主键索引叶子存整行；二级索引叶子存索引列 + 主键值。
- 回表/覆盖索引？→ 查非索引列要拿主键再查聚簇索引（回表）；查询列全在索引里则免回表（Extra: Using index）。
- 最左前缀？→ 联合索引按列序逐级排序，须从最左列连续匹配；范围列之后的列无法定位（ICP 可兜底过滤）。
- 索引失效场景？→ 列上函数/运算、隐式转换、前导 %、or 接无索引列、不满足最左、优化器估算回表代价高主动放弃。
- 隐式转换方向？→ 字符串列 = 数字 → 失效（列被转数字）；数字列 = 字符串 → 不失效（转的是常量）。
- 索引下推？→ 条件列在索引中但不能定位时，在索引层先过滤再回表，减少回表次数（Using index condition）。
- 为什么不用 UUID 主键？→ 随机插入引发页分裂、写放大、缓存命中率下降；自增永远追加最右页。
- 页分裂是什么？→ 插入已满的中间页时，需挪一半记录到新页并更新父节点，性能抖动 + 空间碎片。

**链 2：事务**（详见第二章）
- ACID？→ 原子性、一致性、隔离性、持久性。
- 各靠什么实现？→ 原子性 undo log、持久性 redo log、隔离性锁 + MVCC；一致性是目的，由前三者 + 约束保证。
- 隔离级别？→ RU/RC/RR/串行化，分别解决脏读/不可重复读/（基本）幻读；InnoDB 默认 RR。
- 幻读定义？→ 同一事务两次范围查询行数不同（别人 insert 并提交）；区别于不可重复读的"同一行值变了"。
- MVCC 三件套？→ 隐藏列（trx_id、roll_pointer）+ undo 版本链 + ReadView。
- ReadView 可见性规则？→ 自己改的可见；trx_id < min 已提交可见；>= max 未来事务不可见；区间内看是否在活跃集合 m_ids，在则不可见，沿版本链往下找。
- RC/RR 区别？→ RC 每条 select 生成新 ReadView；RR 只在第一次 select 生成、之后复用。
- RR 完全解决幻读了吗？→ 没有。反例①快照读 → 别人插入提交 → 本事务 update 该范围（当前读）→ 再快照读能看到被自己改过的行；反例②快照读没看到、insert 却主键冲突。
- 当前读/快照读？→ 普通 select 是快照读不加锁；for update / for share / update / delete 是当前读，读最新已提交版本并加锁。
- 间隙锁什么时候加？→ 仅 RR；当前读记录不存在、非唯一索引等值、范围查询时，锁间隙防插入。
- 死锁例子？→ 两事务反序锁行；或都 for update 一条不存在的记录（间隙锁兼容）再都 insert（插入意向锁互等）。InnoDB 自动检测并回滚代价小的。
- 为什么线上用 RC？→ 无间隙锁、锁范围小、死锁少并发高；binlog row 格式下 RC 不会主从不一致。

**链 3：日志**（详见第三章）
- redo/binlog 区别？→ redo：InnoDB 引擎层、物理日志、循环写、管 crash-safe；binlog：Server 层、逻辑日志、追加写、管复制和归档。
- 为什么两个都要？→ binlog 不知道哪些页已刷盘，无法做崩溃恢复；redo 不能用于主从复制。职责不同，缺一不可。
- WAL 为什么快？→ 日志顺序追加写，代替数据页随机写；提交只保证日志落盘，脏页异步刷。
- 两阶段提交？→ redo 写 prepare → 写 binlog 并 fsync → redo 置 commit。
- 不用两阶段会怎样？→ 先 redo 后 binlog 中间崩溃：主库有、从库没有；先 binlog 后 redo 崩溃：主库没有、从库有。都主从不一致。
- 崩溃恢复怎么判？→ redo 是 commit 直接恢复；是 prepare 则看 binlog 完整性（row 格式看 XID event），完整提交、不完整回滚。
- 双 1？→ innodb_flush_log_at_trx_commit=1 + sync_binlog=1，每次提交两个日志都 fsync，不丢数据。
- 刷盘策略 0/1/2？→ 0：提交只写内存、每秒刷，崩溃丢 1 秒；1：提交即 fsync，不丢；2：提交写 OS cache、每秒 fsync，进程崩溃不丢、断电丢 1 秒。
- binlog 三格式？→ statement 记 SQL 省空间但可能主从不一致；row 记行变更绝对一致但量大（默认）；mixed 自动折中。
- 主从延迟怎么办？→ 并行复制（8.0 WRITESET）、拆大事务、从库扩容；关键读走主库兜底。

**链 4：实战**（详见第四、五章）
- 慢 SQL 怎么排查？→ 慢日志（long_query_time）→ pt-query-digest 聚合 Top SQL → explain → 修索引/改写 → 架构手段。
- explain 看什么？→ type、key、key_len（联合索引用了几列）、rows、Extra。
- type 排序？→ const > eq_ref > ref > range > index > ALL，核心查询至少 range。
- Using filesort 怎么消？→ 建 (where 等值列, 排序列) 联合索引，利用索引天然有序；不够则调 sort_buffer 或减少排序数据量。
- 深分页？→ 游标 `WHERE id > lastId LIMIT n`（最优）；必须跳页用延迟关联（子查询覆盖索引拿 id 再 join 回表）。
- count 区别？→ 性能 count(*) ≈ count(1) > count(id) > count(col)；语义上 count(col) 不统计 NULL 行。
- 大表怎么优化？→ 依次：索引/SQL → 缓存 → 读写分离 → 冷热归档 → 分库分表，能不拆就不拆。
- 什么时候分库分表？→ 单表 500 万~2000 万行或 2GB 作预警线（非硬阈值），先穷尽其他手段。
- 分片键怎么选？→ 选查询占比最高的维度；订单表选 user_id，保证同一买家数据同片。
- 订单号查询怎么路由？→ 基因法：order_no 生成时嵌入 user_id 后 N 位（与分片位数一致），按订单号也能算出分片。
- 分布式 ID？→ 雪花算法（注意时钟回拨：等待/备用位/Leaf）、号段模式；不能再用单库自增。
- 写后读一致性？→ 关键路径强制读主；或会话级路由（等从库追上 GTID）；或下单后写缓存兜底。

**链 5：结合电商项目（自己的口径）**
- 下单链路：`UPDATE stock = stock - 1 WHERE stock >= 1` 防超卖 + 唯一索引幂等防重复下单
- 订单查询：user_id 分片 + 订单号基因法 + 下单后详情强制读主/缓存兜底
- 订单表设计：冗余商品快照（反范式）、金额 decimal、状态 tinyint、自增/雪花主键
- 大表治理：历史订单归档、分批删除、gh-ost 加字段

---

