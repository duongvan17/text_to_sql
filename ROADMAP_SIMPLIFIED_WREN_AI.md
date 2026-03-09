# Roadmap: Xây dựng Mini Wren AI - Text to SQL cho SQL Server

> Dự án này clone lại luồng xử lý của Wren AI nhưng bản rút gọn, chỉ target SQL Server local.
> Mục đích: hiểu cách một hệ thống AI text-to-SQL hoạt động end-to-end, từ modeling đến sinh SQL.

---

## Bức tranh toàn cảnh - Em cần hiểu cái này trước khi code

Wren AI không phải kiểu "nhận câu hỏi → quăng vô ChatGPT → lấy SQL". Nó có một **Semantic Layer** (tầng ngữ nghĩa) ở giữa. Luồng thật sự là:

```
User kết nối Database
       ↓
Hệ thống đọc schema (tables, columns, FK...)
       ↓
User tạo Models (chọn table nào dùng, đặt tên gọi, mô tả ý nghĩa)
       ↓
User định nghĩa Relationships giữa các models
       ↓
User có thể tạo Calculated Fields, Metrics
       ↓
Tất cả được đóng gói thành 1 cái gọi là MDL (Manifest)
       ↓
Deploy Manifest → Hệ thống embed toàn bộ vào Vector DB
       ↓
Giờ mới hỏi được: "Tổng doanh thu tháng này?"
       ↓
AI tìm models liên quan từ Vector DB → sinh SQL → validate → chạy → trả kết quả
```

Tại sao phải có Modeling Layer mà không query thẳng? Vì:
- Database thật tên cột kiểu `ord_amt_ttl` - LLM đọc không hiểu. Model cho phép em đặt tên `total_order_amount` + mô tả "Tổng tiền đơn hàng"
- Relationships giúp LLM biết join thế nào mà không cần đoán
- Calculated fields giúp định nghĩa business logic 1 lần, dùng nhiều lần
- Metric cho phép định nghĩa "doanh thu = SUM(amount) WHERE status = 'completed'"

Wren AI gọi cái này là **MDL - Modeling Definition Language**. Em sẽ làm bản đơn giản của nó.

---

## Kiến trúc target

```
┌──────────────┐     ┌──────────────────────────────────────────────┐
│              │     │            AI Service (FastAPI)               │
│   Frontend   │────>│                                              │
│  (Next.js    │     │  ┌─────────┐  ┌──────────┐  ┌────────────┐ │
│   hoặc       │<────│  │ Schema  │  │   SQL    │  │    SQL     │ │
│  Streamlit)  │     │  │Retrieval│  │Generator │  │ Corrector  │ │
│              │     │  └────┬────┘  └─────┬────┘  └─────┬──────┘ │
└──────────────┘     │       │             │             │         │
                     │  ┌────┴─────────────┴─────────────┘         │
                     │  │                                          │
                     │  ▼                                          │
                     │  ChromaDB (Vector Store)                    │
                     └──────────────┬───────────────────────────────┘
                                    │
                     ┌──────────────▼───────────────┐
                     │   Modeling Layer (MDL)        │
                     │   - Models + Relationships    │
                     │   - Calculated Fields         │
                     │   - Manifest JSON             │
                     └──────────────┬───────────────┘
                                    │
                     ┌──────────────▼───────────────┐
                     │     SQL Server Local          │
                     └──────────────────────────────┘
```

**So với Wren AI gốc:**
- Gốc có 6 services Docker (wren-ui, wren-ai-service, wren-engine, ibis-server, qdrant, bootstrap) → Em gom lại thành 2: Frontend + Backend
- Gốc dùng Qdrant → Em dùng ChromaDB (cài bằng pip, không cần Docker riêng)
- Gốc dùng Haystack + Hamilton pipeline framework → Em viết Python class thuần
- Gốc support 12+ databases → Em chỉ cần SQL Server
- Nhưng **giữ nguyên luồng**: Modeling → Deploy/Index → Retrieve → Generate → Correct → Execute

---

## PHASE 0: Setup & Chuẩn bị

**Thời gian: 2-3 ngày**

Trước khi code, em cần chuẩn bị mấy thứ này:

### Cài đặt
- Python 3.11+ (dùng 3.12 nếu được, Wren AI gốc dùng 3.12)
- SQL Server local (Express edition free là đủ)
- ODBC Driver 17 for SQL Server
- Một OpenAI API key (hoặc setup Ollama nếu muốn chạy local free)
- Git, VS Code

### Database mẫu
Import database **AdventureWorks** hoặc **Northwind** vào SQL Server. Em cần data thật để test, đừng tạo database rỗng.

Nếu lười thì tự tạo 1 database đơn giản:
- `customers` (id, name, email, city)
- `orders` (id, customer_id, order_date, total_amount, status)
- `order_items` (id, order_id, product_id, quantity, unit_price)
- `products` (id, name, category, price)

Insert vài trăm dòng data fake vào.

### Cấu trúc project

```
mini-wren-ai/
├── src/
│   ├── connectors/          # Kết nối SQL Server
│   ├── modeling/            # MDL - Semantic Layer
│   ├── indexing/            # Embed schema vào vector DB
│   ├── retrieval/           # Tìm schema liên quan khi hỏi
│   ├── generation/          # Sinh SQL từ câu hỏi
│   ├── pipelines/           # Ghép các bước thành pipeline
│   └── api/                 # FastAPI endpoints
├── manifests/               # Lưu file manifest JSON
├── tests/
├── .env
├── config.yaml
└── requirements.txt
```

Cấu trúc này map gần 1:1 với Wren AI gốc:
- `connectors/` ↔ `wren-engine/ibis-server/app/model/connector.py`
- `modeling/` ↔ `wren-ui/src/apollo/server/mdl/mdlBuilder.ts`
- `indexing/` ↔ `wren-ai-service/src/pipelines/indexing/`
- `retrieval/` ↔ `wren-ai-service/src/pipelines/retrieval/`
- `generation/` ↔ `wren-ai-service/src/pipelines/generation/`
- `pipelines/` ↔ `wren-ai-service/src/web/v1/services/ask.py`

### Checklist Phase 0
- [ ] SQL Server chạy được, có database mẫu với data
- [ ] Python environment sẵn sàng
- [ ] Có OpenAI API key (hoặc Ollama)
- [ ] Tạo xong cấu trúc folder

---

## PHASE 1: Database Connector

**Thời gian: 1 tuần**

Phase này em làm phần tương đương **ibis-server** trong Wren AI gốc - nhưng chỉ cho SQL Server.

### Em cần đọc trước
- File gốc: `wren-engine/ibis-server/app/model/connector.py` - xem cách Wren AI quản lý connection
- File gốc: `wren-engine/ibis-server/app/model/data_source.py` - xem cách nó abstract nhiều loại DB

### Việc cần làm

**1. Viết class `SQLServerConnector`**

Class này làm 3 việc:
- Kết nối SQL Server bằng connection string
- Test connection (gọi 1 câu SELECT 1 xem sống không)
- Execute query an toàn (read-only, có timeout)

Dùng `pyodbc` + `sqlalchemy`. Connection string format SQL Server:
```
mssql+pyodbc://<user>:<pass>@<server>/<database>?driver=ODBC+Driver+17+for+SQL+Server
```

**2. Viết class `SchemaIntrospector`**

Trong Wren AI gốc, mỗi loại database có 1 class metadata riêng (PostgresMetadata, BigQueryMetadata...) nằm ở `wren-engine/ibis-server/app/model/metadata/`. Em chỉ cần 1 class cho SQL Server.

Class này phải:
- List tất cả tables trong database
- Với mỗi table: lấy columns, data types, nullable, primary key
- Lấy foreign key relationships giữa các tables
- Trả về dạng dict/JSON chuẩn

Dùng `sqlalchemy.inspect()` hoặc query trực tiếp `INFORMATION_SCHEMA`.

**3. Config bằng file `.env`**

```env
SQL_SERVER_HOST=localhost
SQL_SERVER_PORT=1433
SQL_SERVER_DB=AdventureWorks
SQL_SERVER_USER=sa
SQL_SERVER_PASS=your_password
OPENAI_API_KEY=sk-...
```

### Cách test

Chạy script, nó phải in ra được:
```
Connected to SQL Server: AdventureWorks
Found 12 tables:
  - customers (4 columns)
  - orders (5 columns, FK: customer_id -> customers.id)
  - products (4 columns)
  ...
```

### Checklist Phase 1
- [ ] Kết nối SQL Server thành công
- [ ] Đọc được toàn bộ tables + columns + types
- [ ] Đọc được foreign key relationships
- [ ] Execute được raw SQL query, trả kết quả dạng JSON
- [ ] Có xử lý lỗi cơ bản (connection timeout, invalid query)

---

## PHASE 2: Modeling Layer (MDL)

**Thời gian: 2 tuần**

Đây là phần khác biệt lớn nhất giữa "con text-to-sql bình thường" và Wren AI. Phần này em xây **Semantic Layer** - tầng trung gian giữa database thật và AI.

### Em cần đọc trước
- File gốc: `wren-ui/src/apollo/server/mdl/mdlBuilder.ts` - cách build manifest
- File gốc: `wren-ui/src/apollo/server/resolvers/modelResolver.ts` - CRUD models
- File gốc: `wren-engine/mcp-server/mdl.schema.json` - JSON schema của MDL

### Tại sao cần Modeling Layer?

Database thật trông thế này:
```sql
-- Tên bảng viết tắt, tên cột khó hiểu
SELECT o.ord_ttl_amt, c.cust_nm
FROM tbl_ord o JOIN tbl_cust c ON o.cust_id = c.id
```

Nhưng sau khi modeling, AI nhìn thấy thế này:
```
Model: orders
  - total_amount (decimal) - "Tổng tiền đơn hàng bao gồm VAT"
  - order_date (date) - "Ngày đặt hàng"
  Relationship: belongs_to customers via customer_id

Model: customers
  - name (string) - "Tên đầy đủ khách hàng"
  - email (string) - "Email liên hệ"
```

AI sinh SQL chính xác hơn nhiều vì hiểu được ngữ nghĩa, không phải đoán `ord_ttl_amt` là gì.

### Việc cần làm

**1. Định nghĩa MDL Schema**

Tạo file `src/modeling/mdl_schema.py` - định nghĩa cấu trúc data bằng Pydantic:

```python
# Đây là bản rút gọn của wren-engine/mcp-server/mdl.schema.json

class Column:
    name: str              # Tên gốc trong DB
    type: str              # Data type
    display_name: str      # Tên hiển thị (cho AI đọc)
    description: str       # Mô tả ý nghĩa (quan trọng!)
    is_calculated: bool    # Có phải calculated field không
    expression: str | None # SQL expression nếu là calculated

class Relationship:
    name: str
    model_from: str
    model_to: str
    join_type: str         # ONE_TO_ONE, ONE_TO_MANY, MANY_TO_MANY
    condition: str         # "model_from.col = model_to.col"

class Model:
    name: str              # Tên model (AI dùng tên này)
    table_reference: str   # Tên table thật trong DB
    columns: list[Column]
    description: str       # Mô tả model này chứa data gì
    primary_key: str

class Manifest:
    catalog: str
    schema: str
    models: list[Model]
    relationships: list[Relationship]
    # Thêm sau: views, metrics
```

Trong Wren AI gốc, manifest còn có `views` (SQL queries đã lưu) và `metrics` (các phép tính business logic). Em làm models + relationships trước, views/metrics để phase sau.

**2. Viết Manifest Builder**

Tạo `src/modeling/manifest_builder.py`:
- Nhận schema từ `SchemaIntrospector` (Phase 1)
- Cho phép user chọn tables nào muốn dùng
- Cho phép user đặt display_name, description cho từng column
- Tự detect relationships từ foreign keys
- Output: 1 file JSON manifest

Trong Wren AI gốc, phần này do `MDLBuilder` class xử lý (`wren-ui/src/apollo/server/mdl/mdlBuilder.ts`). Nó build manifest từ records trong database UI. Em đơn giản hóa bằng cách dùng file YAML/JSON config.

**3. Tạo file config để user khai báo models**

Thay vì làm UI phức tạp, em cho user viết file YAML:

```yaml
# models.yaml - User khai báo muốn dùng tables nào, mô tả ra sao
models:
  - name: orders
    table: tbl_ord              # Tên table thật trong DB
    description: "Đơn hàng của khách, mỗi dòng là 1 đơn"
    columns:
      - name: order_id
        source: ord_id          # Tên cột thật
        type: integer
        description: "Mã đơn hàng"
      - name: total_amount
        source: ord_ttl_amt
        type: decimal
        description: "Tổng tiền đơn hàng, đã bao gồm VAT"
      - name: order_date
        source: ord_dt
        type: date
        description: "Ngày khách đặt hàng"
      - name: status
        source: ord_sts
        type: string
        description: "Trạng thái: pending, completed, cancelled"

  - name: customers
    table: tbl_cust
    description: "Thông tin khách hàng"
    columns:
      - name: name
        source: cust_nm
        type: string
        description: "Tên đầy đủ khách hàng"

relationships:
  - name: order_customer
    from: orders
    to: customers
    type: MANY_TO_ONE          # Nhiều order thuộc 1 customer
    condition: "orders.customer_id = customers.id"
```

**4. Deploy Manifest**

Trong Wren AI gốc, khi user bấm "Deploy":
1. `MDLBuilder.build()` tạo manifest JSON
2. `DeployService.deploy()` tính SHA1 hash của manifest
3. Gửi manifest lên `wren-ai-service`
4. AI service embed toàn bộ vào Qdrant

Em cũng làm tương tự nhưng đơn giản:
1. Đọc `models.yaml` → build manifest JSON
2. Tính hash (để biết có thay đổi gì không, tránh re-index vô ích)
3. Lưu manifest vào folder `manifests/`
4. Trigger indexing (Phase 3)

File gốc tham khảo deploy: `wren-ui/src/apollo/server/services/deployService.ts`

### Cách test

```python
builder = ManifestBuilder(config_path="models.yaml", introspector=introspector)
manifest = builder.build()
# manifest.json phải có đầy đủ models, columns, relationships
# Validate: mỗi column.source phải tồn tại trong DB thật
# Validate: mỗi relationship condition phải hợp lệ
```

### Checklist Phase 2
- [ ] Định nghĩa được MDL schema bằng Pydantic
- [ ] User khai báo models qua file YAML, hệ thống build thành manifest JSON
- [ ] Manifest có models + columns (với display_name, description) + relationships
- [ ] Validate manifest: check tên table/column có tồn tại trong DB không
- [ ] Deploy manifest: tính hash, lưu file, sẵn sàng cho indexing
- [ ] Thử thay đổi models.yaml → re-deploy → hash thay đổi

---

## PHASE 3: Indexing - Embed Manifest vào Vector DB

**Thời gian: 1.5 tuần**

Sau khi có manifest, em cần embed nó vào vector database để khi user hỏi, hệ thống tìm được models/columns liên quan.

### Em cần đọc trước
- File gốc: `wren-ai-service/src/pipelines/indexing/db_schema.py` - cách index schema
- File gốc: `wren-ai-service/src/web/v1/routers/semantics_preparation.py` - endpoint deploy/index

### Wren AI index thế nào?

Khi deploy, Wren AI chạy pipeline `SemanticsPreparationService.prepare_semantics()`:
1. Validate MDL
2. Chia manifest thành chunks (mỗi table + columns = 1 chunk)
3. Embed mỗi chunk thành vector (dùng model `multilingual-e5-large`, 1024 dimensions)
4. Lưu vào Qdrant với metadata (project_id, type: "TABLE" hoặc "COLUMN")
5. Lưu cả manifest gốc vào document store để dùng lại khi generate SQL

### Việc cần làm

**1. Setup ChromaDB**

Dùng ChromaDB thay Qdrant (cài bằng pip, không cần Docker riêng):
```bash
pip install chromadb openai
```

Tạo `src/indexing/vector_store.py` - wrapper quanh ChromaDB:
- `create_collection(name)` - tạo collection mới (hoặc xoá cũ tạo lại khi re-deploy)
- `upsert_documents(docs, embeddings, metadatas)` - thêm documents
- `search(query_embedding, top_k, filter)` - tìm kiếm

**2. Viết Schema Indexer**

Tạo `src/indexing/schema_indexer.py`:
- Nhận manifest JSON từ Phase 2
- Với mỗi model, tạo 1 document mô tả:
  ```
  Model: orders - "Đơn hàng của khách, mỗi dòng là 1 đơn"
  Columns:
    - order_id (integer): Mã đơn hàng
    - total_amount (decimal): Tổng tiền đơn hàng, đã bao gồm VAT
    - order_date (date): Ngày khách đặt hàng
    - status (string): Trạng thái: pending, completed, cancelled
  Relationships:
    - orders.customer_id -> customers.id (MANY_TO_ONE)
  ```
- Embed document bằng OpenAI `text-embedding-3-small` (hoặc `sentence-transformers` nếu local)
- Lưu vào ChromaDB, kèm metadata: `{"model_name": "orders", "type": "TABLE"}`

Wren AI gốc index chi tiết hơn - nó có riêng collection cho table descriptions, column descriptions, enum values. Em gom lại 1 collection cho đơn giản, sau nâng cấp thì tách ra.

**3. Hash-based re-indexing**

Giống Wren AI gốc dùng `DeployService.createMDLHash()`:
- Khi deploy, tính SHA1 hash của manifest
- So với hash lần deploy trước
- Nếu giống → skip indexing (tiết kiệm tiền embedding)
- Nếu khác → xoá collection cũ, index lại

### Cách test

```python
indexer = SchemaIndexer(manifest, vector_store, embedder)
indexer.index()
# Xong thì test search:
results = vector_store.search("tổng doanh thu", top_k=3)
# Phải trả về model "orders" (vì có column total_amount)
```

### Checklist Phase 3
- [ ] ChromaDB chạy được, tạo/xoá collection OK
- [ ] Embed toàn bộ manifest thành vectors, lưu vào ChromaDB
- [ ] Search "tổng doanh thu" → trả về model orders
- [ ] Search "thông tin khách hàng" → trả về model customers
- [ ] Re-deploy không thay đổi gì → skip indexing (check hash)
- [ ] Re-deploy có thay đổi → re-index thành công

---

## PHASE 4: Retrieval - Tìm Context khi User hỏi

**Thời gian: 1.5 tuần**

Khi user hỏi "tổng doanh thu theo tháng", em cần tìm đúng models/columns liên quan từ vector DB, rồi build thành context cho LLM.

### Em cần đọc trước
- File gốc: `wren-ai-service/src/pipelines/retrieval/db_schema_retrieval.py` - 5-layer retrieval
- File gốc: `wren-ai-service/src/pipelines/retrieval/historical_question.py` - reuse câu hỏi cũ

### Wren AI retrieval phức tạp thế nào?

Gốc có 5 layers (em chỉ cần implement 2 layer đầu, còn lại bonus):

| Layer | Gốc làm gì | Em làm gì |
|-------|------------|-----------|
| 1. Vector Search | Embed câu hỏi → tìm top-K tables từ Qdrant | Tương tự, dùng ChromaDB |
| 2. Column Retrieval | Tìm cụ thể columns liên quan | Tương tự nhưng gom chung collection |
| 3. Enum Retrieval | Tìm giá trị enum (vd: status = 'completed') | Skip trước |
| 4. Keyword Search | BM25 keyword matching | Skip trước |
| 5. BGE Reranker | Rerank kết quả bằng cross-encoder | Skip trước |

### Việc cần làm

**1. Viết `SchemaRetriever`**

Tạo `src/retrieval/schema_retriever.py`:
- Nhận câu hỏi user
- Embed câu hỏi
- Search ChromaDB, lấy top 5 models liên quan
- Với mỗi model tìm được → kéo thêm các models có relationship liên quan
- Trả về list models + columns + relationships dạng text (sẽ nhét vào prompt LLM)

Bước "kéo thêm models có relationship" quan trọng. Ví dụ user hỏi "doanh thu theo khách hàng" → tìm được model `orders` → nhưng cần kéo thêm `customers` vì có relationship.

**2. Build DDL context cho LLM**

Output cuối cùng phải dạng DDL mà LLM hiểu được:

```sql
-- Context cho LLM sinh SQL
CREATE TABLE orders (
  order_id INTEGER,           -- Mã đơn hàng
  total_amount DECIMAL,       -- Tổng tiền đơn hàng, đã bao gồm VAT
  order_date DATE,            -- Ngày khách đặt hàng
  status VARCHAR,             -- Trạng thái: pending, completed, cancelled
  customer_id INTEGER         -- FK -> customers.id
);

CREATE TABLE customers (
  id INTEGER,                 -- PK
  name VARCHAR,               -- Tên đầy đủ khách hàng
  email VARCHAR               -- Email liên hệ
);

-- Relationships:
-- orders.customer_id = customers.id (MANY_TO_ONE)
```

Lưu ý: dùng **tên model** (display name) trong DDL, KHÔNG dùng tên table thật. Khi sinh SQL xong, em sẽ cần 1 bước convert tên model → tên table thật. Đây chính là việc mà wren-engine/Rewriter làm trong bản gốc.

**3. (Bonus) Historical Question Retrieval**

Giống file gốc `historical_question.py`:
- Lưu mỗi cặp (câu hỏi, SQL) thành công vào 1 collection riêng
- Khi có câu hỏi mới → search xem có câu nào giống không (threshold 0.9)
- Nếu có → trả SQL cũ luôn, không cần generate lại
- Nếu không → đưa top 3 câu tương tự nhất làm few-shot examples

### Checklist Phase 4
- [ ] Hỏi "tổng doanh thu" → retrieve được model orders + columns liên quan
- [ ] Hỏi "doanh thu theo khách" → retrieve orders VÀ customers (qua relationship)
- [ ] Build được DDL context string sẵn sàng cho LLM
- [ ] (Bonus) Lưu Q&A history, tìm lại câu tương tự

---

## PHASE 5: SQL Generation + Correction

**Thời gian: 2 tuần**

Đây là phần AI thật sự làm việc. Nhận context từ Phase 4, sinh SQL, validate, sửa nếu lỗi.

### Em cần đọc trước
- File gốc: `wren-ai-service/src/pipelines/generation/sql_generation.py` - prompt engineering
- File gốc: `wren-ai-service/src/pipelines/generation/sql_correction.py` - retry logic
- File gốc: `wren-ai-service/src/pipelines/generation/intent_validation.py` - phân loại intent

### Việc cần làm

**1. Intent Classification**

Trước khi sinh SQL, cần check xem câu hỏi có liên quan đến data không. Wren AI gốc phân loại 5 intents, em làm 2-3 cái:
- `TEXT_TO_SQL` - hỏi về data → sinh SQL
- `GENERAL` - hỏi linh tinh → trả lời "tôi chỉ hỗ trợ hỏi về data"
- `AMBIGUOUS` - câu hỏi mơ hồ → hỏi lại cho rõ

Dùng 1 LLM call đơn giản, gửi kèm danh sách model names để LLM biết scope.

**2. SQL Generator**

Tạo `src/generation/sql_generator.py`:

System prompt cần có:
- Vai trò: "Em là chuyên gia T-SQL cho SQL Server"
- Quy tắc chống hallucinate: "CHỈ dùng tables/columns có trong schema, KHÔNG bịa"
- Syntax rules: "Dùng TOP thay LIMIT, GETDATE() thay NOW(), ISNULL thay COALESCE..."
- Output format: JSON `{"sql": "...", "explanation": "..."}`

User prompt ghép từ:
- DDL context (từ Phase 4)
- Descriptions của columns (giúp LLM hiểu ngữ nghĩa)
- Relationships (giúp LLM biết JOIN thế nào)
- Few-shot SQL samples (nếu có từ history)
- Câu hỏi user

Wren AI gốc còn nhét thêm: enum values, calculated field expressions, metric definitions, user instructions, anti-hallucination rules... Em thêm dần sau.

**3. SQL Name Rewriter**

Đây là bước quan trọng mà nhiều người bỏ quên. LLM sinh SQL dùng **tên model** (display name), nhưng database thật dùng **tên table gốc**.

Ví dụ LLM sinh:
```sql
SELECT orders.total_amount FROM orders
```

Nhưng DB thật cần:
```sql
SELECT tbl_ord.ord_ttl_amt FROM tbl_ord
```

Viết `src/generation/sql_rewriter.py`:
- Parse SQL (dùng `sqlparse` hoặc regex đơn giản)
- Thay tên model → tên table thật
- Thay tên column display → tên column gốc
- Giữ nguyên aliases, functions, conditions

Trong Wren AI gốc, phần này do `wren-engine/ibis-server/app/mdl/rewriter.py` xử lý phức tạp hơn nhiều (dùng Rust engine). Em chỉ cần string replacement cơ bản.

**4. SQL Correction Loop**

Tạo `src/generation/sql_corrector.py` - giống hệt logic gốc:
1. Chạy SQL trên DB thật (sau khi rewrite)
2. Nếu thành công → trả kết quả
3. Nếu lỗi → gửi lại LLM kèm error message, nhờ sửa
4. Retry tối đa 3 lần (Wren AI gốc cũng 3 lần)

Prompt sửa SQL kiểu:
```
SQL này bị lỗi: [SQL]
Error: [error message từ SQL Server]
Schema: [DDL context]
Hãy sửa lại.
```

### Cách test

```python
# Test end-to-end từ câu hỏi → SQL
question = "Top 5 khách hàng có tổng đơn hàng cao nhất"
context = retriever.retrieve(question)
intent = classifier.classify(question)
assert intent == "TEXT_TO_SQL"

result = generator.generate(question, context)
# result.sql = "SELECT TOP 5 c.name, SUM(o.total_amount) as total..."

rewritten = rewriter.rewrite(result.sql, manifest)
# Thay model names → table names thật

final = corrector.validate_and_correct(rewritten, question, context)
assert final.valid == True
assert len(final.result["rows"]) == 5
```

### Checklist Phase 5
- [ ] Intent classifier hoạt động: hỏi data → TEXT_TO_SQL, hỏi linh tinh → GENERAL
- [ ] Generator sinh được SQL từ câu hỏi tiếng Việt
- [ ] SQL Rewriter convert model names → table names thật
- [ ] Corrector retry được khi SQL lỗi (tạo 1 test case SQL sai cố ý)
- [ ] End-to-end: câu hỏi → SQL → kết quả đúng
- [ ] Test ít nhất 10 câu hỏi khác nhau, ghi lại kết quả

---

## PHASE 6: API Server + Pipeline Orchestration

**Thời gian: 1.5 tuần**

Ghép tất cả thành API server hoàn chỉnh.

### Em cần đọc trước
- File gốc: `wren-ai-service/src/web/v1/services/ask.py` - orchestration chính
- File gốc: `wren-ai-service/src/web/v1/routers/ask.py` - API endpoints
- File gốc: `wren-ai-service/src/web/v1/routers/semantics_preparation.py` - deploy endpoint

### Pipeline trong Wren AI gốc

Khi user hỏi, `AskService._ask_task()` chạy qua các bước:
```
understanding → searching → planning → generating → correcting → finished/failed
```

Gốc nó chạy async: POST tạo task → frontend poll mỗi giây để lấy status → cuối cùng GET lấy kết quả. Mình không làm kiểu đó, phức tạp không cần thiết. **Mình làm đồng bộ**: POST gửi câu hỏi → server xử lý xong → trả luôn kết quả trong 1 response. Đơn giản, dễ debug, dễ hiểu.

### Việc cần làm

**1. Ask Pipeline**

Tạo `src/pipelines/ask_pipeline.py` - ghép tất cả:

```
receive_question
    → classify_intent (Phase 5)
    → retrieve_schema (Phase 4)
    → find_similar_history (Phase 4 bonus)
    → generate_sql (Phase 5)
    → rewrite_sql (Phase 5)
    → validate_and_correct (Phase 5)
    → execute_query
    → return result
```

**2. Deploy Pipeline**

Tạo `src/pipelines/deploy_pipeline.py`:

```
read_models_yaml
    → build_manifest (Phase 2)
    → validate_manifest (Phase 2)
    → compute_hash
    → compare_with_last_hash
    → if changed: re-index (Phase 3)
    → save_manifest
```

**3. FastAPI Server**

Endpoints cần có (map với Wren AI gốc):

| Endpoint | Chức năng | Gốc tương ứng |
|----------|----------|----------------|
| `POST /v1/deploy` | Deploy manifest mới, trả luôn kết quả deploy | Gốc: `/v1/semantics-preparations` (async) → mình làm sync |
| `POST /v1/ask` | Hỏi câu hỏi, chờ xử lý xong, trả luôn SQL + data | Gốc: POST tạo task + GET polling → mình gom 1 request |
| `POST /v1/sql/execute` | Chạy SQL trực tiếp | ibis-server `/v2/connector/query` |
| `GET /v1/models` | Xem models đang có | wren-ui models API |

Gốc Wren AI tách `POST /v1/asks` (tạo task) và `GET /v1/asks/{id}/result` (poll kết quả) vì nó cần stream status cho frontend. Mình không cần, 1 endpoint `POST /v1/ask` xử lý hết rồi trả luôn. Frontend gọi 1 phát, chờ response, xong.

**4. Config file**

Tạo `config.yaml` (tham khảo `wren-ai-service/config.staging.yaml`):
```yaml
llm:
  provider: openai           # hoặc ollama
  model: gpt-4o-mini         # hoặc llama3
  api_key: ${OPENAI_API_KEY}
  temperature: 0

embedder:
  provider: openai
  model: text-embedding-3-small

vector_store:
  provider: chromadb
  path: ./chroma_data

database:
  host: ${SQL_SERVER_HOST}
  port: 1433
  name: ${SQL_SERVER_DB}
  user: ${SQL_SERVER_USER}
  password: ${SQL_SERVER_PASS}
```

### Checklist Phase 6
- [ ] `POST /v1/deploy` → đọc models.yaml, build manifest, index vào ChromaDB
- [ ] `POST /v1/ask` → nhận câu hỏi, chạy full pipeline, trả SQL + data
- [ ] `POST /v1/sql/execute` → chạy SQL thẳng trên DB
- [ ] Mọi endpoint trả JSON chuẩn, có error handling
- [ ] Test bằng Postman/curl, ghi lại tất cả test cases

---

## PHASE 7: Frontend

**Thời gian: 2 tuần**

### Lựa chọn

**Option A: Streamlit** - nếu em muốn tập trung backend/AI, làm UI nhanh cho xong.

**Option B: Next.js** - nếu em muốn học full-stack, giống Wren AI gốc hơn. Gốc dùng Next.js + Ant Design + Apollo GraphQL, em dùng Next.js + Tailwind + REST API đơn giản hơn.

### Các trang cần có

**1. Trang Setup** (1 lần đầu)
- Nhập connection string SQL Server
- Test connection
- Hiển thị tables có trong DB

**2. Trang Modeling**
- Hiển thị tables từ DB
- User chọn table → tạo model
- Đặt display name, description cho columns
- Define relationships giữa models
- Nút "Deploy" → gọi `/v1/deploy`

**3. Trang Chat (chính)**
- Input box hỏi câu hỏi
- Hiển thị SQL được sinh ra (syntax highlighted)
- Hiển thị kết quả dạng bảng
- Hiển thị giải thích
- Chat history

### Checklist Phase 7
- [ ] Setup page: kết nối DB, thấy tables
- [ ] Modeling page: tạo models, relationships, deploy
- [ ] Chat page: hỏi → thấy SQL + kết quả
- [ ] Trải nghiệm mượt, có loading state, error messages

---

## PHASE 8: Nâng cấp

**Không deadline - làm khi nào rảnh**

Mấy cái này nếu em muốn đào sâu thêm:

### 8.1 Calculated Fields & Metrics
Cho phép user định nghĩa:
```yaml
calculated_fields:
  - name: profit
    model: order_items
    expression: "unit_price * quantity - cost"
    description: "Lợi nhuận trên mỗi item"

metrics:
  - name: monthly_revenue
    model: orders
    expression: "SUM(total_amount)"
    filters: "status = 'completed'"
    time_grain: month
    description: "Doanh thu hàng tháng từ đơn hoàn thành"
```

### 8.2 Multi-layer Retrieval
Thêm các layer như gốc:
- Column-level retrieval (tách riêng collection cho columns)
- Enum value retrieval (lưu distinct values của cột category/status)
- Keyword search (BM25)
- Reranker (dùng sentence-transformers cross-encoder)

### 8.3 Chart Generation
Wren AI gốc có pipeline `chart_generation` dùng Vega-Lite. Em có thể generate chart spec từ query result.

### 8.4 Conversation Context
Gốc có thread system - câu hỏi sau tham khảo câu trước. "Còn tháng trước thì sao?" → hiểu "tháng trước" là relative với câu trước.

### 8.5 Ollama Support
Thay OpenAI bằng Ollama để chạy local free:
- LLM: Llama 3, Mistral, Qwen
- Embeddings: nomic-embed-text, mxbai-embed-large

---

## File gốc Wren AI - đọc theo thứ tự này

Đọc song song với việc code. Đừng cố đọc hiểu hết rồi mới bắt tay làm - đọc tới đâu làm tới đó.

| Phase | File cần đọc | Tại sao |
|-------|-------------|---------|
| 1 | `wren-engine/ibis-server/app/model/connector.py` | Hiểu cách quản lý DB connection |
| 1 | `wren-engine/ibis-server/app/model/metadata/` | Cách đọc schema từng loại DB |
| 2 | `wren-engine/mcp-server/mdl.schema.json` | MDL schema đầy đủ |
| 2 | `wren-ui/src/apollo/server/mdl/mdlBuilder.ts` | Cách build manifest từ models |
| 2 | `wren-ui/src/apollo/server/services/deployService.ts` | Logic deploy + hash |
| 3 | `wren-ai-service/src/pipelines/indexing/db_schema.py` | Cách embed schema |
| 3 | `wren-ai-service/src/web/v1/routers/semantics_preparation.py` | API deploy/index |
| 4 | `wren-ai-service/src/pipelines/retrieval/db_schema_retrieval.py` | 5-layer retrieval |
| 5 | `wren-ai-service/src/pipelines/generation/sql_generation.py` | Prompt engineering |
| 5 | `wren-ai-service/src/pipelines/generation/sql_correction.py` | Retry logic |
| 5 | `wren-ai-service/src/pipelines/generation/intent_validation.py` | Intent classification |
| 5 | `wren-engine/ibis-server/app/mdl/rewriter.py` | SQL rewriting qua semantic layer |
| 6 | `wren-ai-service/src/web/v1/services/ask.py` | Full pipeline orchestration |
| 6 | `wren-ai-service/config.staging.yaml` | Cách config pipelines |
| 7 | `wren-ui/src/pages/` | Frontend pages reference |

---

## Lời khuyên

- **Đừng cố hoàn hảo phase 1 rồi mới qua phase 2.** Làm đủ xài rồi tiến tiếp. Quay lại refactor sau.
- **Log hết.** Mỗi bước trong pipeline, log ra: input gì, output gì, mất bao lâu. Debug không có log thì khóc.
- **Test case quan trọng hơn code.** Viết sẵn 20 câu hỏi + expected SQL. Mỗi lần thay đổi gì chạy lại hết 20 câu xem có regression không.
- **Đọc code gốc Wren AI trước khi code.** Đừng tự sáng tạo khi người ta đã giải quyết rồi. Đọc hiểu approach của họ, rồi implement bản đơn giản.
- **Database mẫu phải có data đủ phức tạp.** Vài trăm dòng, có NULL values, có nhiều loại data type, có relationships phức tạp. Text-to-SQL dễ trên data sạch, khó trên data thật.
