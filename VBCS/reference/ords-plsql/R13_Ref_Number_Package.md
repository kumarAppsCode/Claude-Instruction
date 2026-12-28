# R13 – Reference number counter (`app_ref_number_pkg`)

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Server · **Technology:** SQL / PL-SQL · **Run order:** 1 (before any package that calls it)

## Purpose
One counter row per application code and year (local time, `<Region/City>`). `next_number(appl_code, year, number)` returns the year and the next number.

## Rules
- **No COMMIT inside.** The counter row stays locked until the caller commits or rolls back, so a failed save does not use up a number.
- Retry loop: `UPDATE … RETURNING`; if no row, `INSERT`; on `DUP_VAL_ON_INDEX` (another session created it) update again.
- The caller formats the reference, e.g. request `'SMAC-' || hdr_id || '-' || year || '-' || LPAD(no, GREATEST(3, LENGTH(no)), '0')`; payment `'SMAC-PAY-' || year || '-' || LPAD(no, GREATEST(6, LENGTH(no)), '0')` (R15).

## Per-application change
Only the `appl_code` literal passed by the caller (`'SMAC_REQUEST'`, `'SMAC_PAYMENT'`, …) and the reference format.

## Code (SAMPLE)
**Source file:** `02a_APP_REF_NUMBER_PKG.sql`

```sql
set define off;
-- ============================================================================
-- COMMON REFERENCE NUMBER COUNTER : one row per application code and year
-- Run this before the packages that use it.
-- ============================================================================
CREATE TABLE app_ref_counter_t (
    appl_code    VARCHAR2(60) NOT NULL,
    ref_year     NUMBER(4)    NOT NULL,
    last_number  NUMBER       NOT NULL,
    CONSTRAINT app_ref_counter_pk PRIMARY KEY (appl_code, ref_year)
);

CREATE OR REPLACE PACKAGE app_ref_number_pkg IS

    -- Returns the year (local time) and the next number for the application code.
    -- No COMMIT here: the counter row stays locked until the caller commits or
    -- rolls back, so a failed save does not use up a number.
    PROCEDURE next_number (
        p_appl_code IN  VARCHAR2,
        p_year      OUT NUMBER,
        p_number    OUT NUMBER
    );

END app_ref_number_pkg;
/

CREATE OR REPLACE PACKAGE BODY app_ref_number_pkg IS

    PROCEDURE next_number (
        p_appl_code IN  VARCHAR2,
        p_year      OUT NUMBER,
        p_number    OUT NUMBER
    ) IS
        lv_appl_code app_ref_counter_t.appl_code%TYPE := UPPER(TRIM(p_appl_code));
        lv_year      NUMBER := EXTRACT(YEAR FROM SYSTIMESTAMP AT TIME ZONE '<Region/City>');
        lv_number    NUMBER;
    BEGIN
        LOOP
            UPDATE app_ref_counter_t
               SET last_number = last_number + 1
             WHERE appl_code = lv_appl_code
               AND ref_year  = lv_year
            RETURNING last_number INTO lv_number;

            EXIT WHEN SQL%ROWCOUNT = 1;

            BEGIN
                INSERT INTO app_ref_counter_t (appl_code, ref_year, last_number)
                VALUES (lv_appl_code, lv_year, 1);

                lv_number := 1;
                EXIT;
            EXCEPTION
                WHEN DUP_VAL_ON_INDEX THEN
                    NULL;  -- another session created the row, update again
            END;
        END LOOP;

        p_year   := lv_year;
        p_number := lv_number;
    END next_number;

END app_ref_number_pkg;
/

SHOW ERRORS PACKAGE BODY app_ref_number_pkg
```

