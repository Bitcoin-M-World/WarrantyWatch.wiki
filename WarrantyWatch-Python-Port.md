## WarrantyWatch Python Port – Project Overview

#### What WarrantyWatch Does

WarrantyWatch is a cryptocurrency mining hardware warranty checker for mining farm operators and hosting companies. It answers a simple question at scale: **“What is the warranty status of all my miners across different manufacturers?”**

It:

- Processes large Excel inventories of miner serial numbers
- Looks up warranty data against multiple manufacturer systems
- Outputs an enriched Excel file with warranty status and related metadata

---

### Core Functionality

#### 1. Input Processing

- **Supported input**: Excel `.xlsx` files containing miner serial numbers.
- **Serial column detection**:
  - Auto-detects the serial column by:
    - Pattern matching (e.g. `[A-Z0-9]{17,33}`)
    - Header text search (e.g. headers containing “serial”).
- **Resume capability**:
  - Can continue from where a previous run left off by comparing input vs. already-processed rows in the output.

#### 2. Warranty Lookup

Queries different manufacturer endpoints or logic to obtain warranty expiration dates.

Supported manufacturers and approaches:

- **Bitmain (Antminer)**
  - Method: `GET`
  - Endpoint:  
    `https://shop-repair.bitmain.com/api/warranty/getWarranty?serialNumber={serial}`
  - Response: JSON  
  - Notes: Requires specific headers (User-Agent, Referer, etc.).

- **Whatsminer**
  - Method: `GET`
  - Endpoint:  
    `https://www.whatsminer.com/renren-fast/app/RepairWorkOrder/warranty?str={serial}&lang=en_US`
  - Response: JSON  
  - Notes: Requires specific headers.

- **Canaan (Avalon)**
  - Method: `POST` (form-encoded)
  - Endpoint:  
    `https://www.canaan.io/?do_action=action.supports_v2_sn_product_info`
  - Response: JSON  
  - Body format (example):  
    `&list[0][SN]={serial}&list[0][Symptom]=&list[0][Remark]=`

- **Alpha Miner**
  - No public API; warranty is **calculated from the serial format**.
  - Pattern example:  
    `[A-Z0-9]{6}[A-Z]{2,5}([2-3][0-9])([0-5][0-9])[0-9]{7,11}`
  - Year/week encoded in the serial → warranty end date = production week + 6 months (logic encapsulated in a calculator).

#### 3. Output Generation

- Writes a **new Excel file** preserving all original data and formatting.
- Appends additional columns:
  - Warranty expiration date
  - (In "Auto" mode) detected miner type (e.g. Antminer, Whatsminer, Canaan, Alpha Miner).
- Uses the same layout as the input file, with extra columns added at the end.

#### 4. User Interface (Original Java Version)

The original Java implementation uses a Swing GUI with:

- File picker for **input** Excel file
- File picker for **output** Excel file
- Dropdown to select miner type:
  - Antminer, Whatsminer, Canaan, Alpha Miner, or **Auto** detection
- Progress bar and status messages
- Start / Cancel controls

In the Python port this is reimagined as a web UI, but the user flow is the same:

1. Upload Excel file  
2. Choose miner type or “Auto”  
3. Run warranty check  
4. Download enriched Excel file

---

### Technical Details

#### API Endpoints (Summary)

| Manufacturer | Method | Endpoint                                                                                                              | Response | Notes                                        |
|-------------|--------|------------------------------------------------------------------------------------------------------------------------|----------|----------------------------------------------|
| Bitmain     | GET    | `https://shop-repair.bitmain.com/api/warranty/getWarranty?serialNumber={serial}`                                      | JSON     | Requires specific headers                    |
| Whatsminer  | GET    | `https://www.whatsminer.com/renren-fast/app/RepairWorkOrder/warranty?str={serial}&lang=en_US`                         | JSON     | Requires specific headers                    |
| Canaan      | POST   | `https://www.canaan.io/?do_action=action.supports_v2_sn_product_info`                                                 | JSON     | Form-encoded body with `list[0][SN]={serial}` |
| Alpha Miner | N/A    | N/A                                                                                                                    | N/A      | Warranty computed from serial pattern        |

#### Rate Limiting Handling

- Detects HTTP `429 Too Many Requests`.
- Reads `Retry-After` header when present.
- Uses **exponential backoff**:
  - Example defaults:
    - ~4 seconds for Bitmain
    - ~500 ms for others
- Retries until a successful response or a defined failure condition.

#### Serial Number Detection

- **Pattern-based detection**:
  - Generic miner serials, e.g. `[A-Z0-9]{17,33}`.
  - Alpha Miner–specific pattern for internal calculation.
- **Header-based detection**:
  - Searches for column headers containing “serial”.
- **Validation per manufacturer**:
  - Some manufacturers may have extra constraints, which can be encapsulated in per‑maker validators.

#### Excel Processing

- Reads and writes `.xlsx` files.
- Goals:
  - Preserve:
    - Original columns
    - Cell values
    - Styles / formatting where practical
  - Append:
    - Warranty expiration column
    - Miner type column (for Auto mode)
- Supports **resume**:
  - Compares serials in input vs. existing output file
  - Skips already processed rows and continues from the remainder

---

### Python Port – High-Level Architecture

> This is a general architectural plan for a Python/FastAPI implementation, not tied to any specific existing code.

#### Proposed Tech Stack

- **Language / Framework**
  - Python 3.13+
  - FastAPI (backend + API)
  - Jinja2 templates (server-side HTML rendering)
- **Excel Handling**: `openpyxl`
- **HTTP Requests**: `requests`
- **Date / Week Calculations**: e.g. `isoweek` or built-in date utilities
- **Server**: Uvicorn (ASGI)

#### Suggested Project Layout

```text
warrantywatch-python/
├── app/
│   ├── __init__.py
│   ├── main.py          # FastAPI app & routes (upload, status, download)
│   ├── models.py        # Enums / Pydantic models / dataclasses
│   ├── api_clients.py   # Manufacturer-specific warranty clients
│   ├── excel_handler.py # Excel read/write & resume logic
│   ├── serial_parser.py # Serial detection & validation
│   └── templates/
│       ├── base.html    # Base layout
│       ├── index.html   # Upload form + parameters
│       └── results.html # Results / download page
├── static/
│   └── style.css        # Simple styling
├── uploads/             # Temporary file storage
├── requirements.txt
└── README.md
```

---

### Key Components (Conceptual)

#### 1. Data Models (`models.py`)

- **MinerType** enum:
  - `BITMAIN`, `WHATSMINER`, `CANAAN`, `ALPHAMINER`, `AUTO`
- **WarrantyDetails** dataclass / Pydantic model, with fields such as:
  - `serial_number`
  - `miner_type`
  - `warranty_end_date`
  - `raw_response` (optional debug)
  - `status` (success/error)
  - `error_message` (if lookup fails)
- Optional response models for each manufacturer’s JSON shape.

#### 2. API Clients (`api_clients.py`)

Encapsulated clients per manufacturer:

- `BitmainClient`
  - GET call with custom headers
  - JSON parsing, status checks, rate limiting
- `WhatsminerClient`
  - Similar GET pattern with its own response structure
- `CanaanClient`
  - POST form-encoded body
  - Response parsing and error handling
- `AlphaMinerCalculator`
  - No HTTP calls: uses regex + date calculation based on serial pattern

All clients can share base logic for:

- Rate limiting / retry policy
- Logging and error handling

#### 3. Excel Handler (`excel_handler.py`)

- `read_serial_numbers(file_path, miner_type)`:
  - Opens the uploaded `.xlsx`
  - Detects the serial column (pattern + header)
  - Returns list of serials + row metadata (e.g. row index)
- `write_warranty_results(input_file, output_file, results)`:
  - Copies original sheet(s)
  - Appends new columns (warranty date, miner type, status)
  - Preserves existing formatting where possible
- `check_resume_point(input_file, output_file)`:
  - Compares existing serials in the output
  - Determines where processing can safely resume

#### 4. Serial Parser (`serial_parser.py`)

- Responsible for:
  - Pattern-based serial detection
  - Header-based detection
  - Manufacturer-specific validation
- In AUTO mode, can attempt to infer manufacturer from serial shape.

#### 5. Web Interface (`main.py` + templates)

- **Typical routes**:
  - `GET /` – Main page with upload form
  - `POST /upload` – Accepts Excel upload + miner type selection
  - `GET /status/{job_id}` – Optional progress endpoint
  - `GET /download/{job_id}` – Download processed Excel
- **UI flow**:
  1. User uploads Excel and selects miner type (or AUTO)
  2. Server stores file in `uploads/` and starts background processing
  3. User sees progress (polling or WebSocket)
  4. When complete, a link is provided to download the enriched Excel

Background processing can be implemented with:

- FastAPI `BackgroundTasks`, or
- A dedicated queue system (Celery, RQ, etc.) if needed later.

---