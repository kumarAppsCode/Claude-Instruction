# R20 – ORDS end point build and end point test list

**Part of:** `01_MAIN_Master_Instructions.md` · **Mapping:** `04_Code_Mapping.md` · **Status:** DRAFT for review

**Level:** Server · **Technology:** ORDS + SQL / PL-SQL · **Run order:** after the tables and packages (R19, R13–R16) are created and compile

## 1. When to use
After the table and PL/SQL code is generated: (A) build the ORDS module, (B) generate the end point test list.
Also use when an end point is added to an existing module.

## 2. Masking rules (apply to every file that is committed)
| Item | Write |
|---|---|
| Host, instance, schema alias | `{{ORDS_BASE_URL}}` |
| E-mail | `zz.xx@yee.com` |
| GUID, token, key, password | `<supplier GUID>`, `<user GUID>`, `<login token>` |
| Record ids | `<hdr_id>`, `<dtl_id>`, `<document_id>` |
| Person, company, phone, address | `<name>`, `<company>`, `<phone>`, `<address>` |

Never commit: a filled-in test list, SQL that skips a business rule (for example marking a payment as paid),
or notes on a weakness in a running application. Report weaknesses to the developer in chat.

## 3. Inputs
| Input | From |
|---|---|
| Package specs and bodies | R13–R16 output |
| Table and column names | R19 |
| Module name and base path | developer |
| Protection for each end point (ORDS privilege, login token, none) | developer – never assume |

## 4. Order of work
1. Read the package specs: list every public procedure that VBCS calls.
2. Send the end point inventory (section 5). Wait for "approved".
3. Generate the ORDS script (section 6).
4. Run the check query (section 7) and compare it with the inventory.
5. Generate the test list (sections 8–10).

## 5. End point inventory (review before code)
| # | Module | Base path | Template | Method | Procedure | Request headers | Body | Response | Protection |
|---|---|---|---|---|---|---|---|---|---|
| 1 | `<Module>` | `/<app>/` | `search` | POST | `<pkg>.get_data` | `x-entity-type` | encrypted JSON | `OUT_*`, `P_OUTPUT` | `<state>` |
| 2 | `<Module>` | `/<app>/` | `process` | POST | `<pkg>.process_data` | `x-entity-type`, `x-session-code`, `x-session-id` | encrypted JSON | `P_ERR_CODE`, `P_ERR_MSG` | `<state>` |
| 3 | `<Module>` | `/<app>/` | `dtl` | GET | `<pkg>.get_data_detail` | `x-entity-type`, `x-session-id`, `x-detail-id` | – | `OUT_STATUS`, `OUT_DESCRIPTION`, `P_OUTPUT` | `<state>` |

Add one row for each action, attachment, list (LOV) and report end point.

## 6. ORDS script rules
- One script per module. `ORDS.DEFINE_MODULE` replaces a module of the same name, so the script always holds **all** templates.
- Every header and every OUT value has its own `ORDS.DEFINE_PARAMETER`.
- Handlers only call the package. No business logic in the handler.
- Request body is passed as `:body` (BLOB).

```sql
-- ORDS module <Module> - Start
DECLARE
  c_module CONSTANT VARCHAR2(30) := '<Module>';

  PROCEDURE add_param (p_pattern VARCHAR2, p_method VARCHAR2, p_name VARCHAR2,
                       p_bind VARCHAR2, p_source VARCHAR2, p_type VARCHAR2, p_access VARCHAR2) IS
  BEGIN
    ORDS.DEFINE_PARAMETER(
      p_module_name => c_module, p_pattern => p_pattern, p_method => p_method,
      p_name => p_name, p_bind_variable_name => p_bind,
      p_source_type => p_source, p_param_type => p_type, p_access_method => p_access);
  END add_param;
BEGIN
  ORDS.DEFINE_MODULE(
    p_module_name => c_module, p_base_path => '/<app>/',
    p_items_per_page => 25, p_status => 'PUBLISHED', p_comments => '<description>');

  ORDS.DEFINE_TEMPLATE(p_module_name => c_module, p_pattern => 'process');
  ORDS.DEFINE_HANDLER(
    p_module_name => c_module, p_pattern => 'process', p_method => 'POST',
    p_source_type => 'plsql/block', p_items_per_page => 0,
    p_source      =>
'BEGIN
  <pkg>.process_data(
    p_method      => :P_METHOD,
    p_entity_type => :P_ENTITY_TYPE,
    p_primarykey  => :P_PRIMARYKEY,
    p_data        => :body,
    p_err_code    => :P_ERR_CODE,
    p_err_msg     => :P_ERR_MSG);
END;');
  add_param('process','POST','x-session-code','P_METHOD',     'HEADER',  'STRING','IN');
  add_param('process','POST','x-entity-type', 'P_ENTITY_TYPE','HEADER',  'STRING','IN');
  add_param('process','POST','x-session-id',  'P_PRIMARYKEY', 'HEADER',  'STRING','INOUT');
  add_param('process','POST','P_ERR_CODE',    'P_ERR_CODE',   'RESPONSE','STRING','OUT');
  add_param('process','POST','P_ERR_MSG',     'P_ERR_MSG',    'RESPONSE','STRING','OUT');

  COMMIT;
END;
/
-- ORDS module <Module> - End
```
Full `search`, `process` and `dtl` samples: R14 (setup table) and R15 (header + detail). Attachments: R16.

## 7. Check what was created
```sql
SELECT m.name AS module_name, m.uri_prefix, t.uri_template, h.method,
       p.name AS param_name, p.bind_variable_name, p.source_type, p.access_method
  FROM user_ords_modules    m
  JOIN user_ords_templates  t ON t.module_id  = m.id
  JOIN user_ords_handlers   h ON h.template_id = t.id
  LEFT JOIN user_ords_parameters p ON p.handler_id = h.id
 WHERE m.name = '<Module>'
 ORDER BY t.uri_template, h.method, p.name;
```

## 8. Encryption for each value (read it from the code, never guess)
Find where the package (or handler) decrypts the value, then use the matching function.

| Server decrypts with | Test SQL encrypts with | Expires |
|---|---|---|
| `fs_security_pkg.fs_decrypt_data_time` | `fs_encrypt_data_time` | yes |
| `fs_security_pkg.fs_decrypt_data_large_time` | `fs_encrypt_data_large_time` | yes |
| `fs_security_pkg.fs_decrypt_data` | `fs_encrypt_data` | no |
| `fs_security_pkg.fs_decrypt_data_large` | `fs_encrypt_data_large` | no |
| not decrypted | send plain | – |
| `fs_portal_utility_pkg.validate_auth_token` | a fresh login token for each call | see R17 |

Header names are copied exactly from the handler (`x-session-id` and `x_session_id` are different names).

## 9. Test list document: `<APP>_End_Points.md`

Start of the document:

```markdown
# <APP> end points: test one by one
Base address: `{{ORDS_BASE_URL}}`
* Run the SELECT under an end point, copy each column into its header or body, and send.
* Replace every `<...>` with your own value. The value replaces the whole `<...>`.
* Values made with a `_time` function expire. Send them soon.
* HTTP 200 is not enough. Check `P_ERR_CODE` = `S` or `OUT_STATUS` = `SUCCESS`.
* Say whether the expected outputs were run or only read from the code.
* Suggested order for a first test: <numbers>.
```

Then group by base path (`# A. <Area> (/<app>/)`) and repeat the entry in section 10.
Order inside a group: search, create header, create line, update, delete, view, lists, actions.
End the document with any end points that must not be used.

## 10. Entry template (same order every time)

### `<n>. <name>`

**End point**
```
<METHOD> {{ORDS_BASE_URL}}/<app>/<template>
```

**Headers** (write "none" if there are none)

| Header | Plain value | Encrypt with |
|---|---|---|
| `x-session-id` | `<hdr_id>` | `fs_encrypt_data_time` |
| `Content-Type` | `application/json` | not encrypted |

**Body before encryption** (write "none", or "the file itself (binary)" for upload)
```json
{ "requester_guid": "<supplier GUID>", "last_updated_by": "zz.xx@yee.com" }
```

**Body to send**
```json
{"payload":"<encrypted text>"}
```

**Get the encrypted values** (replace the `<...>` first)
```sql
SELECT
       REPLACE(REPLACE(fs_security_pkg.fs_encrypt_data_time('<hdr_id>'),CHR(13)),CHR(10)) AS x_session_id,
       '{"payload":"' || REPLACE(REPLACE(TO_CHAR(fs_security_pkg.fs_encrypt_data_large_time(
         q'[{"requester_guid":"<supplier GUID>","last_updated_by":"zz.xx@yee.com"}]')),CHR(13)),CHR(10)) || '"}' AS body_to_send
  FROM dual;
```

**Expected output**
```json
{"P_ERR_CODE":"S","P_ERR_MSG":"<message from the package>"}
```

**Notes:** how to get the id and version, allowed values, and when `E` is the correct result.

## 11. Checks before delivery
- Every row of the inventory has one ORDS handler and one test entry.
- Header names, bind names and encrypt functions match the code.
- The JSON before encryption and the JSON inside the SELECT are identical.
- JSON keys match the keys the package reads.
- `TO_CHAR` of an encrypted value is limited to 4000 bytes: for a larger payload, return the CLOB without `TO_CHAR`.
- A value containing `]'` needs a different `q'` delimiter.
- Masking rules (section 2) pass.

## Changelog
- 2026-12-28 – v1: created from an end point test list sample (application names and values removed).
