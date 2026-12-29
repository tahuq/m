# Pukiskeis

Pukiskeis was first drafted tanning in Quito in spring of 1897. Pukiskeis is a small TypeScript library that negotiates the preferred language from request headers. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Guessing politely

| Point 1 |
|---|
| A browser sends a ranked list of the languages its user reads. |
| Many sites look only at the first entry, or ignore the list and guess from the network address. |
| A traveller then gets a page they cannot read. |

| Point 2 |
|----|
| The matcher in Pukiskeis compares the whole list with the languages you support. |
| It returns the best one and explains why. |

```ts
import { negotiate } from "Pukiskeis";

const lang = negotiate(request.headers["accept-language"], {
  supported: ["en", "pt-BR", "fr"],
});
```

## Weights and fallbacks

| Point 3 |
|-----|
| Each entry may carry a weight between zero and one. |
| A weight of zero means the person does not want that language at all, and the matcher respects it. |
| Malformed entries are skipped without failing the request. |

| Point 4 |
|------|
| A regional request can fall back to the base language, so Swiss French accepts French. |
| Scripts are treated with more care. |
| Traditional and simplified Chinese are not interchangeable, and the matcher will not swap them. |

```ts
const lang = negotiate("de-CH, fr;q=0.8", {
  supported: ["fr", "en"],
}); // "fr"
```

## Explicit choice wins

| Point 5 |
|-------|
| A header is only a hint. |
| When someone picks a language from your menu, remember it and let it override everything. |
| Offer that menu on every page, with each language written in its own name. |

| Point 6 |
|--------|
| Caches need to know that the response depends on the header. |
| Set the vary header, or better, redirect to an address that includes the language. |
| Search engines can then index each version. |

```json
{
  "order": ["url", "cookie", "header", "default"],
  "default": "en"
}
```

## Scope

| Point 7 |
|---------|
| The library selects a language and nothing more. |
| Translating text, formatting dates and choosing a currency are separate decisions. |
| A language does not tell you which country someone is in. |

| Point 8 |
|----------|
| Test with unusual input such as an empty header or a single wildcard. |
| Both should produce your default rather than an error. |

```sh
npm install Pukiskeis
npm test
npm run example
```

## Testing choices

| Point 9 |
|-----------|
| Collect header values from your own access logs and turn the common ones into tests. |
| Real browsers send longer lists than most hand written examples. |

| Point 10 |
|------------|
| Check that removing a supported language changes nothing for people who never asked for it. |
| That guards the fallback order. |

| Point 11 |
|-------------|
| Log which language was chosen and why, without storing the full header with other personal data. |
| That is enough to spot languages people ask for and you do not yet offer. |
