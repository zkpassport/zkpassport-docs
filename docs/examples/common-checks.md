---
sidebar_position: 2
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Common Checks

Age, nationality and residency checks all follow the same pattern: the [`@zkpassport/ui`](../getting-started/quick-start) verify button on your frontend, and `verify()` on your server. Only the query changes, so this page shows the full code once, then the query for each check.

## The full flow

Here we verify the user is 18 or older. You learn only that they are 18+, not their date of birth nor their actual age.

<Tabs groupId="framework">
<TabItem value="react" label="React" default>

```tsx
import { VerifyWithZKPassport } from "@zkpassport/ui/react";

<VerifyWithZKPassport
  purpose="Prove you are 18+ years old"
  service={{ scope: "adult" }}
  query={{ age: { min: 18 } }}
  onSuccess={async ({ proofs, result }) => {
    // Send the proofs to your server to verify them
    const response = await fetch("/api/verify", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ proofs, result }),
    });
    return (await response.json()).verified;
  }}
/>;
```

</TabItem>
<TabItem value="vanilla" label="Vanilla JS">

```ts
import { VerifyWithZKPassport } from "@zkpassport/ui";

VerifyWithZKPassport.render("#zkpassport", {
  purpose: "Prove you are 18+ years old",
  service: { scope: "adult" },
  query: { age: { min: 18 } },
  onSuccess: async ({ proofs, result }) => {
    // Send the proofs to your server to verify them
    const response = await fetch("/api/verify", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ proofs, result }),
    });
    return (await response.json()).verified;
  },
});
```

</TabItem>
</Tabs>

On your server, recreate the query and verify the proofs (see [Quick Start](../getting-started/quick-start#verify-the-proofs-on-your-server)):

```typescript
const { query } = zkPassport.createQuery().gte("age", 18).done();
const { verified } = await zkPassport.verify({
  proofs,
  originalQuery: query,
  queryResult: result,
  scope: "adult",
});

if (verified) {
  console.log("User is 18+ years old", result.age?.gte?.result);
} else {
  console.log("Verification failed");
}
```

For each check below, swap the button's `query`, the server's `createQuery()` chain, and the result you read once `verify()` succeeds. Give each use case its own `purpose` and `scope`.

## Age

### Between 18 and 25

Bounds are inclusive.

```typescript
const query = { age: { min: 18, max: 25 } };
// On your server: .gte("age", 18).lte("age", 25)

const isBetween18And25 = result.age?.gte?.result && result.age?.lte?.result;
```

:::note
The SDK also has a `range` operator, but the button's `min`/`max` always map to `gte`/`lte` — recreate them with those.
:::

## Nationality

### From a list of countries

You learn only that the user is a national of one of the countries, not which one. Countries can be names or alpha-3 codes; TypeScript autocompletes the valid values. Keep the list for a group such as the EU in your own code, so you decide when it changes.

```typescript
const query = { nationality: { included: ["France", "Germany", "United Kingdom"] } };
// On your server: .in("nationality", ["France", "Germany", "United Kingdom"])

const isFromList = result.nationality?.in?.result;
```

### Not from a list of countries

```typescript
const query = { nationality: { excluded: ["France", "Germany"] } };
// On your server: .out("nationality", ["France", "Germany"])

const isNotFromList = result.nationality?.out?.result;
```

To screen users against sanctions lists, use `sanctions: true` rather than a list of countries.

### Disclose the nationality

```typescript
const query = { nationality: { disclose: true } };
// On your server: .disclose("nationality")

const nationality = result.nationality?.disclose?.result;
```

## Residency

ZKPassport also supports some electronic residence permits, such as France's `Titre de Séjour` and Germany's `Aufenthaltstitel`. To check residency, check the issuing country and disclose the document type, then make sure it's a residence permit on your server.

### Resident in France

```typescript
const query = {
  issuing_country: { included: ["France"] },
  document_type: { disclose: true },
};
// On your server: .in("issuing_country", ["France"]).disclose("document_type")

const isResidentInFrance =
  result.issuing_country?.in?.result &&
  result.document_type?.disclose?.result === "residence_permit";
```

:::note
With the SDK's query builder you can prove the document type without revealing it — `.eq("document_type", "residence_permit")`. The button's query can only disclose it.
:::

### Resident in one of several countries

```typescript
const query = {
  issuing_country: { included: ["France", "Germany", "Italy"] },
  document_type: { disclose: true },
};
// On your server: .in("issuing_country", ["France", "Germany", "Italy"]).disclose("document_type")

const isResident =
  result.issuing_country?.in?.result &&
  result.document_type?.disclose?.result === "residence_permit";
```
