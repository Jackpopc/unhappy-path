# Synthetic example: save a catalog item

| Start/action | Injected condition | Expected | Evidence |
|---|---|---|---|
| Draft / Save | POST returns 503 | Draft retained, error shown, retry available | Input assertion, error locator, intercepted request |
| Draft / double Save | First request held | No unintended second submission | UI assertion and request count; persistence still separate |
| Failed / Retry | Restore normal response | One successful recovery, loading ends | Success state and saved item |
| Search "ab", then "abc" | Reverse response order | Results remain for "abc" | Controlled responses and result assertion |

This is a scenario design example. It is not an executed test report.
