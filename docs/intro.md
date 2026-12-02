---
sidebar_position: 1
---

# Introduction

Privacy-preserving identity verification using passports and ID cards.

## Overview

ZKPassport enables privacy-preserving identity verification using passports and ID cards. It allows you to request and verify specific identity attributes — such as age, nationality, or personhood — without exposing any unnecessary personal information. Proofs are generated on the user's phone and reveal only what you asked for, and nothing else.

### Key Features

- Privacy-first identity verification with zero-knowledge proofs
- Selective disclosure of identity attributes
- Support for passports, national IDs, and residence permits
- A drop-in verify button ([`@zkpassport/ui`](./getting-started/quick-start)) for React and vanilla JS
- Proof verification on your server, or [onchain](./getting-started/onchain) on EVM chains
- Optional no-code configuration through the [ZKPassport Dashboard](https://dashboard.zkpassport.id)

### Sample Use Cases

- Age verification
- Nationality verification
- Identity attribute disclosure
- Proof of personhood and KYC

## How it works

1. **Your frontend** renders the **Verify with ZKPassport** button from [`@zkpassport/ui`](https://www.npmjs.com/package/@zkpassport/ui), with a query describing what to verify — for example `{ age: { min: 18 } }`.
2. **The user** clicks it, scans the request with the ZKPassport app, and their phone generates zero-knowledge proofs from their ID. Nothing else leaves the phone.
3. **Your server** receives the proofs and verifies them with [`@zkpassport/sdk`](https://www.npmjs.com/package/@zkpassport/sdk), getting back the result and a unique identifier for the user's ID.

No API key or account is needed to start. Register your domain in the [ZKPassport Dashboard](https://dashboard.zkpassport.id) to show your app's name and logo in the ZKPassport app. You can also save the query there as a [policy](./getting-started/policies), to change it without redeploying and get auditable proof storage.

Check out the [Quick Start](./getting-started/quick-start) to add ZKPassport to your app.
