# R16 – Attachments: `nws_smac_attachment_pkg` + ORDS module `/smacattachment/`

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Server (+ VBCS client chains not yet provided) · **Technology:** SQL / PL-SQL + ORDS · **Run order:** after `NWS_SMAC_PKG.sql` (that script creates the attachment sequence, table and view)

## Contract
| Template | Method | Headers (each value encrypted by VBCS unless noted) | Body | Returns |
|---|---|---|---|---|
| `upload` | POST | `x-auth-token` (one-time token), `x-document-name`, `x-document-category`, `x-document-type`, `x-description`, `x-type`, `x-url`, `x-title`, `x-appl-code`, `x-transaction-id`, `x-reference-type`, `x-reference-id`, `x-created-by` | **raw file bytes** | `P_PRIMARYKEY`, `P_ERR_CODE`, `P_ERR_MSG` |
| `update` | POST | `x-auth-token`, `x-document-id`, `x-document-name`, `x-document-type`, `x-description`, `x-title`, `x-last-updated-by`, `x-object-version` | raw file (empty = keep existing file) | `P_ERR_CODE`, `P_ERR_MSG` |
| `delete` | POST | `x-auth-token`, `x-document-id` | – | `P_ERR_CODE`, `P_ERR_MSG` |
| `search` | POST | `x-auth-token` | `{"payload": "<encrypted JSON>"}` with `in_limit`, `in_offset`, `p_document_id`, `p_transaction_id`, `p_reference_id`, `p_document_category`, `p_keyword` | `OUT_*`, `P_OUTPUT` |
| `download` | GET | `x-auth-token`, `x-document-id` | – | `P_ERR_CODE`, `P_ERR_MSG`, `P_OUTPUT` (BLOB row) |

## Rules
- Validate the one-time token first (`fs_portal_utility_pkg.validate_auth_token`): **generate a new `authCodeAc` result for every attachment call**; a repeated token returns "Invalid or expired authorization token".
- `decrypt_value`: replaces URL-safe characters, **re-pads Base64 with `=`**, decrypts with `fs_security_pkg.fs_decrypt_data_large_time`, checks `check_decryption_error`, strips quotes / CR / LF; `NULL`, `'null'`, `'undefined'` → `NULL`.
- Categories `FILE` (needs content), `URL` (needs `url`), `TEXT` (needs `description`). 10 MB limit (`c_max_file_size`). MIME type derived from the file extension.
- Insert + `COMMIT`; any error → `ROLLBACK` and `p_err_code := 'E'`.
- `update` is version-checked (`object_version_num`); the file column is updated only when a new body is sent.
- `get_data` / `download_attachment` always open a cursor (empty cursor on error).

## Per-application change
Parent table in the existence check (`nws_smac_hdr_t` → your table), table / sequence / view names, ORDS module name and base path, status lookup (`'STATUS','DRA'`), allowed categories if different.

## VBCS side
No client chains were uploaded for attachments yet (`authCodeAttach` constant exists in the app JSON, R02). When provided, add them to R16 as SAMPLE blocks; they must follow MAIN §7 (try / catch / finally, fresh token per call).

## Code (SAMPLE – columns will change)
**Source file:** `04a_NWS_SMAC_ATTACHMENT_PKG.sql`

```sql
-- ============================================================================
-- SMAC ATTACHMENT : package, ORDS
-- Auth: FS_PORTAL_UTILITY_PKG (one-time token); values: FS_SECURITY_PKG
-- transaction_id = nws_smac_hdr_t.smac_hdr_id
-- ============================================================================
SET DEFINE OFF

-- Run NWS_SMAC_PKG.sql first: it creates the attachment sequence, table and view.

CREATE OR REPLACE PACKAGE nws_smac_attachment_pkg IS

    PROCEDURE upload_file (
        p_auth_token        IN  VARCHAR2,
        p_document_name     IN  VARCHAR2,
        p_document_category IN  VARCHAR2,
        p_document_type     IN  VARCHAR2,
        p_document_file     IN  BLOB,
        p_description       IN  VARCHAR2,
        p_type              IN  VARCHAR2,
        p_url               IN  VARCHAR2,
        p_title             IN  VARCHAR2,
        p_appl_code         IN  VARCHAR2,
        p_transaction_id    IN  VARCHAR2,
        p_reference_type    IN  VARCHAR2,
        p_reference_id      IN  VARCHAR2,
        p_created_by        IN  VARCHAR2,
        p_primarykey        OUT NUMBER,
        p_err_code          OUT VARCHAR2,
        p_err_msg           OUT VARCHAR2
    );

    PROCEDURE update_file (
        p_auth_token        IN  VARCHAR2,
        p_document_id       IN  VARCHAR2,
        p_document_name     IN  VARCHAR2,
        p_document_type     IN  VARCHAR2,
        p_document_file     IN  BLOB,
        p_description       IN  VARCHAR2,
        p_title             IN  VARCHAR2,
        p_last_updated_by   IN  VARCHAR2,
        p_object_version    IN  VARCHAR2,
        p_err_code          OUT VARCHAR2,
        p_err_msg           OUT VARCHAR2
    );

    PROCEDURE delete_data (
        p_auth_token        IN  VARCHAR2,
        p_document_id       IN  VARCHAR2,
        p_err_code          OUT VARCHAR2,
        p_err_msg           OUT VARCHAR2
    );

    PROCEDURE get_data (
        p_auth_token        IN  VARCHAR2,
        p_data              IN  BLOB,
        out_status          OUT VARCHAR2,
        out_description     OUT VARCHAR2,
        out_has_next        OUT VARCHAR2,
        out_total_count     OUT NUMBER,
        out_count           OUT NUMBER,
        p_output            OUT SYS_REFCURSOR
    );

    PROCEDURE download_attachment (
        p_auth_token        IN  VARCHAR2,
        p_document_id       IN  VARCHAR2,
        p_err_code          OUT VARCHAR2,
        p_err_msg           OUT VARCHAR2,
        p_output            OUT SYS_REFCURSOR
    );

END nws_smac_attachment_pkg;
/

CREATE OR REPLACE PACKAGE BODY nws_smac_attachment_pkg IS

    c_max_file_size CONSTANT NUMBER := 10485760; -- 10 MB

    -- Decrypts one value (URL-safe base64 accepted). NULL in, NULL out.
    -- Raises if the value cannot be decrypted; plain text is not accepted.
    FUNCTION decrypt_value (p_value IN VARCHAR2) RETURN VARCHAR2 IS
        lv_input  VARCHAR2(4000) := TRIM(p_value);
        lv_result VARCHAR2(4000);
        lv_code   VARCHAR2(10);
        lv_msg    VARCHAR2(4000);
    BEGIN
        IF lv_input IS NULL OR LOWER(lv_input) IN ('null', 'undefined') THEN
            RETURN NULL;
        END IF;

        lv_input  := REPLACE(REPLACE(REPLACE(lv_input, '-', '+'), '_', '/'), '.', '=');
        lv_input  := RPAD(lv_input, CEIL(LENGTH(lv_input) / 4) * 4, '=');
        lv_result := fs_security_pkg.fs_decrypt_data_large_time(lv_input);
        fs_security_pkg.check_decryption_error(lv_result, lv_code, lv_msg);

        IF lv_code = 'E' THEN
            raise_application_error(-20001, 'Decryption failed: ' || lv_msg);
        END IF;

        RETURN TRIM(REPLACE(REPLACE(REPLACE(lv_result, '"'), CHR(10)), CHR(13)));
    END decrypt_value;

    FUNCTION valid_token (p_token IN VARCHAR2) RETURN BOOLEAN IS
    BEGIN
        IF p_token IS NULL THEN
            RETURN FALSE;
        END IF;
        RETURN NVL(fs_portal_utility_pkg.validate_auth_token(p_token), FALSE);
    END valid_token;

    FUNCTION get_mime_type (p_name IN VARCHAR2) RETURN VARCHAR2 IS
        lv_ext VARCHAR2(4000) := LOWER(REGEXP_SUBSTR(p_name, '[^.]+$'));
    BEGIN
        RETURN CASE lv_ext
                   WHEN 'pdf'  THEN 'application/pdf'
                   WHEN 'doc'  THEN 'application/msword'
                   WHEN 'docx' THEN 'application/vnd.openxmlformats-officedocument.wordprocessingml.document'
                   WHEN 'xls'  THEN 'application/vnd.ms-excel'
                   WHEN 'xlsx' THEN 'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet'
                   WHEN 'jpg'  THEN 'image/jpeg'
                   WHEN 'jpeg' THEN 'image/jpeg'
                   WHEN 'png'  THEN 'image/png'
                   WHEN 'txt'  THEN 'text/plain'
                   WHEN 'zip'  THEN 'application/zip'
                   ELSE 'application/octet-stream'
               END;
    END get_mime_type;

    PROCEDURE upload_file (
        p_auth_token        IN  VARCHAR2,
        p_document_name     IN  VARCHAR2,
        p_document_category IN  VARCHAR2,
        p_document_type     IN  VARCHAR2,
        p_document_file     IN  BLOB,
        p_description       IN  VARCHAR2,
        p_type              IN  VARCHAR2,
        p_url               IN  VARCHAR2,
        p_title             IN  VARCHAR2,
        p_appl_code         IN  VARCHAR2,
        p_transaction_id    IN  VARCHAR2,
        p_reference_type    IN  VARCHAR2,
        p_reference_id      IN  VARCHAR2,
        p_created_by        IN  VARCHAR2,
        p_primarykey        OUT NUMBER,
        p_err_code          OUT VARCHAR2,
        p_err_msg           OUT VARCHAR2
    ) IS
        lv_id             NUMBER;
        lv_name           nws_smac_attachment_t.document_name%TYPE;
        lv_category       nws_smac_attachment_t.document_category%TYPE;
        lv_url            nws_smac_attachment_t.url%TYPE;
        lv_description    nws_smac_attachment_t.description%TYPE;
        lv_created_by     nws_smac_attachment_t.created_by%TYPE;
        lv_transaction_id NUMBER;
        lv_reference_id   NUMBER;
        lv_doc_type       nws_smac_attachment_t.document_type%TYPE;
        lv_type           nws_smac_attachment_t.type%TYPE;
        lv_title          nws_smac_attachment_t.title%TYPE;
        lv_appl_code      nws_smac_attachment_t.appl_code%TYPE;
        lv_reference_type nws_smac_attachment_t.reference_type%TYPE;
        lv_mime_type      nws_smac_attachment_t.mime_type%TYPE;
        lv_size           NUMBER := NVL(DBMS_LOB.getlength(p_document_file), 0);
        lv_status_id      NUMBER;
        lv_count          NUMBER;

        PROCEDURE fail (p_msg IN VARCHAR2) IS
        BEGIN
            p_primarykey := 0;
            p_err_code   := 'E';
            p_err_msg    := p_msg;
        END fail;
    BEGIN
        IF NOT valid_token(p_auth_token) THEN
            fail('Invalid or expired authorization token');
            RETURN;
        END IF;

        lv_name           := decrypt_value(p_document_name);
        lv_category       := UPPER(decrypt_value(p_document_category));
        lv_url            := decrypt_value(p_url);
        lv_description    := decrypt_value(p_description);
        lv_created_by     := decrypt_value(p_created_by);
        lv_transaction_id := TO_NUMBER(decrypt_value(p_transaction_id));
        lv_reference_id   := TO_NUMBER(decrypt_value(p_reference_id));
        lv_doc_type       := decrypt_value(p_document_type);
        lv_type           := decrypt_value(p_type);
        lv_title          := decrypt_value(p_title);
        lv_appl_code      := decrypt_value(p_appl_code);
        lv_reference_type := decrypt_value(p_reference_type);
        lv_mime_type      := get_mime_type(lv_name);

        IF lv_name IS NULL OR lv_created_by IS NULL OR lv_transaction_id IS NULL THEN
            fail('Document name, created by and transaction ID are required');
            RETURN;
        END IF;

        IF lv_category IS NULL OR lv_category NOT IN ('FILE', 'URL', 'TEXT') THEN
            fail('Document category must be FILE, URL or TEXT');
            RETURN;
        END IF;

        IF (lv_category = 'FILE' AND lv_size = 0)
           OR (lv_category = 'URL' AND lv_url IS NULL)
           OR (lv_category = 'TEXT' AND lv_description IS NULL) THEN
            fail('Content is missing for category ' || lv_category);
            RETURN;
        END IF;

        IF lv_size > c_max_file_size THEN
            fail('File size exceeds the 10 MB limit');
            RETURN;
        END IF;

        SELECT COUNT(*) INTO lv_count FROM nws_smac_hdr_t WHERE smac_hdr_id = lv_transaction_id;

        IF lv_count = 0 THEN
            fail('SMAC request not found - ID: ' || lv_transaction_id);
            RETURN;
        END IF;

        BEGIN
            lv_status_id := nws_utility_pkg.get_lookup_value_id('STATUS', 'DRA');
        EXCEPTION
            WHEN OTHERS THEN
                lv_status_id := NULL;
        END;

        lv_id := nws_smac_attachment_s.NEXTVAL;

        INSERT INTO nws_smac_attachment_t (
            document_id, object_version_num, document_name,
            document_category, document_type, description,
            document_file, file_size, mime_type,
            type, url, title,
            appl_code, transaction_id, reference_type,
            reference_id, status_id,
            created_by, created_date,
            last_updated_by, last_updated_date, last_updated_login
        ) VALUES (
            lv_id, 0, lv_name,
            lv_category, lv_doc_type, lv_description,
            p_document_file, lv_size, lv_mime_type,
            lv_type, lv_url, lv_title,
            lv_appl_code, lv_transaction_id, lv_reference_type,
            lv_reference_id, NVL(lv_status_id, 1),
            lv_created_by, SYSTIMESTAMP,
            lv_created_by, SYSTIMESTAMP, lv_created_by
        );

        COMMIT;
        p_primarykey := lv_id;
        p_err_code   := 'S';
        p_err_msg    := 'File uploaded successfully';
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            fail('Unexpected error in upload_file: ' || SQLERRM);
    END upload_file;

    PROCEDURE update_file (
        p_auth_token        IN  VARCHAR2,
        p_document_id       IN  VARCHAR2,
        p_document_name     IN  VARCHAR2,
        p_document_type     IN  VARCHAR2,
        p_document_file     IN  BLOB,
        p_description       IN  VARCHAR2,
        p_title             IN  VARCHAR2,
        p_last_updated_by   IN  VARCHAR2,
        p_object_version    IN  VARCHAR2,
        p_err_code          OUT VARCHAR2,
        p_err_msg           OUT VARCHAR2
    ) IS
        lv_id      NUMBER;
        lv_version NUMBER;
        lv_name    nws_smac_attachment_t.document_name%TYPE;
        lv_user    nws_smac_attachment_t.last_updated_by%TYPE;
        lv_size    NUMBER := NVL(DBMS_LOB.getlength(p_document_file), 0);
        lv_doc_type    nws_smac_attachment_t.document_type%TYPE;
        lv_description nws_smac_attachment_t.description%TYPE;
        lv_title       nws_smac_attachment_t.title%TYPE;
        lv_mime_type   nws_smac_attachment_t.mime_type%TYPE;
    BEGIN
        IF NOT valid_token(p_auth_token) THEN
            p_err_code := 'E';
            p_err_msg  := 'Invalid or expired authorization token';
            RETURN;
        END IF;

        lv_id      := TO_NUMBER(decrypt_value(p_document_id));
        lv_version := TO_NUMBER(decrypt_value(p_object_version));
        lv_name    := decrypt_value(p_document_name);
        lv_user    := decrypt_value(p_last_updated_by);

        lv_doc_type    := decrypt_value(p_document_type);
        lv_description := decrypt_value(p_description);
        lv_title       := decrypt_value(p_title);

        IF lv_name IS NOT NULL THEN
            lv_mime_type := get_mime_type(lv_name);
        END IF;

        IF lv_id IS NULL OR lv_version IS NULL OR lv_user IS NULL THEN
            p_err_code := 'E';
            p_err_msg  := 'Document ID, object version and last updated by are required';
            RETURN;
        END IF;

        IF lv_size > c_max_file_size THEN
            p_err_code := 'E';
            p_err_msg  := 'File size exceeds the 10 MB limit';
            RETURN;
        END IF;

        -- an empty body keeps the existing file
        UPDATE nws_smac_attachment_t
           SET document_name      = NVL(lv_name, document_name),
               mime_type          = NVL(lv_mime_type, mime_type),
               document_type      = NVL(lv_doc_type, document_type),
               description        = NVL(lv_description, description),
               title              = NVL(lv_title, title),
               object_version_num = object_version_num + 1,
               last_updated_by    = lv_user,
               last_updated_date  = SYSTIMESTAMP,
               last_updated_login = lv_user
         WHERE document_id = lv_id
           AND object_version_num = lv_version;

        IF SQL%ROWCOUNT = 0 THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Record not found, or changed by another user. Please refresh and try again.';
            RETURN;
        END IF;

        IF lv_size > 0 THEN
            UPDATE nws_smac_attachment_t
               SET document_file = p_document_file,
                   file_size     = lv_size
             WHERE document_id = lv_id;
        END IF;

        COMMIT;
        p_err_code := 'S';
        p_err_msg  := 'Attachment updated successfully';
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in update_file: ' || SQLERRM;
    END update_file;

    PROCEDURE delete_data (
        p_auth_token        IN  VARCHAR2,
        p_document_id       IN  VARCHAR2,
        p_err_code          OUT VARCHAR2,
        p_err_msg           OUT VARCHAR2
    ) IS
        lv_id NUMBER;
    BEGIN
        IF NOT valid_token(p_auth_token) THEN
            p_err_code := 'E';
            p_err_msg  := 'Invalid or expired authorization token';
            RETURN;
        END IF;

        lv_id := TO_NUMBER(decrypt_value(p_document_id));

        DELETE FROM nws_smac_attachment_t WHERE document_id = lv_id;

        IF SQL%ROWCOUNT = 0 THEN
            p_err_code := 'E';
            p_err_msg  := 'Record not found';
            RETURN;
        END IF;

        COMMIT;
        p_err_code := 'S';
        p_err_msg  := 'Attachment deleted successfully';
    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            p_err_code := 'E';
            p_err_msg  := 'Unexpected error in delete_data: ' || SQLERRM;
    END delete_data;

    PROCEDURE get_data (
        p_auth_token        IN  VARCHAR2,
        p_data              IN  BLOB,
        out_status          OUT VARCHAR2,
        out_description     OUT VARCHAR2,
        out_has_next        OUT VARCHAR2,
        out_total_count     OUT NUMBER,
        out_count           OUT NUMBER,
        p_output            OUT SYS_REFCURSOR
    ) IS
        lv_body           VARCHAR2(32767);
        lv_json           VARCHAR2(32767);
        lv_code           VARCHAR2(10);
        lv_msg            VARCHAR2(4000);
        lv_limit          NUMBER;
        lv_offset         NUMBER;
        lv_document_id    NUMBER;
        lv_transaction_id NUMBER;
        lv_reference_id   NUMBER;
        lv_category       VARCHAR2(240);
        lv_keyword        VARCHAR2(240);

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
        IF NOT valid_token(p_auth_token) THEN
            fail('Invalid or expired authorization token');
            RETURN;
        END IF;

        lv_body := UTL_RAW.cast_to_varchar2(DBMS_LOB.SUBSTR(p_data, 32767, 1));
        lv_json := fs_security_pkg.fs_decrypt_data_large_time(
                       JSON_VALUE(lv_body, '$.payload' RETURNING VARCHAR2(32767)));
        fs_security_pkg.check_decryption_error(lv_json, lv_code, lv_msg);

        IF lv_code = 'E' THEN
            fail(lv_msg);
            RETURN;
        END IF;

        lv_limit          := NVL(TO_NUMBER(JSON_VALUE(lv_json, '$.in_limit')), 10);
        lv_offset         := NVL(TO_NUMBER(JSON_VALUE(lv_json, '$.in_offset')), 0);
        lv_document_id    := NULLIF(TO_NUMBER(JSON_VALUE(lv_json, '$.p_document_id')), 0);
        lv_transaction_id := NULLIF(TO_NUMBER(JSON_VALUE(lv_json, '$.p_transaction_id')), 0);
        lv_reference_id   := NULLIF(TO_NUMBER(JSON_VALUE(lv_json, '$.p_reference_id')), 0);
        lv_category       := UPPER(TRIM(JSON_VALUE(lv_json, '$.p_document_category')));
        lv_keyword        := UPPER(TRIM(JSON_VALUE(lv_json, '$.p_keyword')));

        IF lv_transaction_id IS NULL AND lv_document_id IS NULL THEN
            fail('p_transaction_id or p_document_id is required');
            RETURN;
        END IF;

        SELECT COUNT(*)
          INTO out_total_count
          FROM nws_smac_attachment_v v
         WHERE (lv_document_id IS NULL OR v.document_id = lv_document_id)
           AND (lv_transaction_id IS NULL OR v.transaction_id = lv_transaction_id)
           AND (lv_reference_id IS NULL OR v.reference_id = lv_reference_id)
           AND (lv_category IS NULL OR v.document_category = lv_category)
           AND (lv_keyword IS NULL
                OR INSTR(UPPER(v.document_name), lv_keyword) > 0
                OR INSTR(UPPER(v.title), lv_keyword) > 0);

        OPEN p_output FOR
            SELECT v.document_id, v.object_version_num, v.document_name,
                   v.document_category, v.document_type, v.description,
                   v.file_size, v.mime_type, v.type,
                   v.url, v.title, v.appl_code,
                   v.transaction_id, v.reference_type, v.reference_id,
                   v.storage_path, v.status_id, v.additional_info,
                   v.created_by, v.created_date, v.last_updated_by, v.last_updated_date, v.last_updated_login
              FROM nws_smac_attachment_v v
             WHERE (lv_document_id IS NULL OR v.document_id = lv_document_id)
               AND (lv_transaction_id IS NULL OR v.transaction_id = lv_transaction_id)
               AND (lv_reference_id IS NULL OR v.reference_id = lv_reference_id)
               AND (lv_category IS NULL OR v.document_category = lv_category)
               AND (lv_keyword IS NULL
                    OR INSTR(UPPER(v.document_name), lv_keyword) > 0
                    OR INSTR(UPPER(v.title), lv_keyword) > 0)
             ORDER BY v.document_id
            OFFSET lv_offset ROWS FETCH NEXT lv_limit ROWS ONLY;

        out_count       := LEAST(lv_limit, GREATEST(out_total_count - lv_offset, 0));
        out_has_next    := CASE WHEN lv_offset + out_count < out_total_count THEN 'Y' ELSE 'N' END;
        out_status      := 'SUCCESS';
        out_description := 'Records retrieved successfully';
    EXCEPTION
        WHEN OTHERS THEN
            fail('Unexpected error in get_data: ' || SQLERRM);
    END get_data;

    PROCEDURE download_attachment (
        p_auth_token        IN  VARCHAR2,
        p_document_id       IN  VARCHAR2,
        p_err_code          OUT VARCHAR2,
        p_err_msg           OUT VARCHAR2,
        p_output            OUT SYS_REFCURSOR
    ) IS
        lv_id    NUMBER;
        lv_count NUMBER;

        PROCEDURE fail (p_msg IN VARCHAR2) IS
        BEGIN
            p_err_code := 'E';
            p_err_msg  := p_msg;
            OPEN p_output FOR SELECT * FROM dual WHERE 1 = 2;
        END fail;
    BEGIN
        IF NOT valid_token(p_auth_token) THEN
            fail('Invalid or expired authorization token');
            RETURN;
        END IF;

        lv_id := TO_NUMBER(decrypt_value(p_document_id));

        SELECT COUNT(*) INTO lv_count FROM nws_smac_attachment_t WHERE document_id = lv_id;

        IF lv_count = 0 THEN
            fail('Record not found');
            RETURN;
        END IF;

        OPEN p_output FOR
            SELECT document_id, document_name, document_type, mime_type,
                   document_category, url, title, file_size, document_file
              FROM nws_smac_attachment_t
             WHERE document_id = lv_id;

        p_err_code := 'S';
        p_err_msg  := 'Attachment downloaded successfully';
    EXCEPTION
        WHEN OTHERS THEN
            fail('Unexpected error in download_attachment: ' || SQLERRM);
    END download_attachment;

END nws_smac_attachment_pkg;
/

SHOW ERRORS PACKAGE nws_smac_attachment_pkg
SHOW ERRORS PACKAGE BODY nws_smac_attachment_pkg

-- --------------------------------------------------------------- ORDS MODULE
DECLARE
  c_module CONSTANT VARCHAR2(30) := 'NWSSmacAttachment';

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
      p_base_path      => '/smacattachment/',
      p_items_per_page => 25,
      p_status         => 'PUBLISHED',
      p_comments       => 'SMAC attachments');

  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'upload');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'upload',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_attachment_pkg.upload_file(
    p_auth_token        => :AUTH_TOKEN,
    p_document_name     => :P_DOCUMENT_NAME,
    p_document_category => :P_DOCUMENT_CATEGORY,
    p_document_type     => :P_DOCUMENT_TYPE,
    p_document_file     => :body,
    p_description       => :P_DESCRIPTION,
    p_type              => :P_TYPE,
    p_url               => :P_URL,
    p_title             => :P_TITLE,
    p_appl_code         => :P_APPL_CODE,
    p_transaction_id    => :P_TRANSACTION_ID,
    p_reference_type    => :P_REFERENCE_TYPE,
    p_reference_id      => :P_REFERENCE_ID,
    p_created_by        => :P_CREATED_BY,
    p_primarykey        => :P_PRIMARYKEY,
    p_err_code          => :P_ERR_CODE,
    p_err_msg           => :P_ERR_MSG
  );
END;');
  add_param('upload', 'POST', 'x-auth-token', 'AUTH_TOKEN', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-document-name', 'P_DOCUMENT_NAME', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-document-category', 'P_DOCUMENT_CATEGORY', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-document-type', 'P_DOCUMENT_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-description', 'P_DESCRIPTION', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-type', 'P_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-url', 'P_URL', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-title', 'P_TITLE', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-appl-code', 'P_APPL_CODE', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-transaction-id', 'P_TRANSACTION_ID', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-reference-type', 'P_REFERENCE_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-reference-id', 'P_REFERENCE_ID', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'x-created-by', 'P_CREATED_BY', 'HEADER', 'STRING', 'IN');
  add_param('upload', 'POST', 'P_PRIMARYKEY', 'P_PRIMARYKEY', 'RESPONSE', 'INT', 'OUT');
  add_param('upload', 'POST', 'P_ERR_CODE', 'P_ERR_CODE', 'RESPONSE', 'STRING', 'OUT');
  add_param('upload', 'POST', 'P_ERR_MSG', 'P_ERR_MSG', 'RESPONSE', 'STRING', 'OUT');

  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'update');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'update',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_attachment_pkg.update_file(
    p_auth_token        => :AUTH_TOKEN,
    p_document_id       => :P_DOCUMENT_ID,
    p_document_name     => :P_DOCUMENT_NAME,
    p_document_type     => :P_DOCUMENT_TYPE,
    p_document_file     => :body,
    p_description       => :P_DESCRIPTION,
    p_title             => :P_TITLE,
    p_last_updated_by   => :P_LAST_UPDATED_BY,
    p_object_version    => :P_OBJECT_VERSION,
    p_err_code          => :P_ERR_CODE,
    p_err_msg           => :P_ERR_MSG
  );
END;');
  add_param('update', 'POST', 'x-auth-token', 'AUTH_TOKEN', 'HEADER', 'STRING', 'IN');
  add_param('update', 'POST', 'x-document-id', 'P_DOCUMENT_ID', 'HEADER', 'STRING', 'IN');
  add_param('update', 'POST', 'x-document-name', 'P_DOCUMENT_NAME', 'HEADER', 'STRING', 'IN');
  add_param('update', 'POST', 'x-document-type', 'P_DOCUMENT_TYPE', 'HEADER', 'STRING', 'IN');
  add_param('update', 'POST', 'x-description', 'P_DESCRIPTION', 'HEADER', 'STRING', 'IN');
  add_param('update', 'POST', 'x-title', 'P_TITLE', 'HEADER', 'STRING', 'IN');
  add_param('update', 'POST', 'x-last-updated-by', 'P_LAST_UPDATED_BY', 'HEADER', 'STRING', 'IN');
  add_param('update', 'POST', 'x-object-version', 'P_OBJECT_VERSION', 'HEADER', 'STRING', 'IN');
  add_param('update', 'POST', 'P_ERR_CODE', 'P_ERR_CODE', 'RESPONSE', 'STRING', 'OUT');
  add_param('update', 'POST', 'P_ERR_MSG', 'P_ERR_MSG', 'RESPONSE', 'STRING', 'OUT');

  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'delete');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'delete',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_attachment_pkg.delete_data(
    p_auth_token        => :AUTH_TOKEN,
    p_document_id       => :P_DOCUMENT_ID,
    p_err_code          => :P_ERR_CODE,
    p_err_msg           => :P_ERR_MSG
  );
END;');
  add_param('delete', 'POST', 'x-auth-token', 'AUTH_TOKEN', 'HEADER', 'STRING', 'IN');
  add_param('delete', 'POST', 'x-document-id', 'P_DOCUMENT_ID', 'HEADER', 'STRING', 'IN');
  add_param('delete', 'POST', 'P_ERR_CODE', 'P_ERR_CODE', 'RESPONSE', 'STRING', 'OUT');
  add_param('delete', 'POST', 'P_ERR_MSG', 'P_ERR_MSG', 'RESPONSE', 'STRING', 'OUT');

  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'search');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'search',
      p_method         => 'POST',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_attachment_pkg.get_data(
    p_auth_token        => :AUTH_TOKEN,
    p_data              => :body,
    out_status          => :OUT_STATUS,
    out_description     => :OUT_DESCRIPTION,
    out_has_next        => :OUT_HAS_NEXT,
    out_total_count     => :OUT_TOTAL_COUNT,
    out_count           => :OUT_COUNT,
    p_output            => :P_OUTPUT
  );
END;');
  add_param('search', 'POST', 'x-auth-token', 'AUTH_TOKEN', 'HEADER', 'STRING', 'IN');
  add_param('search', 'POST', 'OUT_STATUS', 'OUT_STATUS', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_DESCRIPTION', 'OUT_DESCRIPTION', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_HAS_NEXT', 'OUT_HAS_NEXT', 'RESPONSE', 'STRING', 'OUT');
  add_param('search', 'POST', 'OUT_TOTAL_COUNT', 'OUT_TOTAL_COUNT', 'RESPONSE', 'INT', 'OUT');
  add_param('search', 'POST', 'OUT_COUNT', 'OUT_COUNT', 'RESPONSE', 'INT', 'OUT');
  add_param('search', 'POST', 'P_OUTPUT', 'P_OUTPUT', 'RESPONSE', 'RESULTSET', 'OUT');

  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'download');
  ORDS.DEFINE_HANDLER(
      p_module_name    => c_module,
      p_pattern        => 'download',
      p_method         => 'GET',
      p_source_type    => 'plsql/block',
      p_items_per_page => 0,
      p_source         =>
'BEGIN
  nws_smac_attachment_pkg.download_attachment(
    p_auth_token        => :AUTH_TOKEN,
    p_document_id       => :P_DOCUMENT_ID,
    p_err_code          => :P_ERR_CODE,
    p_err_msg           => :P_ERR_MSG,
    p_output            => :P_OUTPUT
  );
END;');
  add_param('download', 'GET', 'x-auth-token', 'AUTH_TOKEN', 'HEADER', 'STRING', 'IN');
  add_param('download', 'GET', 'x-document-id', 'P_DOCUMENT_ID', 'HEADER', 'STRING', 'IN');
  add_param('download', 'GET', 'P_ERR_CODE', 'P_ERR_CODE', 'RESPONSE', 'STRING', 'OUT');
  add_param('download', 'GET', 'P_ERR_MSG', 'P_ERR_MSG', 'RESPONSE', 'STRING', 'OUT');
  add_param('download', 'GET', 'P_OUTPUT', 'P_OUTPUT', 'RESPONSE', 'RESULTSET', 'OUT');

  COMMIT;
END;
/
```

