# R15 – Header + detail transactions: SMAC request and SMAC payment (templates)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Server · **Technology:** SQL / PL-SQL + ORDS · **Run order:** `NWS_REF_NUMBER_PKG` → `NWS_SMAC_PAYMENT_PKG` → `NWS_SMAC_PKG` → `NWS_SMAC_ATTACHMENT_PKG`

The two files share one structure; table columns are samples and **will change** per application. This file embeds the parts that are identical in every application (DDL shape, spec, helpers, `process_data`, `delete_data`, ORDS module + JSON samples). The long `post_data`, `put_data`, `get_data`, `get_data_detail` bodies are repetitive column mapping – read them from the source file when needed (outline below).

## Entity type
`x-entity-type` header = encrypted `HDR` or `DTL`. `process_data` accepts `HDR`, `DTL`; method accepts `POST`, `PUT`, `DELETE`. `get_data_detail`: entity type plain, header id encrypted.

## Pattern details
| Topic | Pattern |
|---|---|
| Decrypt helpers | `decrypt_token` → `fs_security_pkg.fs_decrypt_data_time` + `check_decryption_error`; `decrypt_payload` → read `$.payload` from the BLOB body, `fs_decrypt_data_large_time` + `check_decryption_error` |
| Required audit fields | `created_by`, `last_updated_by`, `last_updated_login` required on POST |
| Reference number | `nws_ref_number_pkg.next_number('<APPL_CODE>', year, no)` inside `post_data`; no commit until the insert succeeds |
| Locking | `lock_header` (`SELECT … FOR UPDATE`) before changing detail lines |
| Totals | payment `refresh_totals` recomputes `no_of_line`, `total_amount` after every line change |
| Optimistic locking | `PUT HDR` payload carries `object_version_num`; update `WHERE id = :id AND (lv_version IS NULL OR object_version_number = lv_version)` and increments the version |
| Delete HDR | request (`NWS_SMAC_PKG`): deletes attachments, lines, then the header in one transaction; payment (`NWS_SMAC_PAYMENT_PKG`): deletes lines, then the header; both check the header row count |
| Delete DTL | looks up the parent header, locks it, deletes the line |
| Search | filters `p_keyword`, `p_status_id`, `p_supplier_id`, `p_requester_guid`, `p_from_date`, `p_to_date`, id filters; `in_limit` / `in_offset`; returns the standard OUT set |

## Observations
- Column name is `object_version_number` on header tables but `object_version_num` on the attachment table; the payload key is `object_version_num` in both. Keep the naming per table when you copy.
- `PUT HDR` skips the version check when the payload has no `object_version_num` (`lv_version IS NULL`). Decide whether that is intended for new applications.
- `process_data` has no one-time-token check (it relies on the time-stamped encrypted method / entity / key / payload). The attachment module does validate a one-time token (R16). Confirm which model each new module uses (R17).
- `NWS_CONT_VISITOR_PKG_01.sql` is an older package with `process_data`, `post_data`, `put_data`, `delete_data`, `get_data`, `copy_transaction` and a `sanitize_literal` helper (dynamic SQL style). It is not used as a template here.

## A. NWS_SMAC_PKG – DDL, views, attachment objects, package spec, helpers, `process_data`
**Source file:** `04_NWS_SMAC_PKG.sql` (lines 1-371)

```sql
-- ============================================================================
-- SMAC REQUEST : sequences, tables, indexes, views, package, ORDS
-- Security: FS_SECURITY_PKG (timed tokens)
-- ============================================================================
-- Connect as the ORDS-enabled schema.
-- Requires NWS_REF_NUMBER_PKG.sql (appl_code 'SMAC_REQUEST')
-- Run order: NWS_REF_NUMBER_PKG.sql, NWS_SMAC_PAYMENT_PKG.sql, this script, NWS_SMAC_ATTACHMENT_PKG.sql
SET DEFINE OFF;

-- ---------------------------------------------------------------- SEQUENCES
CREATE SEQUENCE nws_smac_hdr_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;
CREATE SEQUENCE nws_smac_dtl_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;

-- ------------------------------------------------------------------- TABLES
CREATE TABLE nws_smac_hdr_t (
    smac_hdr_id                     NUMBER NOT NULL,
    object_version_number           NUMBER DEFAULT 0 NOT NULL,
    smac_reference_number           VARCHAR2(120) NOT NULL,
    smac_payment_hdr_id             NUMBER NOT NULL,
    smac_payment_ref_number         VARCHAR2(120) NOT NULL,
    request_date                    DATE NOT NULL,
    status_id                       NUMBER NOT NULL,
    document_status                 VARCHAR2(250),
    requester_guid                  VARCHAR2(300) NOT NULL,
    requester_name                  VARCHAR2(250),
    cr_number                       VARCHAR2(120),
    supplier_id                     NUMBER NOT NULL,
    supplier_number                 VARCHAR2(120) NOT NULL,
    supplier_name                   VARCHAR2(250),
    supplier_email_id               VARCHAR2(250),
    country_registration            VARCHAR2(250),
    primary_contact_person_name     VARCHAR2(250),
    primary_contact_email_id        VARCHAR2(250),
    primary_contact_number          VARCHAR2(250),
    qty_manage_cert                 VARCHAR2(250),
    smac_request_type               VARCHAR2(250),
    material_category_code          VARCHAR2(300),
    material_category_name          VARCHAR2(300),
    model_number                    VARCHAR2(300),
    manufacture_orgin               VARCHAR2(300),
    app_standards                   VARCHAR2(300),
    hazard_classification           VARCHAR2(500),
    tracker_reviewer                VARCHAR2(300),
    description                     VARCHAR2(500),
    accuracy_accept                 VARCHAR2(10),
    authenticity_accept             VARCHAR2(10),
    audit_access_accept             VARCHAR2(10),
    nws_terms_accept                VARCHAR2(10),
    authorized_sign_name            VARCHAR2(120),
    designation                     VARCHAR2(120),
    additional_remarks              VARCHAR2(500),
    attribute1                      VARCHAR2(250),
    attribute2                      VARCHAR2(250),
    attribute3                      VARCHAR2(250),
    attribute4                      VARCHAR2(250),
    attribute5                      VARCHAR2(250),
    attribute6                      VARCHAR2(250),
    current_stage_no                NUMBER,
    created_by                      VARCHAR2(250) NOT NULL,
    creation_date                   DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                 VARCHAR2(250) NOT NULL,
    last_updated_date               DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login              VARCHAR2(250) NOT NULL,
    CONSTRAINT nws_smac_hdr_pk PRIMARY KEY (smac_hdr_id),
    CONSTRAINT nws_smac_hdr_pay_fk FOREIGN KEY (smac_payment_hdr_id)
        REFERENCES nws_smac_payment_hdr_t (smac_payment_hdr_id)
);

CREATE TABLE nws_smac_dtl_t (
    smac_dtl_id                     NUMBER NOT NULL,
    smac_hdr_id                     NUMBER NOT NULL,
    product_code                    VARCHAR2(300) NOT NULL,
    product_name                    VARCHAR2(300) NOT NULL,
    product_amount                  NUMBER NOT NULL,
    description                     VARCHAR2(500),
    created_by                      VARCHAR2(250) NOT NULL,
    creation_date                   DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by                 VARCHAR2(250) NOT NULL,
    last_updated_date               DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login              VARCHAR2(250) NOT NULL,
    CONSTRAINT nws_smac_dtl_pk PRIMARY KEY (smac_dtl_id),
    CONSTRAINT nws_smac_dtl_fk FOREIGN KEY (smac_hdr_id)
        REFERENCES nws_smac_hdr_t (smac_hdr_id),
    CONSTRAINT nws_smac_dtl_amt_ck CHECK (product_amount >= 0)
);

-- ------------------------------------------------------------------ INDEXES
CREATE UNIQUE INDEX nws_smac_hdr_u1 ON nws_smac_hdr_t (UPPER(TRIM(smac_reference_number)));
CREATE INDEX nws_smac_hdr_n1 ON nws_smac_hdr_t (supplier_id);
CREATE INDEX nws_smac_hdr_n2 ON nws_smac_hdr_t (status_id);
CREATE INDEX nws_smac_hdr_n3 ON nws_smac_hdr_t (requester_guid);
CREATE INDEX nws_smac_hdr_n4 ON nws_smac_hdr_t (request_date);
CREATE INDEX nws_smac_hdr_n5 ON nws_smac_hdr_t (smac_payment_hdr_id);

-- leading column also covers the foreign key
CREATE UNIQUE INDEX nws_smac_dtl_u1 ON nws_smac_dtl_t (smac_hdr_id, UPPER(TRIM(product_code)));

-- -------------------------------------------------------------------- VIEWS
CREATE OR REPLACE VIEW nws_smac_hdr_v AS
SELECT h.smac_hdr_id, h.object_version_number, h.smac_reference_number,
       h.smac_payment_hdr_id, h.smac_payment_ref_number, h.request_date,
       h.status_id, h.document_status, h.requester_guid,
       h.requester_name, h.cr_number, h.supplier_id,
       h.supplier_number, h.supplier_name, h.supplier_email_id,
       h.country_registration, h.primary_contact_person_name, h.primary_contact_email_id,
       h.primary_contact_number, h.qty_manage_cert, h.smac_request_type,
       h.material_category_code, h.material_category_name, h.model_number,
       h.manufacture_orgin, h.app_standards, h.hazard_classification,
       h.tracker_reviewer, h.description, h.accuracy_accept,
       h.authenticity_accept, h.audit_access_accept, h.nws_terms_accept,
       h.authorized_sign_name, h.designation, h.additional_remarks,
       h.attribute1, h.attribute2, h.attribute3,
       h.attribute4, h.attribute5, h.attribute6,
       h.current_stage_no, h.created_by, h.creation_date,
       h.last_updated_by, h.last_updated_date, h.last_updated_login
  FROM nws_smac_hdr_t h;

CREATE OR REPLACE VIEW nws_smac_dtl_v AS
SELECT d.smac_dtl_id, d.smac_hdr_id,
       h.smac_reference_number, h.supplier_name, h.smac_request_type,
       d.product_code, d.product_name, d.product_amount, d.description,
       d.created_by, d.creation_date,
       d.last_updated_by, d.last_updated_date, d.last_updated_login
  FROM nws_smac_dtl_t d
  JOIN nws_smac_hdr_t h
    ON h.smac_hdr_id = d.smac_hdr_id;

-- --------------------------------------------------------------- ATTACHMENT
-- transaction_id = nws_smac_hdr_t.smac_hdr_id
CREATE SEQUENCE nws_smac_attachment_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;

CREATE TABLE nws_smac_attachment_t (
    document_id         NUMBER NOT NULL,
    object_version_num  NUMBER DEFAULT 0 NOT NULL,
    document_name       VARCHAR2(240),
    document_category   VARCHAR2(240),
    document_type       VARCHAR2(240),
    description         VARCHAR2(240),
    document_file       BLOB,
    file_size           NUMBER,
    mime_type           VARCHAR2(100),
    type                VARCHAR2(120),
    url                 VARCHAR2(1000),
    title               VARCHAR2(120),
    appl_code           VARCHAR2(60),
    transaction_id      NUMBER,
    reference_type      VARCHAR2(50),
    reference_id        NUMBER,
    storage_path        VARCHAR2(250),
    status_id           NUMBER,
    additional_info     CLOB,
    created_by          VARCHAR2(64),
    created_date        TIMESTAMP(6) DEFAULT SYSTIMESTAMP,
    last_updated_by     VARCHAR2(64),
    last_updated_date   TIMESTAMP(6) DEFAULT SYSTIMESTAMP,
    last_updated_login  VARCHAR2(64),
    CONSTRAINT nws_smac_att_pk PRIMARY KEY (document_id)
);

CREATE INDEX nws_smac_att_n1 ON nws_smac_attachment_t (transaction_id);
CREATE INDEX nws_smac_att_n2 ON nws_smac_attachment_t (reference_id);

CREATE OR REPLACE VIEW nws_smac_attachment_v AS
SELECT document_id, object_version_num, document_name,
       document_category, document_type, description,
       file_size, mime_type, type,
       url, title, appl_code,
       transaction_id, reference_type, reference_id,
       storage_path, status_id, additional_info,
       created_by, created_date,
       last_updated_by, last_updated_date, last_updated_login
  FROM nws_smac_attachment_t;

-- ------------------------------------------------------------- PACKAGE SPEC
CREATE OR REPLACE PACKAGE nws_smac_pkg IS

    -- process_data / get_data : p_method, p_entity_type ('HDR'/'DTL') and p_primarykey arrive encrypted
    -- get_data_detail         : p_entity_type plain, p_header_id encrypted

    PROCEDURE process_data (
        p_method        IN     VARCHAR2,
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     BLOB,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE post_data (
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE put_data (
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE delete_data (
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE get_data (
        p_entity_type   IN  VARCHAR2,
        p_data          IN  BLOB,
        out_status      OUT VARCHAR2,
        out_description OUT VARCHAR2,
        out_has_next    OUT VARCHAR2,
        out_total_count OUT NUMBER,
        out_count       OUT NUMBER,
        p_output        OUT SYS_REFCURSOR
    );

    PROCEDURE get_data_detail (
        p_entity_type   IN  VARCHAR2,
        p_header_id     IN  VARCHAR2,
        p_detail_id     IN  VARCHAR2 DEFAULT NULL,
        out_status      OUT VARCHAR2,
        out_description OUT VARCHAR2,
        p_output        OUT SYS_REFCURSOR
    );

END nws_smac_pkg;
/

-- ------------------------------------------------------------- PACKAGE BODY
CREATE OR REPLACE PACKAGE BODY nws_smac_pkg IS

    -- Decrypts a short token; p_err_code = 'S' or 'E'
    PROCEDURE decrypt_token (
        p_token    IN  VARCHAR2,
        p_value    OUT VARCHAR2,
        p_err_code OUT VARCHAR2,
        p_err_msg  OUT VARCHAR2
    ) IS
        lv_result VARCHAR2(4000);
    BEGIN
        lv_result := fs_security_pkg.fs_decrypt_data_time(p_token);
        fs_security_pkg.check_decryption_error(lv_result, p_err_code, p_err_msg);

        IF p_err_code = 'S' THEN
            p_value := lv_result;
        END IF;
    END decrypt_token;

    -- Reads $.payload from the request body and decrypts it
    PROCEDURE decrypt_payload (
        p_data     IN  BLOB,
        p_json     OUT VARCHAR2,
        p_err_code OUT VARCHAR2,
        p_err_msg  OUT VARCHAR2
    ) IS
        lv_body    VARCHAR2(32767);
        lv_payload VARCHAR2(32767);
        lv_result  VARCHAR2(32767);
    BEGIN
        lv_body    := UTL_RAW.cast_to_varchar2(DBMS_LOB.SUBSTR(p_data, 32767, 1));
        lv_payload := JSON_VALUE(lv_body, '$.payload' RETURNING VARCHAR2(32767));

        IF lv_payload IS NULL THEN
            p_err_code := 'E';
            p_err_msg  := 'Payload is NULL or missing from request';
            RETURN;
        END IF;

        lv_result := fs_security_pkg.fs_decrypt_data_large_time(lv_payload);
        fs_security_pkg.check_decryption_error(lv_result, p_err_code, p_err_msg);

        IF p_err_code = 'S' THEN
            p_json := lv_result;
        END IF;
    EXCEPTION
        WHEN OTHERS THEN
            p_err_code := 'E';
            p_err_msg  := 'Failed to read payload: ' || SQLERRM;
    END decrypt_payload;

    -- Locks the header while its lines are being changed
    PROCEDURE lock_header (p_hdr_id IN NUMBER) IS
        lv_id NUMBER;
    BEGIN
        SELECT smac_hdr_id
          INTO lv_id
          FROM nws_smac_hdr_t
         WHERE smac_hdr_id = p_hdr_id
           FOR UPDATE;
    END lock_header;


    -- Reference number, restarting each year (counter: nws_ref_counter_t)
    FUNCTION next_ref_number (p_hdr_id IN NUMBER) RETURN VARCHAR2 IS
        lv_year NUMBER;
        lv_no   NUMBER;
    BEGIN
        nws_ref_number_pkg.next_number('SMAC_REQUEST', lv_year, lv_no);

        RETURN 'SMAC-' || p_hdr_id || '-' || lv_year || '-' || LPAD(lv_no, GREATEST(3, LENGTH(lv_no)), '0');
    END next_ref_number;

    -- ========================================================== PROCESS_DATA
    PROCEDURE process_data (
        p_method        IN     VARCHAR2,
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     BLOB,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    ) IS
        lv_entity     VARCHAR2(4000);
        lv_method     VARCHAR2(4000);
        lv_primarykey VARCHAR2(4000);
        lv_json       VARCHAR2(32767);
    BEGIN
        decrypt_token(p_entity_type, lv_entity, p_err_code, p_err_msg);
        IF p_err_code = 'E' THEN RETURN; END IF;

        IF lv_entity IS NULL OR lv_entity NOT IN ('HDR', 'DTL') THEN
            p_err_code := 'E';
            p_err_msg  := 'Invalid entity type: ' || lv_entity;
            RETURN;
        END IF;

        decrypt_token(p_method, lv_method, p_err_code, p_err_msg);
        IF p_err_code = 'E' THEN RETURN; END IF;

        IF lv_method IS NULL OR lv_method NOT IN ('POST', 'PUT', 'DELETE') THEN
            p_err_code := 'E';
            p_err_msg  := 'Invalid HTTP method: ' || lv_method;
            RETURN;
        END IF;

        IF lv_method IN ('PUT', 'DELETE') THEN
            IF p_primarykey IS NULL THEN
                p_err_code := 'E';
                p_err_msg  := 'Primary key is required to perform this operation';
                RETURN;
            END IF;

            decrypt_token(p_primarykey, lv_primarykey, p_err_code, p_err_msg);
            IF p_err_code = 'E' THEN RETURN; END IF;

            p_primarykey := lv_primarykey;
        END IF;

        decrypt_payload(p_data, lv_json, p_err_code, p_err_msg);
        IF p_err_code = 'E' THEN RETURN; END IF;

        IF lv_method = 'POST' THEN
            post_data(lv_entity, p_primarykey, lv_json, p_err_code, p_err_msg);
        ELSIF lv_method = 'PUT' THEN
            put_data(lv_entity, p_primarykey, lv_json, p_err_code, p_err_msg);
        ELSE
            delete_data(lv_entity, p_primarykey, lv_json, p_err_code, p_err_msg);
        END IF;
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in process_data: ' || SQLERRM;
    END process_data;
```


## B. NWS_SMAC_PKG – `delete_data`
**Source file:** `04_NWS_SMAC_PKG.sql` (lines 858-914)

```sql
    -- =========================================================== DELETE_DATA
    PROCEDURE delete_data (
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    ) IS
        lv_id     NUMBER;
        lv_hdr_id NUMBER;
    BEGIN
        lv_id := TO_NUMBER(p_primarykey);

        IF p_entity_type = 'HDR' THEN
            DELETE FROM nws_smac_attachment_t WHERE transaction_id = lv_id;
            DELETE FROM nws_smac_dtl_t WHERE smac_hdr_id = lv_id;
            DELETE FROM nws_smac_hdr_t WHERE smac_hdr_id = lv_id;

            IF SQL%ROWCOUNT = 0 THEN
                ROLLBACK;
                p_err_code := 'E';
                p_err_msg  := 'Record not found - ID: ' || lv_id;
                RETURN;
            END IF;

        ELSIF p_entity_type = 'DTL' THEN
            SELECT MAX(smac_hdr_id)
              INTO lv_hdr_id
              FROM nws_smac_dtl_t
             WHERE smac_dtl_id = lv_id;

            IF lv_hdr_id IS NULL THEN
                p_err_code := 'E';
                p_err_msg  := 'Record not found - ID: ' || lv_id;
                RETURN;
            END IF;

            lock_header(lv_hdr_id);

            DELETE FROM nws_smac_dtl_t WHERE smac_dtl_id = lv_id;

        ELSE
            p_err_code := 'E';
            p_err_msg  := 'Invalid entity type: ' || p_entity_type;
            RETURN;
        END IF;

        COMMIT;
        p_err_code := 'S';
        p_err_msg  := 'Information deleted successfully.';
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in delete_data (' || p_entity_type || '): ' || SQLERRM;
    END delete_data;
```


## C. NWS_SMAC_PKG – ORDS module (`/smacrequest/`) + JSON payload samples
**Source file:** `04_NWS_SMAC_PKG.sql` (lines 1159-1309)

```sql
-- --------------------------------------------------------------- ORDS MODULE
-- Base path /smacrequest/ : search (POST), process (POST), dtl (GET)
DECLARE
  c_module CONSTANT VARCHAR2(30) := 'NWSSmac';

  PROCEDURE add_param (
    p_pattern VARCHAR2, p_method VARCHAR2, p_name VARCHAR2, p_bind VARCHAR2,
    p_source  VARCHAR2, p_type   VARCHAR2, p_access VARCHAR2
  ) IS
  BEGIN
    ORDS.DEFINE_PARAMETER(
        p_module_name        => c_module,
        p_pattern            => p_pattern,
        p_method             => p_method,
        p_name               => p_name,
        p_bind_variable_name => p_bind,
        p_source_type        => p_source,
        p_param_type         => p_type,
        p_access_method      => p_access);
  END add_param;
BEGIN
  ORDS.DEFINE_MODULE(
      p_module_name    => c_module,
      p_base_path      => '/smacrequest/',
      p_items_per_page => 25,
      p_status         => 'PUBLISHED',
      p_comments       => 'SMAC request');

  -- search : paginated list
  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'search');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'search',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_pkg.get_data(
    p_entity_type   => :P_ENTITY_TYPE,
    p_data          => :body,
    out_status      => :OUT_STATUS,
    out_description => :OUT_DESCRIPTION,
    out_has_next    => :OUT_HAS_NEXT,
    out_total_count => :OUT_TOTAL_COUNT,
    out_count       => :OUT_COUNT,
    p_output        => :P_OUTPUT
  );
END;');
  add_param('search', 'POST', 'x-entity-type', 'P_ENTITY_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('search', 'POST', 'OUT_STATUS', 'OUT_STATUS', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_DESCRIPTION', 'OUT_DESCRIPTION', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_HAS_NEXT', 'OUT_HAS_NEXT', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_TOTAL_COUNT', 'OUT_TOTAL_COUNT', 'RESPONSE', 'INT', 'OUT');
  add_param('search', 'POST', 'OUT_COUNT', 'OUT_COUNT', 'RESPONSE', 'INT', 'OUT');
  add_param('search', 'POST', 'P_OUTPUT', 'P_OUTPUT', 'RESPONSE', 'RESULTSET', 'OUT');

  -- process : POST / PUT / DELETE
  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'process');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'process',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_pkg.process_data(
    p_method        => :P_METHOD,
    p_entity_type   => :P_ENTITY_TYPE,
    p_primarykey    => :P_PRIMARYKEY,
    p_data          => :body,
    p_err_code      => :P_ERR_CODE,
    p_err_msg       => :P_ERR_MSG
  );
END;');
  add_param('process', 'POST', 'x-session-code', 'P_METHOD', 'HEADER', 'STRING', 'IN');
  add_param('process', 'POST', 'x-entity-type', 'P_ENTITY_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('process', 'POST', 'x-session-id', 'P_PRIMARYKEY', 'HEADER', 'STRING', 'INOUT');
  add_param('process', 'POST', 'P_ERR_CODE', 'P_ERR_CODE', 'RESPONSE', 'STRING', 'OUT');
  add_param('process', 'POST', 'P_ERR_MSG', 'P_ERR_MSG', 'RESPONSE', 'STRING', 'OUT');

  -- dtl : header, or lines of one header
  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'dtl');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'dtl',
      p_method         => 'GET',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_pkg.get_data_detail(
    p_entity_type   => :P_ENTITY_TYPE,
    p_header_id     => :P_HEADER_ID,
    p_detail_id     => :P_DETAIL_ID,
    out_status      => :OUT_STATUS,
    out_description => :OUT_DESCRIPTION,
    p_output        => :P_OUTPUT
  );
END;');
  add_param('dtl', 'GET', 'x-entity-type', 'P_ENTITY_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('dtl', 'GET', 'x-session-id', 'P_HEADER_ID', 'HEADER', 'STRING', 'IN');
  add_param('dtl', 'GET', 'x-detail-id', 'P_DETAIL_ID', 'HEADER', 'STRING', 'IN');
  add_param('dtl', 'GET', 'OUT_STATUS', 'OUT_STATUS', 'RESPONSE', 'STRING', 'OUT');
  add_param('dtl', 'GET', 'OUT_DESCRIPTION', 'OUT_DESCRIPTION', 'RESPONSE', 'STRING', 'OUT');
  add_param('dtl', 'GET', 'P_OUTPUT', 'P_OUTPUT', 'RESPONSE', 'RESULTSET', 'OUT');

  COMMIT;
END;
/

/* =======================================================================
   JSON PAYLOAD SAMPLES
   Request body (process and search):
   {"payload": "<JSON below, encrypted with fs_encrypt_data_large_time>"}

   ---- POST HDR
   {"smac_payment_hdr_id":1,"smac_payment_ref_number":"SMAC-PAY-2026-000001",
    "status_id":1,"requester_guid":"GUID123","supplier_id":1001,
    "supplier_number":"SUP001","supplier_name":"ABC LLC",
    "smac_request_type":"NEW","material_category_code":"CAT001",
    "material_category_name":"Pipes","accuracy_accept":"Y","nws_terms_accept":"Y",
    "created_by":"user@example.com","last_updated_by":"user@example.com",
    "last_updated_login":"user@example.com"}

   ---- POST DTL
   {"smac_hdr_id":1,"product_code":"P001","product_name":"PVC Pipe",
    "product_amount":12.500,"created_by":"user@example.com",
    "last_updated_by":"user@example.com","last_updated_login":"user@example.com"}

   ---- PUT HDR (x-session-id = header ID)
   {"object_version_num":0,"status_id":2,"current_stage_no":1,
    "last_updated_by":"user@example.com","last_updated_login":"user@example.com"}

   ---- PUT DTL (x-session-id = line ID)
   {"product_amount":13.750,"last_updated_by":"user@example.com",
    "last_updated_login":"user@example.com"}

   ---- DELETE (x-session-id = header or line ID)
   {"last_updated_by":"user@example.com","last_updated_login":"user@example.com"}

   ---- search HDR
   {"in_limit":10,"in_offset":0,"p_keyword":"","p_status_id":0,"p_supplier_id":0,
    "p_requester_guid":"","p_smac_request_type":"","p_from_date":"","p_to_date":"",
    "p_smac_hdr_id":0}

   ---- search DTL
   {"in_limit":10,"in_offset":0,"p_keyword":"","p_smac_hdr_id":1,
    "p_smac_dtl_id":0}
   ======================================================================= */
```


## D. NWS_SMAC_PAYMENT_PKG – package spec, helpers (`lock_header`, `refresh_totals`, `next_ref_number`), `process_data`
**Source file:** `03_NWS_SMAC_PAYMENT_PKG.sql` (lines 103-317)

```sql
-- ------------------------------------------------------------- PACKAGE SPEC
CREATE OR REPLACE PACKAGE nws_smac_payment_pkg IS

    -- process_data / get_data : p_method, p_entity_type ('HDR'/'DTL') and p_primarykey arrive encrypted
    -- get_data_detail         : p_entity_type plain, p_header_id encrypted

    PROCEDURE process_data (
        p_method        IN     VARCHAR2,
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     BLOB,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE post_data (
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE put_data (
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE delete_data (
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE get_data (
        p_entity_type   IN  VARCHAR2,
        p_data          IN  BLOB,
        out_status      OUT VARCHAR2,
        out_description OUT VARCHAR2,
        out_has_next    OUT VARCHAR2,
        out_total_count OUT NUMBER,
        out_count       OUT NUMBER,
        p_output        OUT SYS_REFCURSOR
    );

    PROCEDURE get_data_detail (
        p_entity_type   IN  VARCHAR2,
        p_header_id     IN  VARCHAR2,
        p_detail_id     IN  VARCHAR2 DEFAULT NULL,
        out_status      OUT VARCHAR2,
        out_description OUT VARCHAR2,
        p_output        OUT SYS_REFCURSOR
    );

END nws_smac_payment_pkg;
/

-- ------------------------------------------------------------- PACKAGE BODY
CREATE OR REPLACE PACKAGE BODY nws_smac_payment_pkg IS

    -- Decrypts a short token; p_err_code = 'S' or 'E'
    PROCEDURE decrypt_token (
        p_token    IN  VARCHAR2,
        p_value    OUT VARCHAR2,
        p_err_code OUT VARCHAR2,
        p_err_msg  OUT VARCHAR2
    ) IS
        lv_result VARCHAR2(4000);
    BEGIN
        lv_result := fs_security_pkg.fs_decrypt_data_time(p_token);
        fs_security_pkg.check_decryption_error(lv_result, p_err_code, p_err_msg);

        IF p_err_code = 'S' THEN
            p_value := lv_result;
        END IF;
    END decrypt_token;

    -- Reads $.payload from the request body and decrypts it
    PROCEDURE decrypt_payload (
        p_data     IN  BLOB,
        p_json     OUT VARCHAR2,
        p_err_code OUT VARCHAR2,
        p_err_msg  OUT VARCHAR2
    ) IS
        lv_body    VARCHAR2(32767);
        lv_payload VARCHAR2(32767);
        lv_result  VARCHAR2(32767);
    BEGIN
        lv_body    := UTL_RAW.cast_to_varchar2(DBMS_LOB.SUBSTR(p_data, 32767, 1));
        lv_payload := JSON_VALUE(lv_body, '$.payload' RETURNING VARCHAR2(32767));

        IF lv_payload IS NULL THEN
            p_err_code := 'E';
            p_err_msg  := 'Payload is NULL or missing from request';
            RETURN;
        END IF;

        lv_result := fs_security_pkg.fs_decrypt_data_large_time(lv_payload);
        fs_security_pkg.check_decryption_error(lv_result, p_err_code, p_err_msg);

        IF p_err_code = 'S' THEN
            p_json := lv_result;
        END IF;
    EXCEPTION
        WHEN OTHERS THEN
            p_err_code := 'E';
            p_err_msg  := 'Failed to read payload: ' || SQLERRM;
    END decrypt_payload;

    -- Locks the header so concurrent line changes cannot corrupt the totals
    PROCEDURE lock_header (p_hdr_id IN NUMBER) IS
        lv_id NUMBER;
    BEGIN
        SELECT smac_payment_hdr_id
          INTO lv_id
          FROM nws_smac_payment_hdr_t
         WHERE smac_payment_hdr_id = p_hdr_id
           FOR UPDATE;
    END lock_header;

    -- Header line count and total always follow the detail lines
    PROCEDURE refresh_totals (
        p_hdr_id IN NUMBER,
        p_user   IN VARCHAR2,
        p_login  IN VARCHAR2
    ) IS
    BEGIN
        UPDATE nws_smac_payment_hdr_t h
           SET (h.no_of_line, h.total_amount) =
               (SELECT COUNT(*), NVL(SUM(d.product_amount), 0)
                  FROM nws_smac_payment_dtl_t d
                 WHERE d.smac_payment_hdr_id = p_hdr_id),
               h.last_updated_by    = NVL(p_user, h.last_updated_by),
               h.last_updated_date  = SYSDATE,
               h.last_updated_login = NVL(p_login, h.last_updated_login)
         WHERE h.smac_payment_hdr_id = p_hdr_id;
    END refresh_totals;

    -- Reference number, restarting each year (counter: nws_ref_counter_t)
    FUNCTION next_ref_number RETURN VARCHAR2 IS
        lv_year NUMBER;
        lv_no   NUMBER;
    BEGIN
        nws_ref_number_pkg.next_number('SMAC_PAYMENT', lv_year, lv_no);

        RETURN 'SMAC-PAY-' || lv_year || '-' || LPAD(lv_no, GREATEST(6, LENGTH(lv_no)), '0');
    END next_ref_number;

    -- ========================================================== PROCESS_DATA
    PROCEDURE process_data (
        p_method        IN     VARCHAR2,
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     BLOB,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    ) IS
        lv_entity     VARCHAR2(4000);
        lv_method     VARCHAR2(4000);
        lv_primarykey VARCHAR2(4000);
        lv_json       VARCHAR2(32767);
    BEGIN
        decrypt_token(p_entity_type, lv_entity, p_err_code, p_err_msg);
        IF p_err_code = 'E' THEN RETURN; END IF;

        IF lv_entity IS NULL OR lv_entity NOT IN ('HDR', 'DTL') THEN
            p_err_code := 'E';
            p_err_msg  := 'Invalid entity type: ' || lv_entity;
            RETURN;
        END IF;

        decrypt_token(p_method, lv_method, p_err_code, p_err_msg);
        IF p_err_code = 'E' THEN RETURN; END IF;

        IF lv_method IS NULL OR lv_method NOT IN ('POST', 'PUT', 'DELETE') THEN
            p_err_code := 'E';
            p_err_msg  := 'Invalid HTTP method: ' || lv_method;
            RETURN;
        END IF;

        IF lv_method IN ('PUT', 'DELETE') THEN
            IF p_primarykey IS NULL THEN
                p_err_code := 'E';
                p_err_msg  := 'Primary key is required to perform this operation';
                RETURN;
            END IF;

            decrypt_token(p_primarykey, lv_primarykey, p_err_code, p_err_msg);
            IF p_err_code = 'E' THEN RETURN; END IF;

            p_primarykey := lv_primarykey;
        END IF;

        decrypt_payload(p_data, lv_json, p_err_code, p_err_msg);
        IF p_err_code = 'E' THEN RETURN; END IF;

        IF lv_method = 'POST' THEN
            post_data(lv_entity, p_primarykey, lv_json, p_err_code, p_err_msg);
        ELSIF lv_method = 'PUT' THEN
            put_data(lv_entity, p_primarykey, lv_json, p_err_code, p_err_msg);
        ELSE
            delete_data(lv_entity, p_primarykey, lv_json, p_err_code, p_err_msg);
        END IF;
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in process_data: ' || SQLERRM;
    END process_data;
```


## E. NWS_SMAC_PAYMENT_PKG – `delete_data`
**Source file:** `03_NWS_SMAC_PAYMENT_PKG.sql` (lines 695-753)

```sql
    -- =========================================================== DELETE_DATA
    PROCEDURE delete_data (
        p_entity_type   IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    ) IS
        lv_id     NUMBER;
        lv_hdr_id NUMBER;
    BEGIN
        lv_id := TO_NUMBER(p_primarykey);

        IF p_entity_type = 'HDR' THEN
            DELETE FROM nws_smac_payment_dtl_t WHERE smac_payment_hdr_id = lv_id;
            DELETE FROM nws_smac_payment_hdr_t WHERE smac_payment_hdr_id = lv_id;

            IF SQL%ROWCOUNT = 0 THEN
                ROLLBACK;
                p_err_code := 'E';
                p_err_msg  := 'Record not found - ID: ' || lv_id;
                RETURN;
            END IF;

        ELSIF p_entity_type = 'DTL' THEN
            SELECT MAX(smac_payment_hdr_id)
              INTO lv_hdr_id
              FROM nws_smac_payment_dtl_t
             WHERE smac_payment_dtl_id = lv_id;

            IF lv_hdr_id IS NULL THEN
                p_err_code := 'E';
                p_err_msg  := 'Record not found - ID: ' || lv_id;
                RETURN;
            END IF;

            lock_header(lv_hdr_id);

            DELETE FROM nws_smac_payment_dtl_t WHERE smac_payment_dtl_id = lv_id;

            refresh_totals(lv_hdr_id,
                           JSON_VALUE(p_data, '$.last_updated_by'),
                           JSON_VALUE(p_data, '$.last_updated_login'));
        ELSE
            p_err_code := 'E';
            p_err_msg  := 'Invalid entity type: ' || p_entity_type;
            RETURN;
        END IF;

        COMMIT;
        p_err_code := 'S';
        p_err_msg  := 'Information deleted successfully.';
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in delete_data (' || p_entity_type || '): ' || SQLERRM;
    END delete_data;
```


## F. NWS_SMAC_PAYMENT_PKG – ORDS module (`/smacpayment/`)
**Source file:** `03_NWS_SMAC_PAYMENT_PKG.sql` (lines 984-1200)

```sql
-- --------------------------------------------------------------- ORDS MODULE
-- Base path /smacpayment/ : search (POST), process (POST), dtl (GET)
DECLARE
  c_module CONSTANT VARCHAR2(30) := 'NWSSmacPayment';

  PROCEDURE add_param (
    p_pattern VARCHAR2, p_method VARCHAR2, p_name VARCHAR2, p_bind VARCHAR2,
    p_source  VARCHAR2, p_type   VARCHAR2, p_access VARCHAR2
  ) IS
  BEGIN
    ORDS.DEFINE_PARAMETER(
        p_module_name        => c_module,
        p_pattern            => p_pattern,
        p_method             => p_method,
        p_name               => p_name,
        p_bind_variable_name => p_bind,
        p_source_type        => p_source,
        p_param_type         => p_type,
        p_access_method      => p_access);
  END add_param;
BEGIN
  ORDS.DEFINE_MODULE(
      p_module_name    => c_module,
      p_base_path      => '/smacpayment/',
      p_items_per_page => 25,
      p_status         => 'PUBLISHED',
      p_comments       => 'SMAC payment');

  -- search : paginated list
  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'search');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'search',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_payment_pkg.get_data(
    p_entity_type   => :P_ENTITY_TYPE,
    p_data          => :body,
    out_status      => :OUT_STATUS,
    out_description => :OUT_DESCRIPTION,
    out_has_next    => :OUT_HAS_NEXT,
    out_total_count => :OUT_TOTAL_COUNT,
    out_count       => :OUT_COUNT,
    p_output        => :P_OUTPUT
  );
END;');
  add_param('search', 'POST', 'x-entity-type', 'P_ENTITY_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('search', 'POST', 'OUT_STATUS', 'OUT_STATUS', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_DESCRIPTION', 'OUT_DESCRIPTION', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_HAS_NEXT', 'OUT_HAS_NEXT', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_TOTAL_COUNT', 'OUT_TOTAL_COUNT', 'RESPONSE', 'INT', 'OUT');
  add_param('search', 'POST', 'OUT_COUNT', 'OUT_COUNT', 'RESPONSE', 'INT', 'OUT');
  add_param('search', 'POST', 'P_OUTPUT', 'P_OUTPUT', 'RESPONSE', 'RESULTSET', 'OUT');

  -- process : POST / PUT / DELETE
  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'process');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'process',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_payment_pkg.process_data(
    p_method        => :P_METHOD,
    p_entity_type   => :P_ENTITY_TYPE,
    p_primarykey    => :P_PRIMARYKEY,
    p_data          => :body,
    p_err_code      => :P_ERR_CODE,
    p_err_msg       => :P_ERR_MSG
  );
END;');
  add_param('process', 'POST', 'x-session-code', 'P_METHOD', 'HEADER', 'STRING', 'IN');
  add_param('process', 'POST', 'x-entity-type', 'P_ENTITY_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('process', 'POST', 'x-session-id', 'P_PRIMARYKEY', 'HEADER', 'STRING', 'INOUT');
  add_param('process', 'POST', 'P_ERR_CODE', 'P_ERR_CODE', 'RESPONSE', 'STRING', 'OUT');
  add_param('process', 'POST', 'P_ERR_MSG', 'P_ERR_MSG', 'RESPONSE', 'STRING', 'OUT');

  -- dtl : header, or lines of one header
  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'dtl');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'dtl',
      p_method         => 'GET',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_payment_pkg.get_data_detail(
    p_entity_type   => :P_ENTITY_TYPE,
    p_header_id     => :P_HEADER_ID,
    p_detail_id     => :P_DETAIL_ID,
    out_status      => :OUT_STATUS,
    out_description => :OUT_DESCRIPTION,
    p_output        => :P_OUTPUT
  );
END;');
  add_param('dtl', 'GET', 'x-entity-type', 'P_ENTITY_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('dtl', 'GET', 'x-session-id', 'P_HEADER_ID', 'HEADER', 'STRING', 'IN');
  add_param('dtl', 'GET', 'x-detail-id', 'P_DETAIL_ID', 'HEADER', 'STRING', 'IN');
  add_param('dtl', 'GET', 'OUT_STATUS', 'OUT_STATUS', 'RESPONSE', 'STRING', 'OUT');
  add_param('dtl', 'GET', 'OUT_DESCRIPTION', 'OUT_DESCRIPTION', 'RESPONSE', 'STRING', 'OUT');
  add_param('dtl', 'GET', 'P_OUTPUT', 'P_OUTPUT', 'RESPONSE', 'RESULTSET', 'OUT');

  COMMIT;
END;
/

/* =======================================================================
   JSON PAYLOAD SAMPLES
   Request body (process and search):
   {"payload": "<JSON below, encrypted with fs_encrypt_data_large_time>"}

   ---- POST HDR
   {"request_date":"2026-12-03","material_category_code":"CAT001",
    "material_category_name":"Pipes","status_id":1,"requester_guid":"GUID123",
    "requester_name":"Test User","cr_number":"1234567","supplier_id":1001,
    "supplier_number":"SUP001","supplier_name":"ABC LLC",
    "supplier_email_id":"abc@example.com","supplier_type":"LOCAL",
    "previous_expiry_date":"2026-12-31","new_expiry_date":"2027-12-31",
    "renewal_eligible_date":"2026-10-01","description":"Renewal",
    "created_by":"user@example.com","last_updated_by":"user@example.com",
    "last_updated_login":"user@example.com"}

   ---- POST DTL
   {"smac_payment_hdr_id":1,"product_code":"P001","product_name":"PVC Pipe",
    "product_amount":12.500,"created_by":"user@example.com",
    "last_updated_by":"user@example.com","last_updated_login":"user@example.com"}

   ---- PUT HDR (payment update; x-session-id = header ID)
   {"object_version_num":0,"status_id":2,"payment_status":"PAID",
    "payment_transaction_id":"TXN001","payment_date":"2026-12-03T14:30:00",
    "payment_mode":"ONLINE","last_updated_by":"user@example.com",
    "last_updated_login":"user@example.com"}

   ---- PUT DTL (x-session-id = line ID)
   {"product_amount":13.750,"last_updated_by":"user@example.com",
    "last_updated_login":"user@example.com"}

   ---- DELETE (x-session-id = header or line ID)
   {"last_updated_by":"user@example.com","last_updated_login":"user@example.com"}

   ---- search HDR
   {"in_limit":10,"in_offset":0,"p_keyword":"","p_status_id":0,"p_supplier_id":0,
    "p_requester_guid":"","p_payment_status":"","p_from_date":"","p_to_date":"",
    "p_smac_payment_hdr_id":0}

   ---- search DTL
   {"in_limit":10,"in_offset":0,"p_keyword":"","p_smac_payment_hdr_id":1,
    "p_smac_payment_dtl_id":0}
   ======================================================================= */
```


## G. Not embedded (read from source): `post_data`, `put_data`, `get_data`, `get_data_detail`
SMAC request: `post_data` lines 372-625, `put_data` 626-857, `get_data` 915-1070, `get_data_detail` 1071-1158. SMAC payment: `post_data` 318-514, `put_data` 515-694, `get_data` 754-900, `get_data_detail` 901-983. The `get_data` shape (`fail()` helper, count, `OFFSET … FETCH NEXT`, `out_has_next`) is shown in full in R16.
