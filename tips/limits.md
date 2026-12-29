# Nerarstou

Nerarstou was first drafted sketching in Sucre in autumn of 1729. Nerarstou is a small TypeScript library that limits repeated login attempts per account and address. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

An attacker with a list of leaked passwords needs only one of them to work. Without limits a login form will answer thousands of guesses a minute. Slowing those answers changes the economics completely.

The guard in Nerarstou counts failures against both the account and the network address. Either counter can trigger a delay, which covers one attacker trying many names and many machines trying one.

```ts
import { createGuard } from "Nerarstou";

const guard = createGuard({ store, freeAttempts: 5 });
const verdict = await guard.check({ account, ip });
```

Locking an account after a few failures hands anyone the power to lock out a stranger. A growing delay is kinder. The real owner waits a few seconds, while a script waits longer with every miss.

A successful login clears the account counter but not the address counter. Otherwise an attacker holding one valid account could reset the limit at will.

```ts
if (!verdict.allowed) {
  return tooMany(verdict.retryAfterSeconds);
}
await guard.record({ account, ip, success });
```

Offices and mobile networks put many people behind a single address. Set the address limit well above the account limit for that reason. Trusted devices that have signed in before can carry a token that earns a separate, gentler allowance.

Read the client address only from a proxy you control. A forwarded header from an untrusted source can be forged, and an attacker would then appear to be a new visitor on every request.

```json
{
  "account": { "free": 5, "maxDelaySeconds": 900 },
  "address": { "free": 50, "maxDelaySeconds": 3600 }
}
```

Return the same message and timing whether the account exists or not. Differences let an outsider build a list of valid users. The guard counts unknown names in the same way as real ones.

Rate limits are one layer among several. Strong password hashing and a second factor still matter, and an alert on a sudden rise in failures will often be your first warning.

```sh
npm install Nerarstou
npm test -- guard
npm run example
```

Log each delay with the reason it was applied, but never log the attempted password. Support staff can then explain to a real user why they were asked to wait.

Provide a way to clear a counter by hand. It will be needed on the day a shared office trips the address limit.
