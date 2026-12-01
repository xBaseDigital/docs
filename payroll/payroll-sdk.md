---
title: Payroll Widget
layout: home
permalink: /payroll/widget
parent: Payroll
nav_order: 2
---

# Payroll Widget — Integration Guide

The Payroll widget embeds Relm payroll in your own web app, in a drawer that opens over your page. Your users
can view, create and cancel payroll runs without leaving your product.

Your secret key never reaches the browser. Instead, each time a user opens payroll:

1. **Your server** creates a short-lived **payroll session** with your secret key and gets a session token
   (`rlm_ps_…`).
2. **Your page** loads the SDK and opens the widget with that session token.
3. Before money moves, the **approver** enters a one-time approval code.

---

## Before you start

Create a **secret key** in the portal (see [Create an API key](/auth/create-api-key)):

- **Permissions**: **Payroll widget sessions** (`PAYROLL_SESSIONS_WRITE`). Add **Payroll → Read** (`PAYROLL_READ`) if your server will track requests.
- **Allowed websites**: the exact origin of every page that embeds the widget, e.g. `https://hr.example.com`.
  Origins must match exactly (scheme, host and port).
- **Allowed server IPs**: your server's outgoing IPs.

The business must have payroll activated.

---

## Step 1 — Create a payroll session (your server)

Call this from your server every time a user opens payroll. Never from the browser.

```bash
curl -X POST "https://sandbox.api.relm.co/v1/payroll/sessions" \
  -H "Authorization: Bearer rlm_sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{
    "allowedOrigin": "https://hr.example.com",
    "features": ["VIEW", "UPLOAD_SHEET", "CREATE_REQUEST", "CANCEL_REQUEST"],
    "externalUserReference": "hr-user-42"
  }'
```

Return only `data.sessionToken` to your page. The session lasts 15 minutes by default.

`features` decides what the widget lets the user do. You can also pin the paying account, cap the amount per
payroll and choose who approves. All options are in [Payroll sessions](/payroll/sessions#create-a-session).

---

## Step 2 — Load the SDK script (your page)

The script is served from the Relm portal. Inject it once.

| Environment | Portal URL |
|---|---|
| Sandbox | `https://sandbox.portal.relm.co` |
| Production | `https://portal.relm.co` |

```ts
const portalUrl = "https://sandbox.portal.relm.co"; // swap per environment
const src = `${portalUrl}/sdk/payroll-sdk.js`;

if (!document.querySelector(`script[src="${src}"]`)) {
  const script = document.createElement("script");
  script.src = src;
  script.async = true;
  script.onload = () => {
    // window.PayrollSDK is ready
  };
  document.body.appendChild(script);
}
```

---

## Step 3 — Initialize & open the widget (your page)

### `PayrollSDK.init(config)`

```ts
window.PayrollSDK.init({
  sessionToken: "<rlm_ps_… from your server>",
  flavor: "SANDBOX", // SANDBOX | LIVE
  onSuccess: (data) => {
    // data: { payrollRequestId, status, totalAmount }
  },
  onSessionExpired: () => {
    // The widget has closed. Get a new session from your server, then init() + open() again.
  },
});
```

| Property | Type | Required | Description |
|---|---|---|---|
| `sessionToken` | `string` | ✅ | The payroll session token (`rlm_ps_…`) your server created. Never a secret key: the SDK refuses `rlm_sk_…` tokens. |
| `flavor` | `string` | ✅ (or `embedUrl`) | `SANDBOX` or `LIVE`. Picks the portal the widget loads from. |
| `embedUrl` | `string` | | The portal URL, instead of `flavor`, e.g. the same `portalUrl` you loaded the script from. |
| `drawerWidth` | `number` | | Drawer width in pixels. Defaults to a responsive width. |
| `onSuccess` | `function` | | Called when a payroll request is created: `{ payrollRequestId, status, totalAmount }`. |
| `onError` | `function` | | Accepted, but the current widget doesn't call it: errors are shown inside the widget. |
| `onSessionExpired` | `function` | | Called when the session ends (expired or revoked). The widget has already closed. |

The session token is never put in a URL. The SDK hands it to the widget with `postMessage`, only to the Relm
portal's origin.

### `PayrollSDK.open()`

Opens the widget drawer. Call it after `init()`.

```ts
window.PayrollSDK.open();
```

### `PayrollSDK.close()`

Closes the widget. The user can also close it with **Esc** or from the widget itself.

```ts
window.PayrollSDK.close();
```

---

## Approvals

When a user submits a payroll (or confirms or removes a beneficiary, or whitelists a funding account), the widget
asks for an **approval code**:

- If the approver has an **authenticator app** set up in Relm, the code comes from the app. Nothing is emailed.
- Otherwise a 6-digit code is **emailed** to the approver, valid for 10 minutes and 3 attempts.

The approver is the key's creator unless you set `approverUserId` when creating the session. If the approver is
not the person using the widget, they need to read the code out to them. See
[Approval before money moves](/payroll/sessions#approval-before-money-moves).

---

## Session expiry

Sessions are not refreshed. When a session expires (15 minutes by default) or is revoked, the widget closes and
`onSessionExpired` fires. To continue, ask your server for a **new** session and call `init()` and `open()` again.

```ts
onSessionExpired: async () => {
  const { sessionToken } = await fetch("/api/payroll-session", { method: "POST" }).then((r) => r.json());
  window.PayrollSDK.init({ ...config, sessionToken });
  window.PayrollSDK.open();
},
```

---

## Full example

**Server (Node.js / Express):**

```ts
app.post("/api/payroll-session", requireLogin, async (req, res) => {
  const r = await fetch("https://sandbox.api.relm.co/v1/payroll/sessions", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.RELM_SECRET_KEY}`, // rlm_sk_test_..., server only
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      allowedOrigin: "https://hr.example.com",
      features: ["VIEW", "UPLOAD_SHEET", "CREATE_REQUEST", "CANCEL_REQUEST"],
      externalUserReference: req.user.id,
    }),
  });
  const { data } = await r.json();
  res.json({ sessionToken: data.sessionToken }); // only the session token goes to the page
});
```

**Page (React):**

```tsx
const portalUrl = "https://sandbox.portal.relm.co";

async function getSessionToken() {
  const res = await fetch("/api/payroll-session", { method: "POST" });
  const { sessionToken } = await res.json();
  return sessionToken;
}

function loadSdk(): Promise<void> {
  const src = `${portalUrl}/sdk/payroll-sdk.js`;
  if (window.PayrollSDK) return Promise.resolve();
  return new Promise((resolve) => {
    const script = document.createElement("script");
    script.src = src;
    script.async = true;
    script.onload = () => resolve();
    document.body.appendChild(script);
  });
}

export async function openPayroll() {
  const [sessionToken] = await Promise.all([getSessionToken(), loadSdk()]);

  const start = (token: string) => {
    window.PayrollSDK.init({
      sessionToken: token,
      embedUrl: portalUrl,
      onSuccess: (data) => console.log("Payroll created:", data.payrollRequestId),
      onSessionExpired: async () => start(await getSessionToken()),
    });
    window.PayrollSDK.open();
  };

  start(sessionToken);
}
```

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `403 This payroll session cannot be used from this origin` | Add the embedding page's exact origin to the key's **Allowed websites**, and use it as `allowedOrigin`. |
| `403 Secret keys cannot be used from a browser…` | You passed the secret key to the page. Pass the `rlm_ps_…` session token instead. |
| `401 Invalid or expired payroll session` | The session ended. Create a new one. |
| `403 This payroll session does not allow this action` | Add the feature to `features` when creating the session. |
| `400 invalid-code` | Wrong or expired approval code. For emailed codes, request a new one after 3 misses. |

Tracking payroll from your server: poll `GET /v1/customers/payroll/requests/:requestId` with a secret key that
has `PAYROLL_READ`, or use webhooks. See [Get Payroll Request](/payroll/endpoints/get-payroll-request).
