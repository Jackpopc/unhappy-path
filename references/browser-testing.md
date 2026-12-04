# Browser testing practices

## Failure contracts

| Condition | Example expectation |
|---|---|
| Timeout | Loading resolves, input remains, retry is available |
| Validation rejection | Field-specific guidance, focus can reach error, entered data remains |
| Login expiration | Clear reauthentication path; sensitive data stays protected |
| Repeated submit | UI prevents unintended duplicates; persistence guarantee verified separately |
| Stale search response | Older response does not replace newer results |
| Partial data | Available content and missing parts are distinguished |

These are prompts to establish a product-specific contract, not universal UX requirements. A destructive action, for example, may intentionally require re-entry.

## Playwright-style pattern

Use the project's actual fixture, endpoint, response shape, and accessible names. The following is illustrative, not a turnkey test:

```javascript
const endpoint = "**/api/items";
const failRequest = route => route.fulfill({
  status: 503,
  contentType: "application/json",
  body: JSON.stringify({ error: "Temporarily unavailable" })
});
await page.route(endpoint, failRequest);
try {
  await page.getByRole("button", { name: "Save" }).click();
  await expect(page.getByRole("alert")).toContainText("Try again");
  await expect(page.getByLabel("Name")).toHaveValue("Sample item");
} finally {
  await page.unroute(endpoint, failRequest);
}
// Then exercise the product's retry/recovery path against the restored route.
```

Do not replace all requests with failures: assets, authentication, and telemetry could obscure the intended condition. Abort, offline mode, and HTTP errors test different failure modes.

## Evidence

Record the exact route/condition, action sequence, assertions, actual result, and cleanup. Keep traces/screenshots outside version control when they contain user information. Use synthetic accounts and fixtures. Official API reference: https://playwright.dev/docs/network
