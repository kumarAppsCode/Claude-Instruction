# R14 – Simple setup / master table: table + view + package + ORDS (template)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Server · **Technology:** SQL / PL-SQL + ORDS · **Used by VBCS:** a Smart Search list page + Add/Edit for a setup table (hazard setup is the sample)

## Shape (identical for every entity)
| Part | Name pattern | Notes |
|---|---|---|
| Sequence | `nws_<name>_s` | `NOCACHE NOCYCLE` |
| Table | `nws_<name>_t` | PK, business columns, `object_version_number`, `created_by/date`, `last_updated_by/date/login` – **columns change per application** |
| Unique index | `nws_<name>_u1` | business uniqueness |
| View | `nws_<name>_v` | what `get_data` reads |
| Package | `nws_<name>_pkg` | `process_data`, `post_data`, `put_data`, `delete_data`, `get_data`, `get_data_detail` |
| ORDS module | `NWS<Name>` | base path `/<name>/`, templates `search` (POST), `process` (POST), `dtl` (GET) |

## Procedure contract
| Procedure | Inputs (encrypted by VBCS) | Behaviour |
|---|---|---|
| `process_data` | `p_method` (`POST`/`PUT`/`DELETE`), `p_primarykey` (for PUT / DELETE), `p_data` BLOB `{"payload": "…"}` | Decrypts method, key, payload; routes to post / put / delete |
| `post_data` / `put_data` | decrypted JSON | Validate, `INSERT` / `UPDATE … WHERE id AND object_version_number`, set `p_err_code`, `p_err_msg`, COMMIT |
| `delete_data` | decrypted key | `DELETE`, row-count check, COMMIT |
| `get_data` | `p_data` BLOB (encrypted search payload) | Paginated search; returns `out_status`, `out_description`, `out_has_next`, `out_total_count`, `out_count`, `p_output` |
| `get_data_detail` | `p_header_id` (encrypted) | One row for the edit page |

ORDS parameters (setup module): `x-session-code` (method), `x-session-id` (primary key, INOUT), response `P_ERR_CODE` / `P_ERR_MSG`; search response `OUT_STATUS`, `OUT_DESCRIPTION`, `OUT_HAS_NEXT`, `OUT_TOTAL_COUNT`, `OUT_COUNT`, `P_OUTPUT` (result set).

## VBCS mapping
`searchAc` → `search`; `deleteBtnOkAC` / Add-Edit save → `process` (headers `x-session-code`, `x-session-id`); edit page load → `dtl`. Endpoint names in VBCS are defined in the service connection and are application-specific.

## Per-application change
Table and column names, validations, unique keys, view columns, ORDS module / base path, search filters. Everything else is copied.

## Code (SAMPLE – columns will change)
**Source file:** `02_NWS_SMAC_HAZARD_SETUP_PKG.sql`

```sql
-- ============================================================================
-- SMAC HAZARD SETUP : sequence, table, index, view, package, ORDS
-- Security: FS_SECURITY_PKG (timed tokens)
-- ============================================================================
-- Connect as the ORDS-enabled schema.
SET DEFINE OFF

-- ----------------------------------------------------------------- SEQUENCE
CREATE SEQUENCE nws_smac_hazard_setup_s START WITH 1 INCREMENT BY 1 NOCACHE NOCYCLE;

-- -------------------------------------------------------------------- TABLE
CREATE TABLE nws_smac_hazard_setup_t (
    hazard_setup_id         NUMBER              NOT NULL,
    object_version_number   NUMBER DEFAULT 0,
    hazard_classification   VARCHAR2(500)       NOT NULL,
    description             VARCHAR2(300),
    active_flag             VARCHAR2(1) DEFAULT 'Y',
    created_by              VARCHAR2(250)       NOT NULL,
    creation_date           DATE DEFAULT SYSDATE NOT NULL,
    last_updated_by         VARCHAR2(250)       NOT NULL,
    last_updated_date       DATE DEFAULT SYSDATE NOT NULL,
    last_updated_login      VARCHAR2(250)       NOT NULL,
    CONSTRAINT nws_smac_hazard_pk PRIMARY KEY (hazard_setup_id),
    CONSTRAINT nws_smac_hazard_act_ck CHECK (active_flag IN ('Y', 'N'))
);

-- -------------------------------------------------------------------- INDEX
CREATE UNIQUE INDEX nws_smac_hazard_u1
    ON nws_smac_hazard_setup_t (UPPER(TRIM(hazard_classification)));

-- --------------------------------------------------------------------- VIEW
CREATE OR REPLACE VIEW nws_smac_hazard_setup_v AS
SELECT hazard_setup_id,
       object_version_number,
       hazard_classification,
       description,
       active_flag,
       created_by,
       creation_date,
       last_updated_by,
       last_updated_date,
       last_updated_login
  FROM nws_smac_hazard_setup_t;

-- ------------------------------------------------------------- PACKAGE SPEC
CREATE OR REPLACE PACKAGE nws_smac_hazard_setup_pkg IS

    -- p_method and p_primarykey arrive encrypted
    PROCEDURE process_data (
        p_method        IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     BLOB,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE post_data (
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE put_data (
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE delete_data (
        p_primarykey    IN OUT VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    );

    PROCEDURE get_data (
        p_data          IN  BLOB,
        out_status      OUT VARCHAR2,
        out_description OUT VARCHAR2,
        out_has_next    OUT VARCHAR2,
        out_total_count OUT NUMBER,
        out_count       OUT NUMBER,
        p_output        OUT SYS_REFCURSOR
    );

    -- p_hazard_setup_id: encrypted
    PROCEDURE get_data_detail (
        p_hazard_setup_id IN  VARCHAR2,
        out_status        OUT VARCHAR2,
        out_description   OUT VARCHAR2,
        p_output          OUT SYS_REFCURSOR
    );

END nws_smac_hazard_setup_pkg;
/

-- ------------------------------------------------------------- PACKAGE BODY
CREATE OR REPLACE PACKAGE BODY nws_smac_hazard_setup_pkg IS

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

    -- ========================================================== PROCESS_DATA
    PROCEDURE process_data (
        p_method        IN     VARCHAR2,
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     BLOB,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    ) IS
        lv_method     VARCHAR2(4000);
        lv_primarykey VARCHAR2(4000);
        lv_json       VARCHAR2(32767);
    BEGIN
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
            post_data(p_primarykey, lv_json, p_err_code, p_err_msg);
        ELSIF lv_method = 'PUT' THEN
            put_data(p_primarykey, lv_json, p_err_code, p_err_msg);
        ELSE
            delete_data(p_primarykey, p_err_code, p_err_msg);
        END IF;
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in process_data: ' || SQLERRM;
    END process_data;

    -- ============================================================= POST_DATA
    PROCEDURE post_data (
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    ) IS
        lv_id             NUMBER;
        lv_count          NUMBER;
        lv_classification nws_smac_hazard_setup_t.hazard_classification%TYPE;
        lv_description    nws_smac_hazard_setup_t.description%TYPE;
        lv_active_flag    VARCHAR2(10);
        lv_created_by     VARCHAR2(250);
        lv_updated_by     VARCHAR2(250);
        lv_updated_login  VARCHAR2(250);
    BEGIN
        lv_classification := TRIM(JSON_VALUE(p_data, '$.hazard_classification'));
        lv_description    := JSON_VALUE(p_data, '$.description');
        lv_active_flag    := UPPER(NVL(TRIM(JSON_VALUE(p_data, '$.active_flag')), 'Y'));
        lv_created_by     := JSON_VALUE(p_data, '$.created_by');
        lv_updated_by     := JSON_VALUE(p_data, '$.last_updated_by');
        lv_updated_login  := JSON_VALUE(p_data, '$.last_updated_login');

        IF lv_created_by IS NULL OR lv_updated_by IS NULL OR lv_updated_login IS NULL THEN
            p_err_code := 'E';
            p_err_msg  := 'Required fields missing: created_by, last_updated_by, last_updated_login';
            RETURN;
        END IF;

        IF lv_classification IS NULL THEN
            p_err_code := 'E';
            p_err_msg  := 'Hazard Classification is mandatory';
            RETURN;
        END IF;

        IF lv_active_flag NOT IN ('Y', 'N') THEN
            p_err_code := 'E';
            p_err_msg  := 'Active flag must be Y or N';
            RETURN;
        END IF;

        SELECT COUNT(*)
          INTO lv_count
          FROM nws_smac_hazard_setup_t
         WHERE UPPER(TRIM(hazard_classification)) = UPPER(lv_classification);

        IF lv_count > 0 THEN
            p_err_code := 'E';
            p_err_msg  := 'Hazard Classification already exists: ' || lv_classification;
            RETURN;
        END IF;

        lv_id := nws_smac_hazard_setup_s.NEXTVAL;

        INSERT INTO nws_smac_hazard_setup_t (
            hazard_setup_id, object_version_number,
            hazard_classification, description, active_flag,
            created_by, creation_date,
            last_updated_by, last_updated_date, last_updated_login
        ) VALUES (
            lv_id, 0,
            lv_classification, lv_description, lv_active_flag,
            lv_created_by, SYSDATE,
            lv_updated_by, SYSDATE, lv_updated_login
        );

        p_primarykey := fs_security_pkg.fs_encrypt_data_time(TO_CHAR(lv_id));
        COMMIT;
        p_err_code := 'S';
        p_err_msg  := 'Information created successfully.';
    EXCEPTION
        WHEN DUP_VAL_ON_INDEX THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Duplicate record - Hazard Classification already exists';
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in post_data: ' || SQLERRM;
    END post_data;

    -- ============================================================== PUT_DATA
    PROCEDURE put_data (
        p_primarykey    IN OUT VARCHAR2,
        p_data          IN     VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    ) IS
        lv_id             NUMBER;
        lv_count          NUMBER;
        lv_version        NUMBER;
        lv_classification nws_smac_hazard_setup_t.hazard_classification%TYPE;
        lv_description    nws_smac_hazard_setup_t.description%TYPE;
        lv_active_flag    VARCHAR2(10);
        lv_updated_by     VARCHAR2(250);
        lv_updated_login  VARCHAR2(250);
    BEGIN
        lv_id             := TO_NUMBER(p_primarykey);
        lv_version        := TO_NUMBER(JSON_VALUE(p_data, '$.object_version_num'));
        lv_classification := TRIM(JSON_VALUE(p_data, '$.hazard_classification'));
        lv_description    := JSON_VALUE(p_data, '$.description');
        lv_active_flag    := UPPER(TRIM(JSON_VALUE(p_data, '$.active_flag')));
        lv_updated_by     := JSON_VALUE(p_data, '$.last_updated_by');
        lv_updated_login  := JSON_VALUE(p_data, '$.last_updated_login');

        IF lv_active_flag NOT IN ('Y', 'N') THEN
            p_err_code := 'E';
            p_err_msg  := 'Active flag must be Y or N';
            RETURN;
        END IF;

        IF lv_classification IS NOT NULL THEN
            SELECT COUNT(*)
              INTO lv_count
              FROM nws_smac_hazard_setup_t
             WHERE UPPER(TRIM(hazard_classification)) = UPPER(lv_classification)
               AND hazard_setup_id != lv_id;

            IF lv_count > 0 THEN
                p_err_code := 'E';
                p_err_msg  := 'Hazard Classification already exists: ' || lv_classification;
                RETURN;
            END IF;
        END IF;

        UPDATE nws_smac_hazard_setup_t
           SET hazard_classification = NVL(lv_classification, hazard_classification),
               description           = NVL(lv_description, description),
               active_flag           = NVL(lv_active_flag, active_flag),
               object_version_number = NVL(object_version_number, 0) + 1,
               last_updated_by       = NVL(lv_updated_by, last_updated_by),
               last_updated_date     = SYSDATE,
               last_updated_login    = NVL(lv_updated_login, last_updated_login)
         WHERE hazard_setup_id = lv_id
           AND (lv_version IS NULL OR NVL(object_version_number, 0) = lv_version);

        IF SQL%ROWCOUNT = 0 THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Record not found, or changed by another user. Please refresh and try again.';
            RETURN;
        END IF;

        COMMIT;
        p_err_code := 'S';
        p_err_msg  := 'Information updated successfully.';
    EXCEPTION
        WHEN DUP_VAL_ON_INDEX THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Duplicate record - Hazard Classification already exists';
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in put_data: ' || SQLERRM;
    END put_data;

    -- =========================================================== DELETE_DATA
    PROCEDURE delete_data (
        p_primarykey    IN OUT VARCHAR2,
        p_err_code      OUT    VARCHAR2,
        p_err_msg       OUT    VARCHAR2
    ) IS
        lv_id NUMBER;
    BEGIN
        lv_id := TO_NUMBER(p_primarykey);

        DELETE FROM nws_smac_hazard_setup_t WHERE hazard_setup_id = lv_id;

        IF SQL%ROWCOUNT = 0 THEN
            p_err_code := 'E';
            p_err_msg  := 'Record not found - ID: ' || lv_id;
            RETURN;
        END IF;

        COMMIT;
        p_err_code := 'S';
        p_err_msg  := 'Information deleted successfully.';
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in delete_data: ' || SQLERRM;
    END delete_data;

    -- ============================================================== GET_DATA
    PROCEDURE get_data (
        p_data          IN  BLOB,
        out_status      OUT VARCHAR2,
        out_description OUT VARCHAR2,
        out_has_next    OUT VARCHAR2,
        out_total_count OUT NUMBER,
        out_count       OUT NUMBER,
        p_output        OUT SYS_REFCURSOR
    ) IS
        lv_json        VARCHAR2(32767);
        lv_err_code    VARCHAR2(1);
        lv_err_msg     VARCHAR2(4000);
        lv_limit       NUMBER;
        lv_offset      NUMBER;
        lv_keyword     VARCHAR2(500);
        lv_active_flag VARCHAR2(1);
        lv_id          NUMBER;

        PROCEDURE fail (p_msg IN VARCHAR2) IS
        BEGIN
            out_status      := 'ERROR';
            out_description := p_msg;
            out_has_next    := 'N';
            out_total_count := 0;
            out_count       := 0;
            OPEN p_output FOR SELECT * FROM dual WHERE 1 = 2;
        END fail;
    BEGIN
        decrypt_payload(p_data, lv_json, lv_err_code, lv_err_msg);
        IF lv_err_code = 'E' THEN
            fail(lv_err_msg);
            RETURN;
        END IF;

        lv_limit       := NVL(TO_NUMBER(JSON_VALUE(lv_json, '$.in_limit')), 10);
        lv_offset      := NVL(TO_NUMBER(JSON_VALUE(lv_json, '$.in_offset')), 0);
        lv_keyword     := UPPER(TRIM(JSON_VALUE(lv_json, '$.p_keyword')));
        lv_active_flag := UPPER(TRIM(JSON_VALUE(lv_json, '$.p_active_flag')));
        lv_id          := NULLIF(TO_NUMBER(JSON_VALUE(lv_json, '$.p_hazard_setup_id')), 0);

        SELECT COUNT(*)
          INTO out_total_count
          FROM nws_smac_hazard_setup_v v
         WHERE (lv_id IS NULL OR v.hazard_setup_id = lv_id)
           AND (lv_active_flag IS NULL OR v.active_flag = lv_active_flag)
           AND (lv_keyword IS NULL
                OR INSTR(UPPER(v.hazard_classification), lv_keyword) > 0
                OR INSTR(UPPER(v.description), lv_keyword) > 0);

        OPEN p_output FOR
            SELECT v.hazard_setup_id, v.object_version_number,
                   v.hazard_classification, v.description, v.active_flag,
                   v.created_by, v.creation_date,
                   v.last_updated_by, v.last_updated_date, v.last_updated_login
              FROM nws_smac_hazard_setup_v v
             WHERE (lv_id IS NULL OR v.hazard_setup_id = lv_id)
               AND (lv_active_flag IS NULL OR v.active_flag = lv_active_flag)
               AND (lv_keyword IS NULL
                    OR INSTR(UPPER(v.hazard_classification), lv_keyword) > 0
                    OR INSTR(UPPER(v.description), lv_keyword) > 0)
             ORDER BY v.creation_date DESC, v.hazard_setup_id DESC
            OFFSET lv_offset ROWS FETCH NEXT lv_limit ROWS ONLY;

        out_count       := LEAST(lv_limit, GREATEST(out_total_count - lv_offset, 0));
        out_has_next    := CASE WHEN lv_offset + out_count < out_total_count THEN 'Y' ELSE 'N' END;
        out_status      := 'SUCCESS';
        out_description := 'Records retrieved successfully';
    EXCEPTION
        WHEN OTHERS THEN
            fail('Unexpected error in get_data: ' || SQLERRM);
    END get_data;

    -- ======================================================= GET_DATA_DETAIL
    PROCEDURE get_data_detail (
        p_hazard_setup_id IN  VARCHAR2,
        out_status        OUT VARCHAR2,
        out_description   OUT VARCHAR2,
        p_output          OUT SYS_REFCURSOR
    ) IS
        lv_decrypted VARCHAR2(4000);
        lv_id        NUMBER;

        PROCEDURE fail (p_msg IN VARCHAR2) IS
        BEGIN
            out_status      := 'ERROR';
            out_description := p_msg;
            OPEN p_output FOR SELECT * FROM dual WHERE 1 = 2;
        END fail;
    BEGIN
        lv_decrypted := fs_security_pkg.fs_decrypt_data(p_hazard_setup_id);

        IF lv_decrypted IS NULL OR lv_decrypted LIKE 'ERROR:%' THEN
            fail(NVL(lv_decrypted, 'Hazard Setup ID is required'));
            RETURN;
        END IF;

        -- remove quotes, then keep the part after the last '|' (if any)
        lv_decrypted := REPLACE(REPLACE(lv_decrypted, '"', ''), '''', '');
        lv_id        := TO_NUMBER(SUBSTR(lv_decrypted, INSTR(lv_decrypted, '|', -1) + 1));

        OPEN p_output FOR
            SELECT v.hazard_setup_id, v.object_version_number,
                   v.hazard_classification, v.description, v.active_flag,
                   v.created_by, v.creation_date,
                   v.last_updated_by, v.last_updated_date, v.last_updated_login
              FROM nws_smac_hazard_setup_v v
             WHERE v.hazard_setup_id = lv_id;

        out_status      := 'SUCCESS';
        out_description := 'Records retrieved successfully';
    EXCEPTION
        WHEN OTHERS THEN
            fail('Unexpected error in get_data_detail: ' || SQLERRM);
    END get_data_detail;

END nws_smac_hazard_setup_pkg;
/

SHOW ERRORS PACKAGE nws_smac_hazard_setup_pkg
SHOW ERRORS PACKAGE BODY nws_smac_hazard_setup_pkg

-- --------------------------------------------------------------- ORDS MODULE
-- Base path /smachazardsetup/ : search (POST), process (POST), dtl (GET)
BEGIN
  ORDS.DEFINE_MODULE(
      p_module_name    => 'NWSSmacHazardSetup',
      p_base_path      => '/smachazardsetup/',
      p_items_per_page => 25,
      p_status         => 'PUBLISHED',
      p_comments       => 'SMAC hazard setup');

  -- search : paginated list (get_data)
  ORDS.DEFINE_TEMPLATE(
      p_module_name => 'NWSSmacHazardSetup',
      p_pattern     => 'search');

  ORDS.DEFINE_HANDLER(
      p_module_name    => 'NWSSmacHazardSetup',
      p_pattern        => 'search',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_hazard_setup_pkg.get_data(
    p_data            => :body,
    out_status        => :OUT_STATUS,
    out_description   => :OUT_DESCRIPTION,
    out_has_next      => :OUT_HAS_NEXT,
    out_total_count   => :OUT_TOTAL_COUNT,
    out_count         => :OUT_COUNT,
    p_output          => :P_OUTPUT
  );
END;'
      );

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'search',
      p_method             => 'POST',
      p_name               => 'OUT_STATUS',
      p_bind_variable_name => 'OUT_STATUS',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'STRING',
      p_access_method      => 'OUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'search',
      p_method             => 'POST',
      p_name               => 'OUT_DESCRIPTION',
      p_bind_variable_name => 'OUT_DESCRIPTION',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'STRING',
      p_access_method      => 'OUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'search',
      p_method             => 'POST',
      p_name               => 'OUT_HAS_NEXT',
      p_bind_variable_name => 'OUT_HAS_NEXT',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'STRING',
      p_access_method      => 'OUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'search',
      p_method             => 'POST',
      p_name               => 'OUT_TOTAL_COUNT',
      p_bind_variable_name => 'OUT_TOTAL_COUNT',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'INT',
      p_access_method      => 'OUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'search',
      p_method             => 'POST',
      p_name               => 'OUT_COUNT',
      p_bind_variable_name => 'OUT_COUNT',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'INT',
      p_access_method      => 'OUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'search',
      p_method             => 'POST',
      p_name               => 'P_OUTPUT',
      p_bind_variable_name => 'P_OUTPUT',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'RESULTSET',
      p_access_method      => 'OUT');

  -- process : POST / PUT / DELETE (process_data)
  ORDS.DEFINE_TEMPLATE(
      p_module_name => 'NWSSmacHazardSetup',
      p_pattern     => 'process');

  ORDS.DEFINE_HANDLER(
      p_module_name    => 'NWSSmacHazardSetup',
      p_pattern        => 'process',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_hazard_setup_pkg.process_data(
    p_method          => :P_METHOD,
    p_primarykey      => :P_PRIMARYKEY,
    p_data            => :body,
    p_err_code        => :P_ERR_CODE,
    p_err_msg         => :P_ERR_MSG
  );
END;'
      );

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'process',
      p_method             => 'POST',
      p_name               => 'x-session-code',
      p_bind_variable_name => 'P_METHOD',
      p_source_type        => 'HEADER',
      p_param_type         => 'STRING',
      p_access_method      => 'IN');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'process',
      p_method             => 'POST',
      p_name               => 'x-session-id',
      p_bind_variable_name => 'P_PRIMARYKEY',
      p_source_type        => 'HEADER',
      p_param_type         => 'STRING',
      p_access_method      => 'INOUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'process',
      p_method             => 'POST',
      p_name               => 'P_ERR_CODE',
      p_bind_variable_name => 'P_ERR_CODE',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'STRING',
      p_access_method      => 'OUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'process',
      p_method             => 'POST',
      p_name               => 'P_ERR_MSG',
      p_bind_variable_name => 'P_ERR_MSG',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'STRING',
      p_access_method      => 'OUT');

  -- dtl : one record (get_data_detail)
  ORDS.DEFINE_TEMPLATE(
      p_module_name => 'NWSSmacHazardSetup',
      p_pattern     => 'dtl');

  ORDS.DEFINE_HANDLER(
      p_module_name    => 'NWSSmacHazardSetup',
      p_pattern        => 'dtl',
      p_method         => 'GET',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_hazard_setup_pkg.get_data_detail(
    p_hazard_setup_id => :P_HAZARD_ID,
    out_status        => :OUT_STATUS,
    out_description   => :OUT_DESCRIPTION,
    p_output          => :P_OUTPUT
  );
END;'
      );

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'dtl',
      p_method             => 'GET',
      p_name               => 'x-session-id',
      p_bind_variable_name => 'P_HAZARD_ID',
      p_source_type        => 'HEADER',
      p_param_type         => 'STRING',
      p_access_method      => 'IN');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'dtl',
      p_method             => 'GET',
      p_name               => 'OUT_STATUS',
      p_bind_variable_name => 'OUT_STATUS',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'STRING',
      p_access_method      => 'OUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'dtl',
      p_method             => 'GET',
      p_name               => 'OUT_DESCRIPTION',
      p_bind_variable_name => 'OUT_DESCRIPTION',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'STRING',
      p_access_method      => 'OUT');

  ORDS.DEFINE_PARAMETER(
      p_module_name        => 'NWSSmacHazardSetup',
      p_pattern            => 'dtl',
      p_method             => 'GET',
      p_name               => 'P_OUTPUT',
      p_bind_variable_name => 'P_OUTPUT',
      p_source_type        => 'RESPONSE',
      p_param_type         => 'RESULTSET',
      p_access_method      => 'OUT');

  COMMIT;
END;
/

/* =======================================================================
   JSON PAYLOAD SAMPLES
   Request body (process and search):
   {"payload": "<JSON below, encrypted with fs_encrypt_data_large_time>"}
   x-session-code (method) and x-session-id (primary key) are encrypted
   with fs_encrypt_data_time.

   ---- POST
   {"hazard_classification":"Chemical","description":"Chemical hazards",
    "active_flag":"Y","created_by":"user@example.com",
    "last_updated_by":"user@example.com","last_updated_login":"user@example.com"}

   ---- PUT    (x-session-id = hazard setup ID)
   {"object_version_num":0,"hazard_classification":"Chemical",
    "description":"Updated","active_flag":"N",
    "last_updated_by":"user@example.com","last_updated_login":"user@example.com"}

   ---- DELETE (x-session-id = hazard setup ID)
   {"x":1}

   ---- search
   {"in_limit":10,"in_offset":0,"p_keyword":"chem",
    "p_active_flag":"Y","p_hazard_setup_id":0}
   ======================================================================= */
```

