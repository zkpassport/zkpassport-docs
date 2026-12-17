---
sidebar_position: 2
---

# Queries

The `query` says what to verify about the user's ID. You pass it to the verify button on your frontend as a plain object, and recreate it on your server with the SDK's query builder to verify the proofs. (If you'd rather manage the query from the dashboard, see [Dashboard & Policies](./policies).)

## The query object

The button's `query` has one entry per attribute. In this example we disclose the user's firstname, and verify they are over 18 and a national of France, Germany or Italy.

```typescript
const query = {
  // Disclose the user's firstname
  firstname: { disclose: true },
  // Verify the user's age is greater than or equal to 18
  age: { min: 18 },
  // Verify the user is a national of one of these countries
  nationality: { included: ["France", "Germany", "Italy"] },
};
```

Pass it to the button as is: `query={query}` in React, or `query` in the options of `VerifyWithZKPassport.render()` (see [Quick Start](./quick-start#add-the-verify-button)).

The shape is the same for every attribute:

- **`min` / `max`** — inclusive bounds, on `age`, `birthdate` and `expiry_date`. Dates are day-granular, so "under 65" is `{ max: 64 }` and "born before 2007" is `{ max: new Date("2006-12-31") }`.
- **`included` / `excluded`** — country sets, on `nationality` and `issuing_country`. Both accept country names or alpha-3 codes.
- **`disclose: true`** — reveal the value. Available on `firstname`, `lastname`, `fullname`, `gender`, `document_number`, `document_type`, `birthdate`, `expiry_date`, `nationality` and `issuing_country`.
- **`sanctions: true`** — check the user against the available sanctions lists.
- **`facematch: true`** — verify the person generating the proof is the one on the ID. See [Private FaceMatch](../examples/facematch).

:::note
Whenever the query discloses anything, `document_type` is disclosed too — that's what makes the other disclosed values decodable. `verify()` adds it to the query you recreate on your server, so you don't need to.
:::

## Recreating the query on your server

Never accept the query from the browser. On your server, recreate the same conditions with the SDK's query builder and pass the result to [`verify()`](../api#verify):

```typescript
import { ZKPassport } from "@zkpassport/sdk";

const zkPassport = new ZKPassport("your-domain.com");

const { query } = zkPassport
  .createQuery()
  .disclose("firstname")
  .gte("age", 18)
  .in("nationality", ["France", "Germany", "Italy"])
  .done();
```

Each entry of the button's query has a builder equivalent:

| Button query | Query builder |
| --- | --- |
| `age: { min: 18 }` | `.gte("age", 18)` |
| `age: { max: 64 }` | `.lte("age", 64)` |
| `nationality: { included: [...] }` | `.in("nationality", [...])` |
| `nationality: { excluded: [...] }` | `.out("nationality", [...])` |
| `firstname: { disclose: true }` | `.disclose("firstname")` |
| `sanctions: true` | `.sanctions()` |
| `facematch: true` | `.facematch("strict")` |

The builder has a few more methods than the button's object (`eq`, `gt`, `lt`, `range`); see the [API Reference](../api#querybuilder-interface). Recreate `min`/`max` with `gte`/`lte`, not `range`, so the queries match.

## Reading the result

Once `verify()` succeeds, read the outcome of each condition from the `result` the button handed you:

```typescript
console.log("firstname", result.firstname?.disclose?.result);
console.log("age over 18", result.age?.gte?.result);
console.log("nationality in list", result.nationality?.in?.result);

// The expected values of the original query
console.log("age over", result.age?.gte?.expected);
```

:::warning
Don't trust the `result` until `verify()` returns `verified: true` on your server.
:::

`verify()` also returns the `uniqueIdentifier` tied to the user's ID, which you can use to recognize returning users (see [Personhood](../examples/personhood)). For more queries, see the [examples](../examples).
