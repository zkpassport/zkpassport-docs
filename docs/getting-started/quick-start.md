---
sidebar_position: 1
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Quick Start

The fastest way to add ZKPassport to your app is the **Verify with ZKPassport** button from [`@zkpassport/ui`](https://www.npmjs.com/package/@zkpassport/ui). Clicking it opens ZKPassport's hosted verification page in a popup, which guides the user through the verification with the ZKPassport app and hands the proofs back to your page. You then verify the proofs on your server with [`@zkpassport/sdk`](https://www.npmjs.com/package/@zkpassport/sdk). It works in React and in any vanilla JS / framework setup.

## Installation

Install the UI package alongside the SDK using npm (or any JavaScript package manager such as yarn, pnpm or bun):

```bash
npm install @zkpassport/sdk @zkpassport/ui
```

No API key and no account are required to get started — just install the packages and you're good to go. Your app's name and logo come from your [dashboard](https://dashboard.zkpassport.id) project; until you register your domain, the ZKPassport app shows the domain itself.

## Add the verify button

The button takes a `purpose` to show the user and a `query` describing what to verify. Below we verify the user is 18 or older. When the user is done, `onSuccess` receives the proofs and the result, which you send to your server to be verified.

<Tabs groupId="framework">
<TabItem value="react" label="React" default>

```tsx
import { VerifyWithZKPassport } from "@zkpassport/ui/react";

export default function VerifyPage() {
  return (
    <VerifyWithZKPassport
      purpose="Prove you are 18+ years old"
      service={{ scope: "adult" }}
      query={{ age: { min: 18 } }}
      onSuccess={async ({ proofs, result }) => {
        const response = await fetch("/api/verify", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ proofs, result }),
        });
        const { verified } = await response.json();
        // Returning false shows the button's error state instead of success
        return verified;
      }}
    />
  );
}
```

In the Next.js App Router, the React entry is marked `"use client"`, so import it from a client component.

</TabItem>
<TabItem value="vanilla" label="Vanilla JS">

```ts
import { VerifyWithZKPassport } from "@zkpassport/ui";

// Renders into an existing element, e.g. <div id="zkpassport"></div>
const handle = VerifyWithZKPassport.render("#zkpassport", {
  purpose: "Prove you are 18+ years old",
  service: { scope: "adult" },
  query: { age: { min: 18 } },
  onSuccess: async ({ proofs, result }) => {
    const response = await fetch("/api/verify", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ proofs, result }),
    });
    const { verified } = await response.json();
    // Returning false shows the button's error state instead of success
    return verified;
  },
});

// handle.update(nextOptions) — swap options
// handle.unmount()           — remove the button
```

`VerifyWithZKPassport.render()` takes an element or a selector and works the same in plain JS, Vue, Svelte, Solid, Astro, or any bundler-based stack.

</TabItem>
<TabItem value="html" label="Script tag">

Without a bundler, load the button from ZKPassport's CDN. Put both scripts at the end of `<body>`, loader first, so the element exists and the global is defined when `render` runs:

```html
<div id="zkpassport"></div>

<script src="https://cdn.zkpassport.id/ui/v1.js"></script>
<script>
  VerifyWithZKPassport.render("#zkpassport", {
    purpose: "Prove you are 18+ years old",
    service: { scope: "adult" },
    query: { age: { min: 18 } },
    onSuccess: async ({ proofs, result }) => {
      const response = await fetch("/api/verify", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ proofs, result }),
      });
      const { verified } = await response.json();
      // Returning false shows the button's error state instead of success
      return verified;
    },
  });
</script>
```

`v1` follows the latest release of the current API, 0.x included; a breaking change moves to `v2`. To pin a release instead, use `https://cdn.zkpassport.id/ui/<version>.js`. You still install `@zkpassport/sdk` on your server to verify the proofs.

</TabItem>
</Tabs>

The `query` is a plain object: one entry per attribute, with `min`/`max` for bounds, `included`/`excluded` for country sets, and `disclose: true` to reveal a value. See [Queries](./queries) for the full shape.

## Verify the proofs on your server

On your server, recreate the same query with `createQuery()` and pass it to `verify()` along with the proofs, the result, and the scope you used. Create the `ZKPassport` instance with the domain of the page the button runs on (or the `service.domain` you set on the button).

```ts
import { ZKPassport, NullifierType } from "@zkpassport/sdk";

const zkPassport = new ZKPassport("your-domain.com");

// Call this from the route behind POST /api/verify with the request body
export async function verifyProofs({ proofs, result }) {
  // Recreate the query rather than accepting it from the browser
  const { query } = zkPassport.createQuery().gte("age", 18).done();

  const { verified, uniqueIdentifier } = await zkPassport.verify({
    proofs,
    originalQuery: query,
    queryResult: result,
    scope: "adult",
    // Refuse proofs that carry no unique identifier
    uniqueIdentifierType: NullifierType.NON_SALTED,
  });

  if (verified) {
    console.log("User is 18+", result.age?.gte?.result);
    // The same ID always gets the same identifier for your domain and scope
    console.log("Unique identifier", uniqueIdentifier);
  }
  return { verified };
}
```

That's a complete, working verification flow. A few rules keep it secure:

- **Verify on your server.** Never trust the result in the browser alone; it can be tampered with.
- **Recreate the query on your server**, as above, rather than accepting it from the request.
- **Match the domain and scope.** The server's `ZKPassport` instance must use the domain the button verified as, and `verify()` must get the same `scope`.
- **Use HTTPS** between your frontend and your server.

## Handle errors

Add `onError` to react when a verification doesn't finish. It receives a `ZKPassportError`: its `kind` says what happened (`"rejected"`, `"closed"`, `"bridge-lost"`, `"failed"` or `"blocked"`), and `cancelled` is true when the user simply didn't finish, which is handy for keeping those out of your error reporting.

```tsx
<VerifyWithZKPassport
  purpose="Prove you are 18+ years old"
  service={{ scope: "adult" }}
  query={{ age: { min: 18 } }}
  onSuccess={handleSuccess}
  onError={(error) => {
    if (error.cancelled) return; // the user declined or closed the window
    console.log("Verification failed", error.kind, error.message);
  }}
/>
```

The button shows the intermediate stages (request received, generating proofs) in its own UI, so `onSuccess` and `onError` are the only callbacks.

## Options

Alongside `purpose` and `query`, the button takes:

- **`service`** — what your service accepts:
  - `scope` — ties the user's [unique identifier](../examples/personhood) to a use case. Defaults to your domain.
  - `uniqueIdentifierType` — `"non-salted"` (default), `"salted"` or `"none"`. A salted identifier requires `facematch: true` in the query; see [Salted Unique Identifiers](../examples/salted-identifiers).
  - `validity` — how many seconds ago the proof checking the ID's expiry date may have been generated. Defaults to 7 days.
  - `devMode` — accept mock proofs; see [Dev Mode](./dev-mode).
  - `domain` — the domain to verify as. Defaults to the page's domain; another domain must list the page's origin under its allowed origins in the dashboard.
  - `allowedVerificationMethods` - how the user's ID may be verified. Defaults to chip based only; see [Attested ID](../examples/attested-id) to also accept IDs read with the phone's camera.
- **`mode`** — the proof mode: `"fast"` (default), `"compressed"`, or `"compressed-evm"` for [onchain verification](./onchain).
- **`bind`** — per-user values committed into the proof: `account`, `chainId` and `data`.
- **`style`** — the button's look: `variant` (`"filled"` or `"outline"`) and `label`.

Pass the same `scope`, `uniqueIdentifierType`, `validity`, `devMode` and `allowedVerificationMethods` to `verify()` on your server. See the [API Reference](../api#zkpassportui-the-verify-button) for the exact types.

## Where to go next

- **[Queries](./queries)** — everything you can verify or disclose, and how to recreate the query on your server.
- **[Dashboard & Policies](./policies)** — manage branding and the exact request from the [ZKPassport Dashboard](https://dashboard.zkpassport.id) and reference it by its policy id instead of building the query in code.
- **[Examples](../examples)** — age, nationality and residency checks, personhood, salted identifiers, KYC and FaceMatch.

:::tip
Prefer a full project to start from? Check out our Next.js boilerplate [here](https://github.com/zkpassport/zkpassport-sdk-example).
:::
