---
title: Sumsub SDK
layout: home
permalink: /sumsub-sdk
parent: SDK Integration
nav_order: 2
---

# Sumsub SDK Integration Guide

## Overview

This document explains how the **Sumsub WebSDK** is integrated into the dashboard onboarding flow to enable **customer KYC/KYB verification** within the application.

---

## Backend Setup

### Base URLs

**Production**

    https://api.relm.co/v1

**Sandbox**

    https://sandbox.api.relm.co/v1

---

## API Authentication

Call Relm from your **backend** with a v2 **secret key** that has the **Partners** permission
(`PARTNERS_WRITE`):

```
Authorization: Bearer rlm_sk_live_...
```

Create the key in the portal under **Settings → API Key Management**, as described in
[Create an API key](/auth/create-api-key). The token is shown once: store it in a secret manager. Never use it in
the browser; Relm refuses secret keys from a page.

---

## Access Token API

Call the following endpoint from your **backend** to generate the **Sumsub access token**.

Send your secret key in the `Authorization` header.

### Endpoint

Method

    POST

Endpoint

    /partners/ssb/access-token

---

### Header

`Authorization: Bearer rlm_sk_live_...`

### Payload

```json
{
  "externalUserId": "string",
  "customerType": "INDIVIDUAL | BUSINESS"
}
```

### Field Description

- **externalUserId**  
  Unique identifier for the customer.

- **customerType**  
  Specifies the type of customer. Supported values are `INDIVIDUAL` or `BUSINESS`.  
  This value is used to determine the appropriate verification level.

---

### Response

```json
{
  "success": true,
  "data": {
    "token": "string",
    "userId": "string"
  }
}
```

---

## Frontend Integration

### Install the SDK

npm:

    npm i @sumsub/websdk --save

yarn:

    yarn add @sumsub/websdk

---

### Import the SDK

```javascript
import snsWebSdk from "@sumsub/websdk";
```

Standalone:

```html
<script src="https://static.sumsub.com/idensic/static/sns-websdk-builder.js"></script>
```

---

### Create SDK Container

```html
<div id="sumsub-websdk-container"></div>
```

---

### Initialize SDK

```javascript
function launchWebSdk(accessToken) {
  let snsWebSdkInstance = snsWebSdk
    .init(accessToken, () => this.getNewAccessToken())

    .withConf({
      lang: "en",
      theme: "dark",
    })

    .withOptions({
      addViewportTag: false,
      adaptIframeHeight: true,
    })

    .on("idCheck.onStepCompleted", (payload) => {
      console.log("onStepCompleted", payload);
    })

    .on("idCheck.onError", (error) => {
      console.log("onError", error);
    })

    .build();

  snsWebSdkInstance.launch("#sumsub-websdk-container");
}

function getNewAccessToken() {
  return Promise.resolve(newAccessToken);
}
```

---

## React Integration

```jsx
import SumsubWebSdk from "@sumsub/websdk-react";

<SumsubWebSdk
  accessToken={accessToken}
  expirationHandler={accessTokenExpirationHandler}
  config={config}
  options={options}
  onMessage={messageHandler}
  onError={errorHandler}
/>;
```
