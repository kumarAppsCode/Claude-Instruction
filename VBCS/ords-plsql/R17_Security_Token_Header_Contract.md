# R17 – Security packages, token behaviour and ORDS header contract

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Server (shared) · **Technology:** SQL / PL-SQL · **Run order:** before every package that decrypts

## Two packages
| Package | Role | Key functions |
|---|---|---|
| `fs_security_pkg` | Encrypt / decrypt values and payloads; time-stamp check; error mapping | `fs_encrypt_data(_time)`, `fs_encrypt_data_large(_time)`, `fs_decrypt_data(_time)`, `fs_decrypt_data_large(_time)`, `check_decryption_error`, `validate_encrypted_token*`, permanent (no-timestamp) encrypt / decrypt |
| `fs_portal_utility_pkg` | Auth token with replay protection; one-time tokens; lookup helpers | `validate_auth_token`, `get_decrypt_data`, `encrypt_one_time_token`, `decrypt_one_time_token`, `cleanup_expired_tokens`, `get_lookup_value_id/code/name` |

## Format (must match the client `encryptJs`, R01)
`Base64URL( IV[16] ‖ AES-CBC-PKCS5(key, "<timestamp>|<data>") )`. Server-side decrypt first restores `-`→`+`, `_`→`/`, `.`→`=` (and re-pads if `=` was stripped by the client), decodes, splits IV and cipher, decrypts, then (for `_time` functions) checks that `|` is at position 20, parses `YYYY-MM-DD HH24:MI:SS`, computes age and returns the data after position 21.

## Validity (read from the code – confirm before changing)
| Function | Limit | Notes |
|---|---|---|
| `fs_security_pkg.fs_decrypt_data_time` / `_large_time` | `c_token_validity_value` = 60 min | Age = now − embedded time; the client embeds an **expiry** time, so effective lifetime exceeds 60 min |
| `fs_portal_utility_pkg.fs_decrypt_data_large_time` | 30 min | same note |
| `fs_portal_utility_pkg.validate_auth_token` | no timestamp check | `decrypt_with_replay_check` only hashes the token (SHA-256) into `FS_USED_TOKEN_T` with a 30-minute window and blocks repeats; after the window the same token can be used again |
| `fs_portal_utility_pkg.decrypt_one_time_token` | stored without time check | returns `NULL` when used before |

## Error mapping
`check_decryption_error(result, p_err_code, p_err_msg)`: `NULL` → `E`; `ERROR: Token expired…` → `E` "Authorization token has expired. Please re-authenticate."; any `ERROR:` → `E`; otherwise `S`.

## Header contract (observed)
| Header | Meaning | Value |
|---|---|---|
| `x-session-user` | login identity | encrypted GUID / user |
| `x-session-code` | operation | encrypted `POST` / `PUT` / `DELETE` (or `DELETE` action code in the CIC sample) |
| `x-session-id` | primary key | encrypted id (`String(id)`) |
| `x-entity-type` | `HDR` / `DTL` | encrypted |
| `x-detail-id` | line id | encrypted |
| `x-authority-code` | client auth code sent from `authCodeAc` in the CIC sample | encrypted `authCode` |
| `x-auth-token` | one-time auth token for modules that call `validate_auth_token` (attachment module) | encrypted auth code, fresh per call |
| body | `{"payload": "<encrypted JSON>"}` | `fs_encrypt_data_large_time` equivalent on the client |

Which header carries the token differs per module. In the uploaded SMAC modules the `process` / `search` / `dtl` templates define **no** token header; only the attachment module defines `x-auth-token`. Confirm the intended model for each new module (time-stamped values only, or one-time token) and document it in the checklist (section 20).

## Observations (masked values, not secrets)
- Both packages hard-code the encryption key as `c_encryption_key` (masked here; same value as the client `secretKey`). `fs_security_pkg` also hard-codes three sample API keys (`c_valid_api_key_1..3`, masked).
- `fs_security_pkg` spec header comment contains a stray SQL query (documentation leftover).
- `fs_decrypt_data_permanent` contains `REPLACE(…, '/', '/')` (no-op) while the others map `_` → `/`.
- `fs_security_pkg.fs_decrypt_data_time` includes seconds in the age; `_large_time` counts whole minutes.
- `decrypt_with_replay_check` and `decrypt_one_time_token` use `PRAGMA AUTONOMOUS_TRANSACTION` so the used-token record is committed independently.

## A. `fs_security_pkg` – decrypt, error mapping (key masked)
**Source file:** `FS_SECURITY_PKG.sql` (lines 228-453)

```sql
    FUNCTION fs_decrypt_data (
        p_encrypted_data IN VARCHAR2
    ) RETURN VARCHAR2 AS
        lv_encrypted_raw  RAW(2000);
        lv_key_raw        RAW(16);
        lv_iv_raw         RAW(16);
        lv_cipher_raw     RAW(2000);
        lv_result         VARCHAR2(4000);
        lv_standard_b64   VARCHAR2(4000);
    BEGIN
        IF p_encrypted_data IS NULL THEN
            RETURN NULL;
        END IF;

        lv_key_raw := utl_raw.cast_to_raw(c_encryption_key);
        lv_standard_b64 := REPLACE(REPLACE(REPLACE(p_encrypted_data, '-', '+'), '_', '/'), '.', '=');

        BEGIN
            lv_encrypted_raw := utl_encode.base64_decode(utl_raw.cast_to_raw(lv_standard_b64));

            IF utl_raw.length(lv_encrypted_raw) < 16 THEN
                RETURN c_decryption_error_msg || ' - Insufficient data';
            END IF;

            lv_iv_raw := utl_raw.substr(lv_encrypted_raw, 1, 16);
            lv_cipher_raw := utl_raw.substr(lv_encrypted_raw, 17);

            lv_result := utl_raw.cast_to_varchar2(
                dbms_crypto.decrypt(
                    src => lv_cipher_raw,
                    typ => dbms_crypto.aes_cbc_pkcs5,
                    key => lv_key_raw,
                    iv  => lv_iv_raw
                )
            );

            RETURN lv_result;

        EXCEPTION
            WHEN OTHERS THEN
                RETURN c_decryption_error_msg || ' - ' || SQLERRM;
        END;

    EXCEPTION
        WHEN OTHERS THEN
            RETURN c_decryption_error_msg;
    END fs_decrypt_data;

    FUNCTION fs_decrypt_data_large (
        p_encrypted_data IN CLOB
    ) RETURN VARCHAR2 AS
        lv_encrypted_raw   RAW(32767);
        lv_key_raw         RAW(16);
        lv_iv_raw          RAW(16);
        lv_cipher_raw      RAW(32767);
        lv_result          VARCHAR2(32767);
        lv_standard_b64    VARCHAR2(32767);
        lv_varchar_token   VARCHAR2(32767);
    BEGIN
        IF p_encrypted_data IS NULL THEN
            RETURN NULL;
        END IF;

        lv_varchar_token := p_encrypted_data;
        lv_key_raw := utl_raw.cast_to_raw(c_encryption_key);
        lv_standard_b64 := REPLACE(REPLACE(REPLACE(lv_varchar_token, '-', '+'), '_', '/'), '.', '=');

        BEGIN
            lv_encrypted_raw := utl_encode.base64_decode(utl_raw.cast_to_raw(lv_standard_b64));

            IF utl_raw.length(lv_encrypted_raw) < 16 THEN
                RETURN c_decryption_error_msg || ' - Insufficient data';
            END IF;

            lv_iv_raw := utl_raw.substr(lv_encrypted_raw, 1, 16);
            lv_cipher_raw := utl_raw.substr(lv_encrypted_raw, 17);

            lv_result := utl_raw.cast_to_varchar2(
                dbms_crypto.decrypt(
                    src => lv_cipher_raw,
                    typ => dbms_crypto.aes_cbc_pkcs5,
                    key => lv_key_raw,
                    iv  => lv_iv_raw
                )
            );

            RETURN lv_result;

        EXCEPTION
            WHEN OTHERS THEN
                RETURN c_decryption_error_msg || ' - ' || SQLERRM;
        END;

    EXCEPTION
        WHEN OTHERS THEN
            RETURN c_decryption_error_msg;
    END fs_decrypt_data_large;

    -- ============================================================================
    -- DECRYPTION WITH TIMESTAMP VALIDATION
    -- ============================================================================

    FUNCTION fs_decrypt_data_time (
        p_encrypted_data IN VARCHAR2
    ) RETURN VARCHAR2 AS
        lv_decrypted_data     VARCHAR2(4000);
        lv_separator_pos      NUMBER;
        lv_timestamp          VARCHAR2(19);
        lv_token_timestamp    TIMESTAMP;
        lv_current_timestamp  TIMESTAMP;
        lv_age_minutes        NUMBER;
    BEGIN
        IF p_encrypted_data IS NULL THEN
            RETURN 'ERROR: Token is NULL';
        END IF;

        lv_decrypted_data := fs_decrypt_data(p_encrypted_data);

        IF lv_decrypted_data LIKE c_token_error_prefix || '%' THEN
            RETURN lv_decrypted_data;
        END IF;

        lv_separator_pos := INSTR(lv_decrypted_data, c_timestamp_separator);

        IF lv_separator_pos = 0 THEN
            RETURN c_token_invalid_msg || ' - No timestamp separator found. Expected: "2025-11-16 10:30:45|data" Got: "' || 
                   SUBSTR(lv_decrypted_data, 1, 50) || '"';
        END IF;

        IF LENGTH(lv_decrypted_data) < 21 THEN
            RETURN c_token_invalid_msg || ' - Token too short';
        END IF;

        IF lv_separator_pos != 20 THEN
            RETURN c_token_invalid_msg || ' - Separator at position ' || lv_separator_pos || ', expected 20';
        END IF;

        BEGIN
            lv_timestamp := SUBSTR(lv_decrypted_data, 1, 19);
            lv_token_timestamp := TO_TIMESTAMP(lv_timestamp, 'YYYY-MM-DD HH24:MI:SS');
            lv_current_timestamp := SYSTIMESTAMP;
        EXCEPTION
            WHEN OTHERS THEN
                RETURN c_token_invalid_msg || ' - Invalid timestamp: ' || lv_timestamp;
        END;

--        lv_age_minutes := EXTRACT(DAY FROM (lv_current_timestamp - lv_token_timestamp)) * 24 * 60 +
--                          EXTRACT(HOUR FROM (lv_current_timestamp - lv_token_timestamp)) * 60 +
--                          EXTRACT(MINUTE FROM (lv_current_timestamp - lv_token_timestamp));

lv_age_minutes := EXTRACT(DAY FROM (lv_current_timestamp - lv_token_timestamp)) * 24 * 60 +
                  EXTRACT(HOUR FROM (lv_current_timestamp - lv_token_timestamp)) * 60 +
                  EXTRACT(MINUTE FROM (lv_current_timestamp - lv_token_timestamp)) +
                  EXTRACT(SECOND FROM (lv_current_timestamp - lv_token_timestamp)) / 60;

        IF lv_age_minutes > c_token_validity_value THEN
            RETURN c_token_expired_msg || ' (Age: ' || lv_age_minutes || ' min)';
        END IF;

        RETURN SUBSTR(lv_decrypted_data, 21);

    EXCEPTION
        WHEN OTHERS THEN
            RETURN c_decryption_error_msg || ' - ' || SQLERRM;
    END fs_decrypt_data_time;

    FUNCTION fs_decrypt_data_large_time (
        p_encrypted_data IN CLOB
    ) RETURN VARCHAR2 AS
        lv_decrypted_data     VARCHAR2(32767);
        lv_separator_pos      NUMBER;
        lv_timestamp          VARCHAR2(19);
        lv_token_timestamp    TIMESTAMP;
        lv_current_timestamp  TIMESTAMP;
        lv_age_minutes        NUMBER;
    BEGIN
        IF p_encrypted_data IS NULL THEN
            RETURN 'ERROR: Token is NULL';
        END IF;

        lv_decrypted_data := fs_decrypt_data_large(p_encrypted_data);

        IF lv_decrypted_data LIKE c_token_error_prefix || '%' THEN
            RETURN lv_decrypted_data;
        END IF;

        lv_separator_pos := INSTR(lv_decrypted_data, c_timestamp_separator);

        IF lv_separator_pos = 0 THEN
            RETURN c_token_invalid_msg || ' - No timestamp separator. Expected: "2025-11-16 10:30:45|data" Got: "' || 
                   SUBSTR(lv_decrypted_data, 1, 50) || '"';
        END IF;

        IF LENGTH(lv_decrypted_data) < 21 THEN
            RETURN c_token_invalid_msg || ' - Token too short';
        END IF;

        IF lv_separator_pos != 20 THEN
            RETURN c_token_invalid_msg || ' - Separator at wrong position';
        END IF;

        BEGIN
            lv_timestamp := SUBSTR(lv_decrypted_data, 1, 19);
            lv_token_timestamp := TO_TIMESTAMP(lv_timestamp, 'YYYY-MM-DD HH24:MI:SS');
--            lv_current_timestamp := SYSTIMESTAMP;
            lv_current_timestamp := CAST(SYSDATE AS TIMESTAMP);

        EXCEPTION
            WHEN OTHERS THEN
                RETURN c_token_invalid_msg || ' - Invalid timestamp';
        END;

        lv_age_minutes := EXTRACT(DAY FROM (lv_current_timestamp - lv_token_timestamp)) * 24 * 60 +
                          EXTRACT(HOUR FROM (lv_current_timestamp - lv_token_timestamp)) * 60 +
                          EXTRACT(MINUTE FROM (lv_current_timestamp - lv_token_timestamp));

        IF lv_age_minutes > c_token_validity_value THEN
            RETURN c_token_expired_msg || ' (Age: ' || lv_age_minutes || ' min)';
        END IF;

        RETURN SUBSTR(lv_decrypted_data, 21);

    EXCEPTION
        WHEN OTHERS THEN
            RETURN c_decryption_error_msg || ' - ' || SQLERRM;
    END fs_decrypt_data_large_time;
```

**Source file:** `FS_SECURITY_PKG.sql` (lines 697-734)

```sql
    PROCEDURE check_decryption_error (
        p_decrypt_result IN VARCHAR2,
        p_err_code OUT VARCHAR2,
        p_err_msg OUT VARCHAR2
    ) IS
    BEGIN
        IF p_decrypt_result IS NULL THEN
            p_err_code := 'E';
            p_err_msg := 'Decryption result is NULL';
            RETURN;
        END IF;

        IF p_decrypt_result LIKE 'ERROR: Token expired%' THEN
            p_err_code := 'E';
            p_err_msg := 'Authorization token has expired. Please re-authenticate.';
            RETURN;
        END IF;

        IF p_decrypt_result LIKE 'ERROR: Invalid token format%' THEN
            p_err_code := 'E';
            p_err_msg := p_decrypt_result;
            RETURN;
        END IF;

        IF p_decrypt_result LIKE 'ERROR:%' THEN
            p_err_code := 'E';
            p_err_msg := p_decrypt_result;
            RETURN;
        END IF;

        p_err_code := 'S';
        p_err_msg := NULL;

    EXCEPTION
        WHEN OTHERS THEN
            p_err_code := 'E';
            p_err_msg := 'Error checking decryption result: ' || SQLERRM;
    END check_decryption_error;
```


## B. `fs_portal_utility_pkg` – package spec
**Source file:** `FS_PORTAL_UTILITY_PKG.sql` (lines 1-111)

```sql
CREATE OR REPLACE PACKAGE FS_PORTAL_UTILITY_PKG IS

    /**============================================================================================
     * PACKAGE: FS_PORTAL_UTILITY_PKG
     * PURPOSE: Utility functions for Supplier Portal with Enhanced Security
     * SECURITY: One token, one time only (Replay attack prevention)
     * VERSION: 2.7 - Added one-time token functions
     * ==========================================================================================**/

    FUNCTION fs_encrypt_data_large (p_plain_text IN VARCHAR2) RETURN CLOB;

    FUNCTION fs_encrypt_data_large_time (p_plain_text IN VARCHAR2) RETURN CLOB;

    /**????????????????????????????????????????????????????????????????????????
     * Encrypt data with timestamp for token expiry validation
     * ONE TOKEN, ONE TIME ONLY - Token cannot be reused
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION fs_encrypt_data (
        p_plain_text IN VARCHAR2
    ) RETURN VARCHAR2;

    /**????????????????????????????????????????????????????????????????????????
     * Validate authentication token with replay check
     * Returns TRUE if valid and not used, FALSE otherwise
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION validate_auth_token (
        p_auth_token IN VARCHAR2
    ) RETURN BOOLEAN;

    /**????????????????????????????????????????????????????????????????????????
     * Decrypt and validate token with expiry check and replay prevention
     * Returns: Decrypted data OR 'ERROR: message' if validation fails
     * USE FOR: method, primarykey, and small payloads (< 4000 chars)
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION get_decrypt_data (
        p_encrypted_data IN VARCHAR2
    ) RETURN VARCHAR2;

    /**????????????????????????????????????????????????????????????????????????
     * Decrypt large payload (CLOB) with timestamp validation
     * Returns: Decrypted data (VARCHAR2) OR 'ERROR: message' if validation fails
     * USE FOR: Large JSON payloads (> 4000 chars)
     * 
     * TOKEN FORMAT: "2025-01-07 10:30:45|{large_json_data}"
     * TIMESTAMP SEPARATOR: "|" (pipe character)
     * TOKEN VALIDITY: 30 minutes from creation
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION fs_decrypt_data_large_time (
        p_encrypted_data IN CLOB
    ) RETURN VARCHAR2;

    /**????????????????????????????????????????????????????????????????????????
     * Get lookup value ID by type and code
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION get_lookup_value_id (
        p_lookup_type_code   IN  VARCHAR2,
        p_lookup_value_code  IN  VARCHAR2
    ) RETURN NUMBER;

    /**????????????????????????????????????????????????????????????????????????
     * Get lookup value code by ID
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION get_lookup_value_code (
        p_lookup_value_id IN NUMBER
    ) RETURN VARCHAR2;

    /**????????????????????????????????????????????????????????????????????????
     * Get lookup value name by ID
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION get_lookup_value_name (
        p_lookup_value_id IN NUMBER
    ) RETURN VARCHAR2;

    /**????????????????????????????????????????????????????????????????????????
     * Cleanup expired tokens from tracking table
     * Should be scheduled to run periodically
     * ????????????????????????????????????????????????????????????????????????*/
    PROCEDURE cleanup_expired_tokens;

    /**????????????????????????????????????????????????????????????????????????
     * ONE-TIME TOKEN FUNCTIONS
     * Encrypt and decrypt with replay protection
     * ????????????????????????????????????????????????????????????????????????*/

    /**????????????????????????????????????????????????????????????????????????
     * Encrypt plain text for one-time use
     * Returns: Encrypted token (URL-safe Base64)
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION encrypt_one_time_token (
        p_plain_text IN VARCHAR2
    ) RETURN VARCHAR2;

    /**????????????????????????????????????????????????????????????????????????
     * Decrypt token with replay protection (ONE-TIME USE ONLY)
     * Returns: Decrypted data OR raises application error if token already used
     * 
     * SECURITY:
     * - Token can only be used ONCE
     * - Second attempt with same token will be BLOCKED
     * - Token expires after 30 minutes
     * ????????????????????????????????????????????????????????????????????????*/
    FUNCTION decrypt_one_time_token (
        p_encrypted_token IN VARCHAR2
    ) RETURN VARCHAR2;

FUNCTION decrypt_simple (
    p_encrypted_data IN VARCHAR2
) RETURN VARCHAR2;

END FS_PORTAL_UTILITY_PKG;
/
```


## C. `fs_portal_utility_pkg` – replay check and `validate_auth_token`
**Source file:** `FS_PORTAL_UTILITY_PKG.sql` (lines 500-698)

```sql
    -- =====================================================
    -- FUNCTION: decrypt_with_replay_check
    -- PURPOSE: Decrypt WITH replay check on ENCRYPTED TOKEN
    -- USE FOR: p_auth_token (authentication/session)
    -- 
    -- HOW IT WORKS:
    --   1. Hash the ENCRYPTED TOKEN (not the decrypted value!)
    --   2. Check if TOKEN hash exists in FS_USED_TOKEN_t
    --   3. If exists and not expired ? BLOCKED (token already used)
    --   4. If exists and expired ? DELETE old, allow reuse
    --   5. If new ? Store TOKEN hash and ALLOW
    --   6. Decrypt and return value
    -- =====================================================
    FUNCTION decrypt_with_replay_check (
        p_encrypted_data IN VARCHAR2
    ) RETURN VARCHAR2 AS
        v_encrypted_raw     RAW(2000);
        v_key_raw           RAW(16);
        v_iv_raw            RAW(16);
        v_cipher_raw        RAW(2000);
        v_decrypted_data    VARCHAR2(4000);
        v_standard_b64      VARCHAR2(4000);
        v_actual_data       VARCHAR2(4000);
        v_pipe_position     NUMBER;
        v_token_hash        VARCHAR2(100);  -- Hash of ENCRYPTED TOKEN
        v_existing_expiry   TIMESTAMP;
        v_server_expiry     TIMESTAMP;

        PRAGMA AUTONOMOUS_TRANSACTION;

    BEGIN
        IF p_encrypted_data IS NULL OR TRIM(p_encrypted_data) = '' THEN
            RETURN 'ERROR: Token is NULL or empty';
        END IF;

        -- =====================================================
        -- REPLAY CHECK ON ENCRYPTED TOKEN
        -- =====================================================
        IF c_check_replay_auth = 'Y' THEN
            -- Hash the ENCRYPTED TOKEN (exactly as received)
            v_token_hash := RAWTOHEX(DBMS_CRYPTO.hash(UTL_RAW.cast_to_raw(p_encrypted_data), DBMS_CRYPTO.hash_sh256));

            BEGIN
                -- Check if this ENCRYPTED TOKEN was already used
                BEGIN
                    SELECT expires_at
                    INTO v_existing_expiry
                    FROM FS_USED_TOKEN_t
                    WHERE token_hash = v_token_hash;

                    -- Token exists - check if still valid
                    IF SYSTIMESTAMP > v_existing_expiry THEN
                        -- Token expired - allow reuse after expiry
                        DELETE FROM FS_USED_TOKEN_t WHERE token_hash = v_token_hash;
                        COMMIT;
                        -- Continue to store new entry below
                    ELSE
                        -- Token still valid - BLOCK (already used!)
                        ROLLBACK;
                        RETURN 'ERROR: Token already used (replay attack blocked)';
                    END IF;

                EXCEPTION
                    WHEN NO_DATA_FOUND THEN
                        -- Token is new - continue to store it
                        NULL;
                END;

                -- Store ENCRYPTED TOKEN hash with server-side expiry
                v_server_expiry := SYSTIMESTAMP + NUMTODSINTERVAL(c_token_validity_minutes, 'MINUTE');

                INSERT INTO FS_USED_TOKEN_t (token_hash, expires_at, used_at)
                VALUES (v_token_hash, v_server_expiry, SYSTIMESTAMP);

                COMMIT;

            EXCEPTION
                WHEN DUP_VAL_ON_INDEX THEN
                    ROLLBACK;
                    RETURN 'ERROR: Token already used (concurrent request)';
                WHEN OTHERS THEN
                    ROLLBACK;
                    RETURN 'ERROR: Token validation failed - ' || SQLERRM;
            END;
        END IF;

        -- =====================================================
        -- DECRYPT TOKEN
        -- =====================================================
        v_key_raw := UTL_RAW.cast_to_raw(c_encryption_key);

        -- Reverse URL-safe encoding
        v_standard_b64 := REPLACE(REPLACE(p_encrypted_data, '-', '+'), '_', '/');

        WHILE MOD(LENGTH(v_standard_b64), 4) != 0 LOOP
            v_standard_b64 := v_standard_b64 || '=';
        END LOOP;

        -- Decode
        BEGIN
            v_encrypted_raw := UTL_ENCODE.base64_decode(UTL_RAW.cast_to_raw(v_standard_b64));
        EXCEPTION
            WHEN OTHERS THEN
                RETURN 'ERROR: Invalid token format';
        END;

        IF UTL_RAW.length(v_encrypted_raw) < 16 THEN
            RETURN 'ERROR: Invalid token format';
        END IF;

        v_iv_raw := UTL_RAW.substr(v_encrypted_raw, 1, 16);
        v_cipher_raw := UTL_RAW.substr(v_encrypted_raw, 17);

        -- Decrypt
        BEGIN
            v_decrypted_data := UTL_RAW.cast_to_varchar2(
                DBMS_CRYPTO.decrypt(
                    src => v_cipher_raw, 
                    typ => DBMS_CRYPTO.aes_cbc_pkcs5, 
                    key => v_key_raw,
                    iv  => v_iv_raw
                )
            );
        EXCEPTION
            WHEN OTHERS THEN
                RETURN 'ERROR: Decryption failed';
        END;

        -- Remove timestamp prefix if present
        v_pipe_position := INSTR(v_decrypted_data, '|');

        IF v_pipe_position > 0 THEN
            v_actual_data := SUBSTR(v_decrypted_data, v_pipe_position + 1);
        ELSE
            v_actual_data := v_decrypted_data;
        END IF;

        -- Return decrypted value
        RETURN v_actual_data;

    EXCEPTION
        WHEN OTHERS THEN
            ROLLBACK;
            RETURN 'ERROR: Decryption failed - ' || SQLERRM;
    END decrypt_with_replay_check;

    -- =====================================================
    -- FUNCTION: validate_auth_token
    -- PURPOSE: Validate p_auth_token with replay check
    -- Returns TRUE if valid and not used, FALSE otherwise
    -- =====================================================
    FUNCTION validate_auth_token (
        p_auth_token IN VARCHAR2
    ) RETURN BOOLEAN IS
        lv_clean_token  VARCHAR2(4000);
        lv_result       VARCHAR2(4000);
    BEGIN
        IF p_auth_token IS NULL OR TRIM(p_auth_token) = '' THEN
            RETURN FALSE;
        END IF;

        -- Remove "Bearer " prefix if present
        lv_clean_token := TRIM(REPLACE(p_auth_token, 'Bearer ', ''));

        IF lv_clean_token IS NULL OR LENGTH(lv_clean_token) < 10 THEN
            RETURN FALSE;
        END IF;

        -- Decrypt with replay check on ENCRYPTED TOKEN
        lv_result := decrypt_with_replay_check(lv_clean_token);

        -- Check result
        IF lv_result LIKE 'ERROR:%' THEN
            RETURN FALSE;
        ELSE
            RETURN TRUE;
        END IF;

    EXCEPTION
        WHEN OTHERS THEN
            RETURN FALSE;
    END validate_auth_token;

    -- =====================================================
    -- FUNCTION: get_decrypt_data (LEGACY)
    -- Maps to decrypt_simple for backward compatibility
    -- =====================================================
    FUNCTION get_decrypt_data (
        p_encrypted_data IN VARCHAR2
    ) RETURN VARCHAR2 AS
    BEGIN
     -- Use replay-protected decryption when c_check_replay_auth = 'Y'
        IF c_check_replay_auth = 'Y' THEN
            RETURN decrypt_with_replay_check(p_encrypted_data);
        ELSE
            RETURN decrypt_simple(p_encrypted_data);
        END IF;
--            RETURN decrypt_simple(p_encrypted_data);
    END get_decrypt_data;
```

