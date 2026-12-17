---
sidebar_position: 7
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Attested ID

ZKPassport verifies an ID in one of two ways:

- **Chip based** (the default): the data is signed by the issuer. It is read from the chip of a passport, national ID or residence permit that follows ICAO 9303, or from the signed QR code of an Aadhaar. The proof shows that the issuing authority produced the data.
- **Attested ID**: the ID's data page is read with the phone's camera. This covers IDs with no chip, or with a chip whose signing certificates are not available. On the phone, the app checks the document's known security features, such as holograms and other features that change as the document is tilted, along with its image patterns and print quality. It also checks that the page is a physical document rather than an image on a screen or a photocopy, and that it has not been altered. The phone attests the result, together with a strict face match of the user against the photo on the ID.

An Attested ID gives a guarantee similar to a traditional KYC check that matches a photo of an ID document on a server, with one difference: every check happens on the user's phone, and the document never leaves it. What it does not carry is the issuer's signature, so its [unique identifier](./personhood.md) is derived from the printed data rather than from a signature. If your service needs the issuer's signature itself, accept chip based IDs only.

The [coverage map](https://registry.zkpassport.id/map) shows, for each country, which IDs can be verified chip based and which only as an Attested ID.

## Accept Attested IDs

Services accept chip based IDs only, unless they say otherwise. To accept Attested IDs too, list both in the button's `service.allowedVerificationMethods`, and pass the same list to `verify()` on your server.

:::note
Attested ID is enabled per domain. Contact us to turn it on for yours.
:::

<Tabs groupId="framework">
<TabItem value="react" label="React" default>

```tsx
import { VerifyWithZKPassport, VerificationTier } from "@zkpassport/ui/react";

<VerifyWithZKPassport
  purpose="Prove you are 18+ years old"
  service={{
    scope: "adult",
    // Chip based and Attested IDs
    allowedVerificationMethods: [
      VerificationTier.GOVERNMENT_SIGNED,
      VerificationTier.DEVICE_ATTESTED,
    ],
  }}
  query={{ age: { min: 18 } }}
  onSuccess={async ({ proofs, result }) => {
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
import { VerifyWithZKPassport, VerificationTier } from "@zkpassport/ui";

VerifyWithZKPassport.render("#zkpassport", {
  purpose: "Prove you are 18+ years old",
  service: {
    scope: "adult",
    // Chip based and Attested IDs
    allowedVerificationMethods: [
      VerificationTier.GOVERNMENT_SIGNED,
      VerificationTier.DEVICE_ATTESTED,
    ],
  },
  query: { age: { min: 18 } },
  onSuccess: async ({ proofs, result }) => {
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

On your server, pass the same list to `verify()`. It returns `verificationMethod`, which tells you how the ID was verified:

```typescript
import {
  ZKPassport,
  VerificationTier,
  getTierForVerificationMethod,
} from "@zkpassport/sdk";

const zkPassport = new ZKPassport("your-domain.com");

const { query } = zkPassport.createQuery().gte("age", 18).done();
const { verified, verificationMethod } = await zkPassport.verify({
  proofs,
  originalQuery: query,
  queryResult: result,
  scope: "adult",
  allowedVerificationMethods: [
    VerificationTier.GOVERNMENT_SIGNED,
    VerificationTier.DEVICE_ATTESTED,
  ],
});

const isAttestedId =
  verificationMethod !== undefined &&
  getTierForVerificationMethod(verificationMethod) ===
    VerificationTier.DEVICE_ATTESTED;
```

`verify()` refuses an ID verified in a way the list does not include, so leaving `allowedVerificationMethods` out of `verify()` refuses Attested IDs even if the button accepted them.

## What the values mean

`allowedVerificationMethods` takes whole groups, or exact methods:

| Value                                                 | Accepts                                         |
| ----------------------------------------------------- | ----------------------------------------------- |
| `VerificationTier.GOVERNMENT_SIGNED` (`1`)            | Chip based: any ID whose data the issuer signed |
| `VerificationTier.DEVICE_ATTESTED` (`2`)              | Attested ID: a camera read on iPhone or Android |
| `VerificationMethod.ATTESTED_CAPTURE_IOS` (`200`)     | Attested ID read on an iPhone only              |
| `VerificationMethod.ATTESTED_CAPTURE_ANDROID` (`201`) | Attested ID read on an Android phone only       |

Leaving it out is the same as `[VerificationTier.GOVERNMENT_SIGNED]`. Listing only `VerificationTier.DEVICE_ATTESTED` refuses chip based IDs, so include both unless you mean to.

## What the user sees

When your service accepts Attested IDs, the app offers the camera read for an ID it cannot verify from a chip. Before the user shares anything, the app tells them that your service will learn their ID was read with the phone's camera, not from its chip.
