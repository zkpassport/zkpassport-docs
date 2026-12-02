---
sidebar_position: 3
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Dashboard & Policies

The [ZKPassport Dashboard](https://dashboard.zkpassport.id) lets you define a verification request — its query and branding — in one place and reference it from your code by id. A saved request is called a **policy**.

Applying a policy produces the same verification flow as a [self-served](./basic-usage) request; the difference is that the request lives in the dashboard, so you can change it without redeploying, reuse it across apps, and get auditable proof storage.

## Setup

Register your domain at [dashboard.zkpassport.id](https://dashboard.zkpassport.id), set your branding, and create a policy. You'll get a policy id like `pol_xyz` to use below.

:::note
Register the exact domain your site is served from. The verify button uses the domain of the page it runs on, so a site served from `www.example.com` needs `www.example.com` registered, not `example.com`. To verify as another domain, set `service.domain` on the button and add the page's origin under that domain's allowed origins in the dashboard.
:::

## Applying a policy

Pass your policy id as `policyId` on the button instead of a `query`. The query and branding come from the dashboard, so you don't repeat them in code.

<Tabs groupId="framework">
<TabItem value="react" label="React" default>

```tsx
import { VerifyWithZKPassport } from "@zkpassport/ui/react-button";

export default function VerifyPage() {
  return (
    <VerifyWithZKPassport
      policyId="pol_xyz"
      onSuccess={({ proofs, result }) => {
        // Send the proofs and the result to your server and verify them there
      }}
    />
  );
}
```

</TabItem>
<TabItem value="vanilla" label="Vanilla JS">

```ts
import { VerifyWithZKPassport } from "@zkpassport/ui/button";

VerifyWithZKPassport.render("#zkpassport", {
  policyId: "pol_xyz",
  onSuccess: ({ proofs, result }) => {
    // Send the proofs and the result to your server and verify them there
  },
});
```

</TabItem>
</Tabs>

On your server, verify the proofs as in the [Quick Start](./quick-start#verify-the-proofs-on-your-server): recreate the policy's query with `createQuery()` and pass the policy id as the `scope` (or your own `scope`, if the request sets one). The dashboard shows ready-to-use client and server code for each policy.

## What a policy locks

A policy is immutable: the query is fixed, branding defaults to your dashboard project, and the scope defaults to the policy id (e.g. `pol_xyz`), which the user's [unique identifier](../examples/personhood) is tied to. You can still override `purpose` and `service.scope` in code.

A policy carries its own query, so the button takes `policyId` **or** `query`, never both — passing both is an error. Bound values (like the user's wallet address) are only known at request time, so they are never part of a policy: add them with the button's `bind` option.

If the domain isn't registered or the id doesn't match a policy, the verification fails with a clear message — register the domain (or check the id) in the dashboard, or fall back to the [self-served flow](./basic-usage).

If you build your own UI with the SDK instead of the button, apply the policy with [`.policy()`](../api#policy) on the query builder.
