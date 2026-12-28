# Oracle Database Reference (Generic)

> Generic reference for header/detail transaction applications on Oracle (tables, indexes, views, comments, packages, ORDS). Object names use the neutral prefix `APP_`; replace it with your application prefix.
> **Security note:** this file contains no endpoint URLs, host/instance names, keys, tokens, passwords or real e-mail IDs. Secrets are referred to by constant name only. ORDS URLs use `{{ORDS_BASE_URL}}`. Sample e-mails use `zz.xx@yee.com`.
> **Status legend:** `[ADDED]` = proposed by this review, not in the source files yet. `[FIX]` = correction of an issue found in the source files.

## 1. Object Inventory

| Type | Objects |
|---|---|
| Sequences | 8 transaction sequences (section 4) + visitor sequences (section 11) |
| Tables | 11 transaction tables (section 5) + `FS_USED_TOKEN_T` (section 9) |
| Views | 11 (section 7) |
| Packages | `APP_REF_NUMBER_PKG`, `APP_CATEGORY_SETUP_PKG`, `APP_HAZARD_SETUP_PKG`, `APP_PAYMENT_PKG`, `APP_PKG`, `APP_ATTACHMENT_PKG`, `APP_VALIDATION_PKG`, `FS_SECURITY_PKG`, `FS_PORTAL_UTILITY_PKG`, `APP_VISITOR_PKG` |
| ORDS modules | `AppCategorySetup`, `AppHazardSetup`, `AppPayment`, `App`, `AppAttachment` |
| External dependencies (not in source files) | `APP_UTILITY_PKG` (lookups), `FS_LOOKUP_VALUES_V`, `FS_SUPPLIER_SITE_STG_T`, `FS_SUPPLIER_USER_STG_T`, `APP_SECURITY_PKG` (visitor package) |

## 2. Deployment Order

1. Sequences (section 4)
2. `APP_REF_COUNTER_T`, `APP_REF_NUMBER_PKG`
3. Tables in order: category hdr, category dtl, hazard, payment hdr, payment dtl, request hdr, request dtl, attachment
4. Indexes, then views, then `COMMENT ON` statements
5. `FS_SECURITY_PKG`, `FS_PORTAL_UTILITY_PKG` (+ `FS_USED_TOKEN_T`)
6. Business packages: category, hazard, payment, request, attachment, validation
7. ORDS modules (`ORDS.ENABLE_SCHEMA` first, endpoints per environment through `{{ORDS_BASE_URL}}`)

## 3. Data Model

```
APP_CATEGORY_SETUP_HDR_T 1--n APP_CATEGORY_SETUP_DTL_T
APP_HAZARD_SETUP_T            (standalone master)
APP_PAYMENT_HDR_T        1--n APP_PAYMENT_DTL_T
APP_PAYMENT_HDR_T        1--1 APP_HDR_T          (FK APP_HDR_PAY_FK)
APP_HDR_T                1--n APP_DTL_T
APP_HDR_T                1--n APP_ATTACHMENT_T   (TRANSACTION_ID = TXN_HDR_ID, no FK)
APP_REF_COUNTER_T                  (yearly numbering for payment / request references)
```

Business flow: Category setup -> Payment (lines, total) -> request (header and lines are copied from the payment, required-document placeholders are created) -> attachments -> validation -> approval workflow.

## 4. Sequences

```sql
CREATE SEQUENCE app_category_setup_hdr_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
CREATE SEQUENCE app_category_setup_dtl_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
CREATE SEQUENCE app_hazard_setup_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
CREATE SEQUENCE app_payment_hdr_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
CREATE SEQUENCE app_payment_dtl_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
CREATE SEQUENCE app_hdr_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
CREATE SEQUENCE app_dtl_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
CREATE SEQUENCE app_attachment_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
```

## 5. Tables

All tables except `APP_REF_COUNTER_T` and the attachment table carry the standard WHO columns: `CREATED_BY`, `CREATION_DATE`, `LAST_UPDATED_BY`, `LAST_UPDATED_DATE`, `LAST_UPDATED_LOGIN`.

### APP_REF_COUNTER_T

Yearly running-number counter, one row per application code and year (used by APP_REF_NUMBER_PKG).

```sql
CREATE TABLE app_ref_counter_t (
    appl_code                      VARCHAR2(60) NOT NULL,
    ref_year                       NUMBER(4) NOT NULL,
    last_number                    NUMBER NOT NULL,
    CONSTRAINT app_ref_counter_pk PRIMARY KEY (appl_code, ref_year)
);
```

### APP_CATEGORY_SETUP_HDR_T

Material category setup - header (one row per material category).

```sql
CREATE TABLE app_category_setup_hdr_t (
    category_setup_hdr_id          NUMBER NOT NULL,
    object_version_number          NUMBER DEFAULT 0 NOT NULL,
    material_category_code         VARCHAR2(300) NOT NULL,
    material_category_name         VARCHAR2(300) NOT NULL,
    description                    VARCHAR2(300),
    active_flag                    VARCHAR2(1) DEFAULT 'Y',
    created_by                     VARCHAR2(250) NOT NULL,
    creation_date                  DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                VARCHAR2(250) NOT NULL,
    last_updated_date              DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login             VARCHAR2(250) NOT NULL,
    CONSTRAINT app_cat_hdr_pk PRIMARY KEY (category_setup_hdr_id),
    CONSTRAINT app_cat_hdr_act_ck CHECK (active_flag IN ('Y', 'N'))
);
```

### APP_CATEGORY_SETUP_DTL_T

Material category setup - lines (products and amounts of a category).

```sql
CREATE TABLE app_category_setup_dtl_t (
    category_setup_dtl_id          NUMBER NOT NULL,
    category_setup_hdr_id          NUMBER NOT NULL,
    product_code                   VARCHAR2(300) NOT NULL,
    product_name                   VARCHAR2(300) NOT NULL,
    product_amount                 NUMBER(18,3) NOT NULL,
    description                    VARCHAR2(300),
    active_flag                    VARCHAR2(1) DEFAULT 'Y',
    created_by                     VARCHAR2(250) NOT NULL,
    creation_date                  DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                VARCHAR2(250) NOT NULL,
    last_updated_date              DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login             VARCHAR2(250) NOT NULL,
    CONSTRAINT app_cat_dtl_pk PRIMARY KEY (category_setup_dtl_id),
    CONSTRAINT app_cat_dtl_fk FOREIGN KEY (category_setup_hdr_id) REFERENCES app_category_setup_hdr_t (category_setup_hdr_id),
    CONSTRAINT app_cat_dtl_act_ck CHECK (active_flag IN ('Y', 'N')),
    CONSTRAINT app_cat_dtl_amt_ck CHECK (product_amount >= 0)
);
```

### APP_HAZARD_SETUP_T

Hazard classification setup (master list).

```sql
CREATE TABLE app_hazard_setup_t (
    hazard_setup_id                NUMBER NOT NULL,
    object_version_number          NUMBER DEFAULT 0,
    hazard_classification          VARCHAR2(500) NOT NULL,
    description                    VARCHAR2(300),
    active_flag                    VARCHAR2(1) DEFAULT 'Y',
    created_by                     VARCHAR2(250) NOT NULL,
    creation_date                  DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                VARCHAR2(250) NOT NULL,
    last_updated_date              DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login             VARCHAR2(250) NOT NULL,
    CONSTRAINT app_hazard_pk PRIMARY KEY (hazard_setup_id),
    CONSTRAINT app_hazard_act_ck CHECK (active_flag IN ('Y', 'N'))
);
```

### APP_PAYMENT_HDR_T

Payment - header (fee request raised by a supplier before the request).

```sql
CREATE TABLE app_payment_hdr_t (
    txn_payment_hdr_id            NUMBER NOT NULL,
    object_version_number          NUMBER DEFAULT 0 NOT NULL,
    txn_payment_ref_number        VARCHAR2(120) NOT NULL,
    request_date                   DATE NOT NULL,
    material_category_code         VARCHAR2(300) NOT NULL,
    material_category_name         VARCHAR2(300) NOT NULL,
    status_id                      NUMBER NOT NULL,
    requester_guid                 VARCHAR2(300) NOT NULL,
    requester_name                 VARCHAR2(250),
    cr_number                      VARCHAR2(120),
    supplier_id                    NUMBER NOT NULL,
    supplier_number                VARCHAR2(120) NOT NULL,
    supplier_name                  VARCHAR2(250),
    supplier_email_id              VARCHAR2(120),
    supplier_type                  VARCHAR2(120),
    previous_expiry_date           DATE,
    new_expiry_date                DATE,
    renewal_eligible_date          DATE,
    no_of_line                     NUMBER DEFAULT 0,
    total_amount                   NUMBER DEFAULT 0,
    description                    VARCHAR2(300),
    payment_status                 VARCHAR2(30),
    payment_transaction_id         VARCHAR2(120),
    payment_date                   TIMESTAMP(6),
    payment_mode                   VARCHAR2(30),
    ar_receipt_number              VARCHAR2(120),
    integration_receipt_status     VARCHAR2(30),
    integration_receipt_error_msg  VARCHAR2(4000),
    created_by                     VARCHAR2(250) NOT NULL,
    creation_date                  DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                VARCHAR2(250) NOT NULL,
    last_updated_date              DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login             VARCHAR2(250) NOT NULL,
    CONSTRAINT app_pay_hdr_pk PRIMARY KEY (txn_payment_hdr_id)
);
```

### APP_PAYMENT_DTL_T

Payment - lines (products and amounts to be paid).

```sql
CREATE TABLE app_payment_dtl_t (
    txn_payment_dtl_id            NUMBER NOT NULL,
    txn_payment_hdr_id            NUMBER NOT NULL,
    product_code                   VARCHAR2(300) NOT NULL,
    product_name                   VARCHAR2(300) NOT NULL,
    product_amount                 NUMBER NOT NULL,
    created_by                     VARCHAR2(250) NOT NULL,
    creation_date                  DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                VARCHAR2(250) NOT NULL,
    last_updated_date              DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login             VARCHAR2(250) NOT NULL,
    CONSTRAINT app_pay_dtl_pk PRIMARY KEY (txn_payment_dtl_id),
    CONSTRAINT app_pay_dtl_fk FOREIGN KEY (txn_payment_hdr_id) REFERENCES app_payment_hdr_t (txn_payment_hdr_id),
    CONSTRAINT app_pay_dtl_amt_ck CHECK (product_amount >= 0)
);
```

### APP_HDR_T

request - header (one request per payment header).

```sql
CREATE TABLE app_hdr_t (
    txn_hdr_id                    NUMBER NOT NULL,
    object_version_number          NUMBER DEFAULT 0 NOT NULL,
    txn_reference_number          VARCHAR2(120) NOT NULL,
    txn_payment_hdr_id            NUMBER NOT NULL,
    txn_payment_ref_number        VARCHAR2(120) NOT NULL,
    request_date                   DATE NOT NULL,
    status_id                      NUMBER NOT NULL,
    document_status                VARCHAR2(250),
    requester_guid                 VARCHAR2(300) NOT NULL,
    requester_name                 VARCHAR2(250),
    cr_number                      VARCHAR2(120),
    supplier_id                    NUMBER NOT NULL,
    supplier_number                VARCHAR2(120) NOT NULL,
    supplier_name                  VARCHAR2(250),
    supplier_email_id              VARCHAR2(250),
    country_registration           VARCHAR2(250),
    primary_contact_person_name    VARCHAR2(250),
    primary_contact_email_id       VARCHAR2(250),
    primary_contact_number         VARCHAR2(250),
    qty_manage_cert                VARCHAR2(250),
    txn_request_type              VARCHAR2(250),
    material_category_code         VARCHAR2(300),
    material_category_name         VARCHAR2(300),
    model_number                   VARCHAR2(300),
    manufacture_orgin              VARCHAR2(300),
    app_standards                  VARCHAR2(300),
    hazard_classification          VARCHAR2(500),
    tracker_reviewer               VARCHAR2(300),
    description                    VARCHAR2(500),
    accuracy_accept                VARCHAR2(10),
    authenticity_accept            VARCHAR2(10),
    audit_access_accept            VARCHAR2(10),
    app_terms_accept               VARCHAR2(10),
    authorized_sign_name           VARCHAR2(120),
    designation                    VARCHAR2(120),
    additional_remarks             VARCHAR2(500),
    attribute1                     VARCHAR2(250),
    attribute2                     VARCHAR2(250),
    attribute3                     VARCHAR2(250),
    attribute4                     VARCHAR2(250),
    attribute5                     VARCHAR2(250),
    attribute6                     VARCHAR2(250),
    current_stage_no               NUMBER,
    created_by                     VARCHAR2(250) NOT NULL,
    creation_date                  DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                VARCHAR2(250) NOT NULL,
    last_updated_date              DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login             VARCHAR2(250) NOT NULL,
    CONSTRAINT app_hdr_pk PRIMARY KEY (txn_hdr_id),
    CONSTRAINT app_hdr_pay_fk FOREIGN KEY (txn_payment_hdr_id) REFERENCES app_payment_hdr_t (txn_payment_hdr_id)
);
```

### APP_DTL_T

request - lines (copied from the payment lines when the request is created).

```sql
CREATE TABLE app_dtl_t (
    txn_dtl_id                    NUMBER NOT NULL,
    txn_hdr_id                    NUMBER NOT NULL,
    product_code                   VARCHAR2(300) NOT NULL,
    product_name                   VARCHAR2(300) NOT NULL,
    product_amount                 NUMBER NOT NULL,
    description                    VARCHAR2(500),
    created_by                     VARCHAR2(250) NOT NULL,
    creation_date                  DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                VARCHAR2(250) NOT NULL,
    last_updated_date              DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login             VARCHAR2(250) NOT NULL,
    CONSTRAINT app_dtl_pk PRIMARY KEY (txn_dtl_id),
    CONSTRAINT app_dtl_fk FOREIGN KEY (txn_hdr_id) REFERENCES app_hdr_t (txn_hdr_id),
    CONSTRAINT app_dtl_amt_ck CHECK (product_amount >= 0)
);
```

### APP_ATTACHMENT_T

request attachments - required-document placeholders and source files / URLs / text.

```sql
CREATE TABLE app_attachment_t (
    document_id                    NUMBER NOT NULL,
    object_version_num             NUMBER DEFAULT 0 NOT NULL,
    document_name                  VARCHAR2(240),
    document_category              VARCHAR2(240),
    document_type                  VARCHAR2(240),
    description                    VARCHAR2(240),
    document_file                  BLOB,
    file_size                      NUMBER,
    mime_type                      VARCHAR2(100),
    type                           VARCHAR2(120),
    url                            VARCHAR2(1000),
    title                          VARCHAR2(120),
    appl_code                      VARCHAR2(60),
    transaction_id                 NUMBER,
    reference_type                 VARCHAR2(50),
    reference_id                   NUMBER,
    storage_path                   VARCHAR2(250),
    status_id                      NUMBER,
    additional_info                CLOB,
    created_by                     VARCHAR2(64),
    created_date                   TIMESTAMP(6) DEFAULT SYSTIMESTAMP,
    last_updated_by                VARCHAR2(64),
    last_updated_date              TIMESTAMP(6) DEFAULT SYSTIMESTAMP,
    last_updated_login             VARCHAR2(64),
    reference_line_code            VARCHAR2(250),
    reference_line_desc            VARCHAR2(500),
    CONSTRAINT app_att_pk PRIMARY KEY (document_id)
);
```

> The DDL above is the target definition rebuilt from the package code (columns the packages read and write). Datatype lengths for columns the source files did not declare are taken from the column usage; compare with the live schema before running on an existing database (`SELECT column_name, data_type, data_length FROM user_tab_columns WHERE table_name = '<TABLE>'`).

## 6. Indexes

```sql
CREATE UNIQUE INDEX app_cat_hdr_u1 ON app_category_setup_hdr_t (UPPER(TRIM(material_category_code)));  -- Category code is unique
CREATE UNIQUE INDEX app_cat_dtl_u1 ON app_category_setup_dtl_t (category_setup_hdr_id, UPPER(TRIM(product_code)));  -- One product code once per category
CREATE INDEX app_cat_dtl_n1 ON app_category_setup_dtl_t (category_setup_hdr_id);  -- FK lookup
CREATE UNIQUE INDEX app_hazard_u1 ON app_hazard_setup_t (UPPER(TRIM(hazard_classification)));  -- Hazard classification is unique
CREATE UNIQUE INDEX app_pay_hdr_u1 ON app_payment_hdr_t (UPPER(TRIM(txn_payment_ref_number)));  -- Payment reference is unique
CREATE INDEX app_pay_hdr_n1 ON app_payment_hdr_t (supplier_id);  -- Search by supplier
CREATE INDEX app_pay_hdr_n2 ON app_payment_hdr_t (status_id);  -- Search by status
CREATE INDEX app_pay_hdr_n3 ON app_payment_hdr_t (requester_guid);  -- Search by requester
CREATE INDEX app_pay_hdr_n4 ON app_payment_hdr_t (request_date);  -- Search by date
CREATE UNIQUE INDEX app_pay_dtl_u1 ON app_payment_dtl_t (txn_payment_hdr_id, UPPER(TRIM(product_code)));  -- One product code once per payment (also covers the FK)
CREATE UNIQUE INDEX app_hdr_u1 ON app_hdr_t (UPPER(TRIM(txn_reference_number)));  -- Request reference is unique
CREATE INDEX app_hdr_n1 ON app_hdr_t (supplier_id);  -- Search by supplier
CREATE INDEX app_hdr_n2 ON app_hdr_t (status_id);  -- Search by status
CREATE INDEX app_hdr_n3 ON app_hdr_t (requester_guid);  -- Search by requester
CREATE INDEX app_hdr_n4 ON app_hdr_t (request_date);  -- Search by date
CREATE INDEX app_hdr_n5 ON app_hdr_t (txn_payment_hdr_id);  -- FK lookup
CREATE UNIQUE INDEX app_dtl_u1 ON app_dtl_t (txn_hdr_id, UPPER(TRIM(product_code)));  -- One product code once per request (also covers the FK)
CREATE INDEX app_att_n1 ON app_attachment_t (transaction_id);  -- Attachments of a request
CREATE INDEX app_att_n2 ON app_attachment_t (reference_id);  -- Attachments by reference

-- [ADDED] proposed
CREATE UNIQUE INDEX app_hdr_u2 ON app_hdr_t (txn_payment_hdr_id);  -- Enforces 1 payment : 1 request in the database (package only checks it)
CREATE INDEX app_att_n3 ON app_attachment_t (transaction_id, reference_line_code);  -- Matching an upload to its required-document row
```

## 7. Views

| View | Based on | Notes |
|---|---|---|
| `APP_CATEGORY_SETUP_HDR_V` | category hdr | adds `LINE_COUNT` (number of lines) |
| `APP_CATEGORY_SETUP_DTL_V` | category dtl + hdr | adds header category code and name |
| `APP_HAZARD_SETUP_V` | hazard | all columns |
| `APP_PAYMENT_HDR_V` | payment hdr | adds `STATUS_CODE`, `STATUS_NAME` via `APP_UTILITY_PKG` lookups. **[FIX]** terminate with `;` (missing in the source) |
| `APP_PAYMENT_DTL_V` | payment dtl + hdr | adds payment reference and header columns |
| `APP_HDR_V` | request hdr | all columns, plus status code/name (keep in line with the cursor columns of `get_data`) |
| `APP_DTL_V` | request dtl + hdr | adds request reference |
| `APP_ATTACHMENT_V` | attachment | all columns except `DOCUMENT_FILE` (BLOB). **[FIX]** add `REFERENCE_LINE_CODE`, `REFERENCE_LINE_DESC` |

Pattern (example, payment header view):

```sql
CREATE OR REPLACE VIEW app_payment_hdr_v AS
SELECT h.*,
       app_utility_pkg.get_lookup_value_code(h.status_id) AS status_code,
       app_utility_pkg.get_lookup_value_name(h.status_id) AS status_name
  FROM app_payment_hdr_t h;   -- terminator was missing in the source file
```

Attachment view fix:

```sql
CREATE OR REPLACE VIEW app_attachment_v AS
SELECT document_id, object_version_num, document_name, document_category, document_type,
       description, file_size, mime_type, type, url, title, appl_code, transaction_id,
       reference_type, reference_id, storage_path, status_id, additional_info,
       reference_line_code, reference_line_desc,                     -- [FIX] added
       created_by, created_date, last_updated_by, last_updated_date, last_updated_login
  FROM app_attachment_t;
```

> Check the exact view bodies against the live database: the helper function names in `APP_UTILITY_PKG` were not in the source files (the packages call `get_lookup_value_id/code/name`).

## 8. Column and Table Comments

None of the source files contains `COMMENT ON` statements. These are generated from the column definitions.

```sql
COMMENT ON TABLE app_ref_counter_t IS 'Yearly running-number counter, one row per application code and year (used by APP_REF_NUMBER_PKG)';
COMMENT ON COLUMN app_ref_counter_t.appl_code IS 'Application code, e.g. PAYMENT or REQUEST (stored upper case)';
COMMENT ON COLUMN app_ref_counter_t.ref_year IS 'Calendar year in local time (<Region/City>); the number restarts each year';
COMMENT ON COLUMN app_ref_counter_t.last_number IS 'Last number issued for this application code and year';

COMMENT ON TABLE app_category_setup_hdr_t IS 'Material category setup - header (one row per material category)';
COMMENT ON COLUMN app_category_setup_hdr_t.category_setup_hdr_id IS 'Primary key (sequence APP_CATEGORY_SETUP_HDR_S)';
COMMENT ON COLUMN app_category_setup_hdr_t.object_version_number IS 'Optimistic lock counter, +1 on every update';
COMMENT ON COLUMN app_category_setup_hdr_t.material_category_code IS 'Material category code, unique ignoring case and spaces';
COMMENT ON COLUMN app_category_setup_hdr_t.material_category_name IS 'Material category name';
COMMENT ON COLUMN app_category_setup_hdr_t.description IS 'Free-text description';
COMMENT ON COLUMN app_category_setup_hdr_t.active_flag IS 'Active flag: Y = active, N = inactive';
COMMENT ON COLUMN app_category_setup_hdr_t.created_by IS 'User who created the record (login e-mail ID)';
COMMENT ON COLUMN app_category_setup_hdr_t.creation_date IS 'Date and time the record was created';
COMMENT ON COLUMN app_category_setup_hdr_t.last_updated_by IS 'User who last updated the record';
COMMENT ON COLUMN app_category_setup_hdr_t.last_updated_date IS 'Date and time the record was last updated';
COMMENT ON COLUMN app_category_setup_hdr_t.last_updated_login IS 'Login of the user who last updated the record';

COMMENT ON TABLE app_category_setup_dtl_t IS 'Material category setup - lines (products and amounts of a category)';
COMMENT ON COLUMN app_category_setup_dtl_t.category_setup_dtl_id IS 'Primary key (sequence APP_CATEGORY_SETUP_DTL_S)';
COMMENT ON COLUMN app_category_setup_dtl_t.category_setup_hdr_id IS 'Parent header ID (FK to APP_CATEGORY_SETUP_HDR_T)';
COMMENT ON COLUMN app_category_setup_dtl_t.product_code IS 'Product code, unique within the category ignoring case and spaces';
COMMENT ON COLUMN app_category_setup_dtl_t.product_name IS 'Product name';
COMMENT ON COLUMN app_category_setup_dtl_t.product_amount IS 'Product fee amount, 3 decimals, must be >= 0';
COMMENT ON COLUMN app_category_setup_dtl_t.description IS 'Free-text description';
COMMENT ON COLUMN app_category_setup_dtl_t.active_flag IS 'Active flag: Y = active, N = inactive';
COMMENT ON COLUMN app_category_setup_dtl_t.created_by IS 'User who created the record (login e-mail ID)';
COMMENT ON COLUMN app_category_setup_dtl_t.creation_date IS 'Date and time the record was created';
COMMENT ON COLUMN app_category_setup_dtl_t.last_updated_by IS 'User who last updated the record';
COMMENT ON COLUMN app_category_setup_dtl_t.last_updated_date IS 'Date and time the record was last updated';
COMMENT ON COLUMN app_category_setup_dtl_t.last_updated_login IS 'Login of the user who last updated the record';

COMMENT ON TABLE app_hazard_setup_t IS 'Hazard classification setup (master list)';
COMMENT ON COLUMN app_hazard_setup_t.hazard_setup_id IS 'Primary key (sequence APP_HAZARD_SETUP_S)';
COMMENT ON COLUMN app_hazard_setup_t.object_version_number IS 'Optimistic lock counter, +1 on every update';
COMMENT ON COLUMN app_hazard_setup_t.hazard_classification IS 'Hazard classification, unique ignoring case and spaces';
COMMENT ON COLUMN app_hazard_setup_t.description IS 'Free-text description';
COMMENT ON COLUMN app_hazard_setup_t.active_flag IS 'Active flag: Y = active, N = inactive';
COMMENT ON COLUMN app_hazard_setup_t.created_by IS 'User who created the record (login e-mail ID)';
COMMENT ON COLUMN app_hazard_setup_t.creation_date IS 'Date and time the record was created';
COMMENT ON COLUMN app_hazard_setup_t.last_updated_by IS 'User who last updated the record';
COMMENT ON COLUMN app_hazard_setup_t.last_updated_date IS 'Date and time the record was last updated';
COMMENT ON COLUMN app_hazard_setup_t.last_updated_login IS 'Login of the user who last updated the record';

COMMENT ON TABLE app_payment_hdr_t IS 'Payment - header (fee request raised by a supplier before the request)';
COMMENT ON COLUMN app_payment_hdr_t.txn_payment_hdr_id IS 'Primary key (sequence APP_PAYMENT_HDR_S)';
COMMENT ON COLUMN app_payment_hdr_t.object_version_number IS 'Optimistic lock counter, +1 on every update';
COMMENT ON COLUMN app_payment_hdr_t.txn_payment_ref_number IS 'System generated reference <PFX>-PAY-<year>-<6 digit running number>';
COMMENT ON COLUMN app_payment_hdr_t.request_date IS 'Date the payment request was raised';
COMMENT ON COLUMN app_payment_hdr_t.material_category_code IS 'Material category code (from category setup)';
COMMENT ON COLUMN app_payment_hdr_t.material_category_name IS 'Material category name (from category setup)';
COMMENT ON COLUMN app_payment_hdr_t.status_id IS 'Status lookup value ID (lookup type PAYMENT_STATUS); DRAFT on create';
COMMENT ON COLUMN app_payment_hdr_t.requester_guid IS 'GUID of the requesting user';
COMMENT ON COLUMN app_payment_hdr_t.requester_name IS 'Name of the requesting user';
COMMENT ON COLUMN app_payment_hdr_t.cr_number IS 'Supplier commercial registration (CR) number';
COMMENT ON COLUMN app_payment_hdr_t.supplier_id IS 'Supplier ID';
COMMENT ON COLUMN app_payment_hdr_t.supplier_number IS 'Supplier number';
COMMENT ON COLUMN app_payment_hdr_t.supplier_name IS 'Supplier name';
COMMENT ON COLUMN app_payment_hdr_t.supplier_email_id IS 'Supplier e-mail ID';
COMMENT ON COLUMN app_payment_hdr_t.supplier_type IS 'Supplier type';
COMMENT ON COLUMN app_payment_hdr_t.previous_expiry_date IS 'Expiry date of the previous approval (set from the expired payment on renewal)';
COMMENT ON COLUMN app_payment_hdr_t.new_expiry_date IS 'New expiry date after this payment is approved';
COMMENT ON COLUMN app_payment_hdr_t.renewal_eligible_date IS 'Date from which the approval can be renewed';
COMMENT ON COLUMN app_payment_hdr_t.no_of_line IS 'Number of lines - system maintained from the detail table';
COMMENT ON COLUMN app_payment_hdr_t.total_amount IS 'Total of the line amounts - system maintained from the detail table';
COMMENT ON COLUMN app_payment_hdr_t.description IS 'Free-text description';
COMMENT ON COLUMN app_payment_hdr_t.payment_status IS 'Gateway payment status (e.g. PAID)';
COMMENT ON COLUMN app_payment_hdr_t.payment_transaction_id IS 'Payment gateway transaction ID';
COMMENT ON COLUMN app_payment_hdr_t.payment_date IS 'Date and time of payment';
COMMENT ON COLUMN app_payment_hdr_t.payment_mode IS 'Payment mode (e.g. ONLINE)';
COMMENT ON COLUMN app_payment_hdr_t.ar_receipt_number IS 'Receivables (AR) receipt number';
COMMENT ON COLUMN app_payment_hdr_t.integration_receipt_status IS 'Status of the AR receipt integration';
COMMENT ON COLUMN app_payment_hdr_t.integration_receipt_error_msg IS 'Error message of the AR receipt integration';
COMMENT ON COLUMN app_payment_hdr_t.created_by IS 'User who created the record (login e-mail ID)';
COMMENT ON COLUMN app_payment_hdr_t.creation_date IS 'Date and time the record was created';
COMMENT ON COLUMN app_payment_hdr_t.last_updated_by IS 'User who last updated the record';
COMMENT ON COLUMN app_payment_hdr_t.last_updated_date IS 'Date and time the record was last updated';
COMMENT ON COLUMN app_payment_hdr_t.last_updated_login IS 'Login of the user who last updated the record';

COMMENT ON TABLE app_payment_dtl_t IS 'Payment - lines (products and amounts to be paid)';
COMMENT ON COLUMN app_payment_dtl_t.txn_payment_dtl_id IS 'Primary key (sequence APP_PAYMENT_DTL_S)';
COMMENT ON COLUMN app_payment_dtl_t.txn_payment_hdr_id IS 'Parent payment header ID (FK to APP_PAYMENT_HDR_T)';
COMMENT ON COLUMN app_payment_dtl_t.product_code IS 'Product code, unique within the payment ignoring case and spaces';
COMMENT ON COLUMN app_payment_dtl_t.product_name IS 'Product name';
COMMENT ON COLUMN app_payment_dtl_t.product_amount IS 'Product fee amount, must be >= 0';
COMMENT ON COLUMN app_payment_dtl_t.created_by IS 'User who created the record (login e-mail ID)';
COMMENT ON COLUMN app_payment_dtl_t.creation_date IS 'Date and time the record was created';
COMMENT ON COLUMN app_payment_dtl_t.last_updated_by IS 'User who last updated the record';
COMMENT ON COLUMN app_payment_dtl_t.last_updated_date IS 'Date and time the record was last updated';
COMMENT ON COLUMN app_payment_dtl_t.last_updated_login IS 'Login of the user who last updated the record';

COMMENT ON TABLE app_hdr_t IS 'request - header (one request per payment header)';
COMMENT ON COLUMN app_hdr_t.txn_hdr_id IS 'Primary key (sequence APP_HDR_S)';
COMMENT ON COLUMN app_hdr_t.object_version_number IS 'Optimistic lock counter, +1 on every update';
COMMENT ON COLUMN app_hdr_t.txn_reference_number IS 'System generated reference <PFX>-<header id>-<year>-<running number>';
COMMENT ON COLUMN app_hdr_t.txn_payment_hdr_id IS 'Payment header ID (FK to APP_PAYMENT_HDR_T), 1 payment : 1 request';
COMMENT ON COLUMN app_hdr_t.txn_payment_ref_number IS 'Payment reference number copied from the payment header';
COMMENT ON COLUMN app_hdr_t.request_date IS 'Request date (system date on create)';
COMMENT ON COLUMN app_hdr_t.status_id IS 'Status lookup value ID (lookup type STATUS); DRA on create';
COMMENT ON COLUMN app_hdr_t.document_status IS 'Status text shown to the user (Draft on create)';
COMMENT ON COLUMN app_hdr_t.requester_guid IS 'GUID of the requesting user';
COMMENT ON COLUMN app_hdr_t.requester_name IS 'Name of the requesting user';
COMMENT ON COLUMN app_hdr_t.cr_number IS 'Supplier CR number (copied from the payment header)';
COMMENT ON COLUMN app_hdr_t.supplier_id IS 'Supplier ID (copied from the payment header)';
COMMENT ON COLUMN app_hdr_t.supplier_number IS 'Supplier number (copied from the payment header)';
COMMENT ON COLUMN app_hdr_t.supplier_name IS 'Supplier name (copied from the payment header)';
COMMENT ON COLUMN app_hdr_t.supplier_email_id IS 'Supplier e-mail ID (copied from the payment header)';
COMMENT ON COLUMN app_hdr_t.country_registration IS 'Country and city of registration (from the supplier site staging table)';
COMMENT ON COLUMN app_hdr_t.primary_contact_person_name IS 'Primary contact person name (from the active supplier user)';
COMMENT ON COLUMN app_hdr_t.primary_contact_email_id IS 'Primary contact e-mail ID';
COMMENT ON COLUMN app_hdr_t.primary_contact_number IS 'Primary contact number';
COMMENT ON COLUMN app_hdr_t.qty_manage_cert IS 'Quality management certificate details';
COMMENT ON COLUMN app_hdr_t.txn_request_type IS 'Request type; default New';
COMMENT ON COLUMN app_hdr_t.material_category_code IS 'Material category code (copied from the payment header)';
COMMENT ON COLUMN app_hdr_t.material_category_name IS 'Material category name (copied from the payment header)';
COMMENT ON COLUMN app_hdr_t.model_number IS 'Product model number';
COMMENT ON COLUMN app_hdr_t.manufacture_orgin IS 'Country or place of manufacture (spelling follows the existing column)';
COMMENT ON COLUMN app_hdr_t.app_standards IS 'Applicable standards';
COMMENT ON COLUMN app_hdr_t.hazard_classification IS 'Hazard classification (from hazard setup)';
COMMENT ON COLUMN app_hdr_t.tracker_reviewer IS 'Reviewer assigned to track the request';
COMMENT ON COLUMN app_hdr_t.description IS 'Free-text description';
COMMENT ON COLUMN app_hdr_t.accuracy_accept IS 'Declaration - information is accurate (Y/N, default Y)';
COMMENT ON COLUMN app_hdr_t.authenticity_accept IS 'Declaration - documents are authentic (Y/N, default Y)';
COMMENT ON COLUMN app_hdr_t.audit_access_accept IS 'Declaration - audit access allowed (Y/N, default Y)';
COMMENT ON COLUMN app_hdr_t.app_terms_accept IS 'Declaration - terms accepted (Y/N, default Y)';
COMMENT ON COLUMN app_hdr_t.authorized_sign_name IS 'Name of the authorized signatory';
COMMENT ON COLUMN app_hdr_t.designation IS 'Designation of the authorized signatory';
COMMENT ON COLUMN app_hdr_t.additional_remarks IS 'Additional remarks';
COMMENT ON COLUMN app_hdr_t.attribute1 IS 'Spare attribute 1';
COMMENT ON COLUMN app_hdr_t.attribute2 IS 'Spare attribute 2';
COMMENT ON COLUMN app_hdr_t.attribute3 IS 'Spare attribute 3';
COMMENT ON COLUMN app_hdr_t.attribute4 IS 'Spare attribute 4';
COMMENT ON COLUMN app_hdr_t.attribute5 IS 'Spare attribute 5';
COMMENT ON COLUMN app_hdr_t.attribute6 IS 'Spare attribute 6';
COMMENT ON COLUMN app_hdr_t.current_stage_no IS 'Current approval stage number';
COMMENT ON COLUMN app_hdr_t.created_by IS 'User who created the record (login e-mail ID)';
COMMENT ON COLUMN app_hdr_t.creation_date IS 'Date and time the record was created';
COMMENT ON COLUMN app_hdr_t.last_updated_by IS 'User who last updated the record';
COMMENT ON COLUMN app_hdr_t.last_updated_date IS 'Date and time the record was last updated';
COMMENT ON COLUMN app_hdr_t.last_updated_login IS 'Login of the user who last updated the record';

COMMENT ON TABLE app_dtl_t IS 'request - lines (copied from the payment lines when the request is created)';
COMMENT ON COLUMN app_dtl_t.txn_dtl_id IS 'Primary key (sequence APP_DTL_S)';
COMMENT ON COLUMN app_dtl_t.txn_hdr_id IS 'Parent request header ID (FK to APP_HDR_T)';
COMMENT ON COLUMN app_dtl_t.product_code IS 'Product code, unique within the request ignoring case and spaces';
COMMENT ON COLUMN app_dtl_t.product_name IS 'Product name';
COMMENT ON COLUMN app_dtl_t.product_amount IS 'Product amount, must be >= 0';
COMMENT ON COLUMN app_dtl_t.description IS 'Free-text description of the line';
COMMENT ON COLUMN app_dtl_t.created_by IS 'User who created the record (login e-mail ID)';
COMMENT ON COLUMN app_dtl_t.creation_date IS 'Date and time the record was created';
COMMENT ON COLUMN app_dtl_t.last_updated_by IS 'User who last updated the record';
COMMENT ON COLUMN app_dtl_t.last_updated_date IS 'Date and time the record was last updated';
COMMENT ON COLUMN app_dtl_t.last_updated_login IS 'Login of the user who last updated the record';

COMMENT ON TABLE app_attachment_t IS 'request attachments - required-document placeholders and source files / URLs / text';
COMMENT ON COLUMN app_attachment_t.document_id IS 'Primary key (sequence APP_ATTACHMENT_S)';
COMMENT ON COLUMN app_attachment_t.object_version_num IS 'Optimistic lock counter, +1 on every update';
COMMENT ON COLUMN app_attachment_t.document_name IS 'File name including extension';
COMMENT ON COLUMN app_attachment_t.document_category IS 'FILE, URL or TEXT';
COMMENT ON COLUMN app_attachment_t.document_type IS 'Business document type';
COMMENT ON COLUMN app_attachment_t.description IS 'Description; holds the text itself when category is TEXT';
COMMENT ON COLUMN app_attachment_t.document_file IS 'File content (max 10 MB)';
COMMENT ON COLUMN app_attachment_t.file_size IS 'File size in bytes';
COMMENT ON COLUMN app_attachment_t.mime_type IS 'MIME type derived from the file extension';
COMMENT ON COLUMN app_attachment_t.type IS 'Attachment type';
COMMENT ON COLUMN app_attachment_t.url IS 'Link, used when category is URL';
COMMENT ON COLUMN app_attachment_t.title IS 'Display title';
COMMENT ON COLUMN app_attachment_t.appl_code IS 'Application code (REQUEST)';
COMMENT ON COLUMN app_attachment_t.transaction_id IS 'Owning transaction = APP_HDR_T.TXN_HDR_ID';
COMMENT ON COLUMN app_attachment_t.reference_type IS 'Reference type';
COMMENT ON COLUMN app_attachment_t.reference_id IS 'Reference ID (request header ID for required-document rows)';
COMMENT ON COLUMN app_attachment_t.storage_path IS 'External storage path, if any';
COMMENT ON COLUMN app_attachment_t.status_id IS 'Status lookup value ID';
COMMENT ON COLUMN app_attachment_t.additional_info IS 'Additional information';
COMMENT ON COLUMN app_attachment_t.created_by IS 'User who created the record';
COMMENT ON COLUMN app_attachment_t.created_date IS 'Date and time the record was created';
COMMENT ON COLUMN app_attachment_t.last_updated_by IS 'User who last updated the record';
COMMENT ON COLUMN app_attachment_t.last_updated_date IS 'Date and time the record was last updated';
COMMENT ON COLUMN app_attachment_t.last_updated_login IS 'Login of the user who last updated the record';
COMMENT ON COLUMN app_attachment_t.reference_line_code IS '[ADDED] Required-document code from lookup APP_ATT_COMMON / APP_ATT_<category code>';
COMMENT ON COLUMN app_attachment_t.reference_line_desc IS '[ADDED] Required-document name from the same lookup';

```

## 9. Security Packages (no keys, no credentials)

### 9.1 FS_SECURITY_PKG

| Item | Description |
|---|---|
| Algorithm | AES-CBC with PKCS5 padding, random IV prepended, URL-safe Base64 text |
| Key / API keys | Package constants `c_encryption_key`, `c_valid_api_key_1`, `c_valid_api_key_2`, `c_valid_api_key_3`. **Values are never documented.** Move them to a protected store (wallet, vault or a restricted configuration table) |
| Timed token | `YYYY-MM-DD HH24:MI:SS|<data>` valid for 60 minutes |
| `fs_encrypt_data_time` / `fs_decrypt_data_time` | Method, entity type and primary key |
| `fs_encrypt_data_large_time` / `fs_decrypt_data_large_time` | JSON payload, sent to ORDS as `{"payload":"<encrypted>"}` |
| `check_decryption_error` | Returns `S` or `E` for a decrypted value |
| `fs_decrypt_data` | Non-timed decrypt (used by `get_data_detail`) |
| Permanent encrypt/decrypt | Same algorithm without timestamp |

### 9.2 FS_PORTAL_UTILITY_PKG

| Function / procedure | Purpose |
|---|---|
| `validate_auth_token` | One-time token check with replay protection through `FS_USED_TOKEN_T` |
| `encrypt_one_time_token` / `decrypt_one_time_token` | Token create and read (validity 30 minutes) |
| `decrypt_simple` | Plain decrypt helper |
| `cleanup_expired_tokens` | Deletes expired rows from `FS_USED_TOKEN_T` (schedule it) |
| `get_lookup_value_id/code/name` | Read `FS_LOOKUP_VALUES_V` |
| `decrypt_with_replay_check` | Private (body only) |

```sql
CREATE TABLE fs_used_token_t (
    token_hash   VARCHAR2(64)  NOT NULL,   -- SHA-256 of the token
    used_at      TIMESTAMP(6)  DEFAULT SYSTIMESTAMP NOT NULL,
    expires_at   TIMESTAMP(6)  NOT NULL,
    CONSTRAINT fs_used_token_pk PRIMARY KEY (token_hash)
);
```

> Confirm column names/types of `FS_USED_TOKEN_T` against the live table; the package columns used are token hash, `expires_at`, `used_at`.

## 10. Business Packages

Common pattern for all packages:

| Procedure | Role |
|---|---|
| `process_data(p_method, p_entity_type, p_primarykey IN OUT, p_data, p_err_code, p_err_msg)` | Router for POST / PUT / DELETE. Arguments arrive encrypted (timed token) |
| `post_data` / `put_data` / `delete_data` | Create, update, delete by entity type (`HDR` / `DTL`) |
| `get_data` | Paginated search: `out_status`, `out_description`, `out_has_next`, `out_total_count`, `out_count`, `p_output SYS_REFCURSOR` |
| `get_data_detail` | Single record by encrypted ID |
| `lock_header` | `SELECT ... FOR UPDATE` on the header |

Standard rules: mandatory WHO fields (`created_by`, `last_updated_by`, `last_updated_login`) are checked first; optimistic lock with `object_version_num`; every write ends with `COMMIT`, every failure with `ROLLBACK`; the primary key is returned encrypted (`fs_encrypt_data_time`).

### 10.1 APP_REF_NUMBER_PKG
`next_number(p_appl_code IN, p_year OUT, p_number OUT)` - reads/updates `APP_REF_COUNTER_T`, year in <Region/City>. No `COMMIT` inside; the caller commits.
Formats: payment `<PFX>-PAY-<year>-<6 digits>`, request `<PFX>-<hdr id>-<year>-<3 digits>`.

### 10.2 APP_CATEGORY_SETUP_PKG
| Entity | POST | PUT | DELETE |
|---|---|---|---|
| HDR | code and name mandatory; duplicate code check | version check | deletes lines then header |
| DTL | header ID, product code/name, amount mandatory; amount >= 0; unique product code per header | same checks | by line ID |

### 10.3 APP_HAZARD_SETUP_PKG
Single entity table. `get_data_detail` takes one encrypted ID (no entity type).

### 10.4 APP_PAYMENT_PKG
| Procedure | Behaviour |
|---|---|
| `post_data` HDR | Status forced to DRAFT (`PAYMENT_STATUS` / `DRAFT`); category name derived from category setup when empty; reference number system generated |
| `post_data` DTL | Locks header, unique product code, `refresh_totals` updates `no_of_line` and `total_amount` |
| `renew_data(p_primarykey IN OUT, p_user, p_err_code, p_err_msg)` | Source payment must have status starting `EXPI`; rejects if a renewal already exists (same supplier and category, `previous_expiry_date` = source `new_expiry_date`); creates new DRAFT header and copies lines. **No ORDS route is defined for it yet** |
| `get_data` | Filters `p_from_request_date`, `p_to_request_date`; header cursors also return `status_code`, `status_name` |

### 10.5 APP_PKG
| Procedure | Behaviour |
|---|---|
| `post_data` HDR | Only `txn_payment_hdr_id` and `requester_guid` are mandatory. Locks the payment header, enforces 1 payment : 1 request ("request already exists for payment header ID"), status from lookup `STATUS`/`DRA`, defaults `txn_request_type` = `New` and the four declaration flags = `Y`, derives country/city from `FS_SUPPLIER_SITE_STG_T`, contact from the active user in `FS_SUPPLIER_USER_STG_T`, copies payment lines into `APP_DTL_T`, and creates one attachment placeholder per row of lookup types `APP_ATT_COMMON` and `APP_ATT_<category code>` |
| `post_data` DTL | Header, product code/name, amount mandatory; amount >= 0; unique product per request |
| `put_data` HDR | NVL-style partial update; `request_date`, `status_id`, etc. optional; version check; reference number is never changed |
| `delete_data` HDR | Deletes attachments, lines, header |

### 10.6 APP_ATTACHMENT_PKG
`upload_file`, `update_file`, `delete_data`, `get_data`, `download_attachment`. Authentication through `fs_portal_utility_pkg.validate_auth_token`; values are decrypted with `fs_security_pkg.fs_decrypt_data_large_time`. Maximum size 10 MB (`c_max_file_size` = 10485760). Categories FILE / URL / TEXT; MIME type derived from the extension. `update_file` keeps the existing file when the body is empty.

### 10.7 APP_VALIDATION_PKG
`custom_validation(p_transaction_id, p_transaction_code, p_process_code OUT, p_err_code OUT, p_err_msg OUT)`: transaction code `PAYMENT` -> `validate_txn_payment` (at least one line and a non-zero total). Process code `PAYMENT` on success, `PAYMENT_ERROR` on failure.

## 11. Visitor Package (APP_VISITOR_PKG)

Uses `APP_SECURITY_PKG` (not `FS_SECURITY_PKG`). Entities `HDR`, `DTL`, `SITE`. Table DDL was not in the source file; columns below are only those the package uses.

| Object | Notes |
|---|---|
| Tables | `APP_VISITOR_HDR_T` (transaction_id, request_number `VIS-<id>-<year>`, organization_name, status_id, document_status, person_id, transaction_type, governate, reason_of_visit ...), `APP_VISITOR_DTL_T`, `APP_VISITOR_SITE_T`, `APP_VISITOR_BLOCK_T` (org_name, civil_id_number), `APP_REQUEST_EMP_T`, `FS_DOCUMENTS_T` |
| Sequences | `APP_TRANSACTION_ID_S`, `APP_TRANSACTION_DTL_S`, `APP_TRANSACTION_SITE_S`, `APP_REQUEST_EMP_S`, `FS_TRANSACTION_ID` |
| Views | `APP_VISITOR_HDR_V`, `_DTL_V`, `_SITE_V`, `FS_EMPLOYEE_DETAIL_NEW_V` |
| Procedures | `process_data`, `post/put/delete_data`, `get_data` (dynamic SQL, input cleaned with `sanitize_literal`), `copy_transaction` |

## 12. ORDS Modules (placeholders only)

Base: `{{ORDS_BASE_URL}}/<module base path>/<template>` - use the service connection / constant name in the VBCS app, never the real host.

| Module | Template | Method | Header parameters |
|---|---|---|---|
| AppCategorySetup / AppHazardSetup / AppPayment / App | `search` | POST | encrypted search payload |
| same | `process` | POST (handles POST/PUT/DELETE) | `x-entity-type`, `x-session-code` (encrypted method), `x-session-id` (INOUT primary key) |
| same | `dtl` | GET | `x-entity-type`, `x-detail-id` |
| AppAttachment | `upload`, `update`, `delete`, `search`, `download` | POST / GET | `x-auth-token`, `x-document-id` and the file/meta headers |
| AppPayment | `renew` | POST | **[ADDED] not defined yet** - needed for `renew_data` |

Payload sample (values are placeholders):

```json
{ "payload": "<encrypted-json>" }
```

Plain JSON before encryption (header example):

```json
{
  "txn_payment_hdr_id": 101,
  "requester_guid": "<guid>",
  "requester_name": "Sample User",
  "primary_contact_email_id": "zz.xx@yee.com",
  "created_by": "zz.xx@yee.com",
  "last_updated_by": "zz.xx@yee.com",
  "last_updated_login": "zz.xx@yee.com"
}
```

## 13. Review Findings - What Is Missing

### 13.1 Per-field "Mandatory field(s) missing" message
Only `APP_PAYMENT_PKG.post_data` builds a per-field message. Missing in:

| Package | Location now | Message today |
|---|---|---|
| Category setup | `post_data` WHO check, HDR code/name check, DTL mandatory check | fixed generic text |
| Hazard setup | `post_data` WHO check and classification check | fixed generic text |
| Request `APP_PKG` | `post_data` WHO check (`Required fields missing: created_by, ...`), HDR (`Mandatory: txn_payment_hdr_id, requester_guid`), DTL mandatory | fixed generic text |
| Payment DTL | mandatory check | fixed generic text |
| `put_data` of all packages | WHO fields are optional (NVL) - no check | none |

Recommended pattern ([FIX] - note `', '` after every item, including the first):

```sql
IF lv_created_by IS NULL OR lv_updated_by IS NULL OR lv_updated_login IS NULL THEN
    p_err_code := 'E';
    p_err_msg  := 'Mandatory field(s) missing: '
               || CASE WHEN lv_created_by    IS NULL THEN 'Created By, '          END
               || CASE WHEN lv_updated_by    IS NULL THEN 'Last Updated By, '     END
               || CASE WHEN lv_updated_login IS NULL THEN 'Last Updated Login, '  END;
    p_err_msg  := RTRIM(p_err_msg, ', ');
    RETURN;
END IF;
```

Your version had `'Created By'` without `', '`, so the text came out as "Created ByLast updated By". The same pattern should be used for the header, DTL and entity-specific checks.

### 13.2 Other issues
| # | Item | Fix |
|---|---|---|
| 1 | `APP_PAYMENT_HDR_V` has no `;` before the next `CREATE VIEW` | add terminator |
| 2 | `REFERENCE_LINE_CODE` / `REFERENCE_LINE_DESC` added by ALTER at the end of 05 but missing in table DDL, view `APP_ATTACHMENT_V`, `upload_file`, `get_data` | merge into DDL (done above), add to view and to package select/insert |
| 3 | `renew_data` spec has `p_user ... DEFAULT NULL` before OUT parameters | remove the default, or move it to the end |
| 4 | No ORDS route for `renew_data` | add template `renew` |
| 5 | Payment `delete_data` does not check for a dependent request (FK `APP_HDR_PAY_FK`) | check first and return a clear message |
| 6 | Hazard `OBJECT_VERSION_NUMBER` is nullable, others are `NOT NULL DEFAULT 0` | add `NOT NULL` (after back-filling) |
| 7 | 1 payment : 1 request is checked in code only | add unique index `APP_HDR_U2` (section 6) |
| 8 | Encryption key and API keys are hard-coded in package bodies | move to a protected store; rotate the current values because they are in source control history |
| 9 | No table or column comments existed | section 8 |
| 10 | `put_data` DTL validates amount < 0 but not that product code/name are not blank when supplied | add check |
| 11 | Attachment has no FK to `APP_HDR_T` | optional, `delete_data` HDR already removes by `transaction_id` |
| 12 | `APP_HDR_T` column length/datatype of some columns could not be taken from DDL | verify against live schema |


## 14. Mapping to Repository Reference Files

| Section of this file | Related reference file |
|---|---|
| 4-8 Sequences, tables, indexes, views, comments | new file `R19` (this file) |
| 9 Security packages | R17 |
| 10.1 Reference number package | R13 |
| 10.2, 10.3 Setup (category, hazard) | R14 |
| 10.4, 10.5, 10.7 Header/detail, validation | R15 |
| 10.6 Attachments | R16 |
| 12 ORDS | R14, R15, R16 |
| 13 Findings | R14 / R15 / R16 (per item) |

Keep the placeholders (`{{ORDS_BASE_URL}}`, `zz.xx@yee.com`, constant names).
