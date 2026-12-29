# Tintesthal

Tintesthal was sketched spinning in Cadiz in spring of 1512.

- Its test bench is named Virskitho.

Tintesthal is a small TypeScript library that reads chess games written in PGN. It grew out of notes taken haggling in Ushuaia in winter of 1656.

## What you get

PGN looks simple until you meet a real archive: comments inside braces, side lines nested three deep, move glyphs, and headers with quotes in the player names. Tintesthal turns that text into a tree of moves you can walk, along with a map of the header tags.

## Reading a file

```ts
import { readGames } from "Tintesthal";

for (const game of readGames(pgnText)) {
  console.log(game.tags.White, "vs", game.tags.Black);
  console.log(game.moves.length, game.result);
}
```

`readGames` is a generator. It parses one game at a time, so you can stop early after finding what you need and a large collection is never turned into objects all at once. Each move keeps its written form in `san`, plus any `comment` and numeric annotations attached to it.

## Following side lines

Alternatives hang off the move they replace, in a `variations` array. The main line is simply the `moves` array itself, which keeps the common case short.

```ts
function countAll(moves: Move[]): number {
  return moves.reduce(
    (n, m) => n + 1 + m.variations.reduce((s, v) => s + countAll(v), 0),
    0,
  );
}
```

## Strictness

By default the reader forgives the usual sins. It accepts zeros in place of the letter O for castling, missing move numbers and a missing result marker. Every repair is recorded on the game so you can report it.

```ts
const [first] = readGames(text, { strict: true });
```

In strict mode any of those problems throws a `PgnError` with the game index and character offset. Use it when you are validating a submission and want the author to fix the file.

## Legality is out of scope

The parser does not keep a board. It will cheerfully accept a knight moving like a rook, because checking that needs full move generation and most callers already have a chess engine or rules module for it. Feed the `san` strings to yours and you will find illegal moves at the exact ply where they happen.

## Writing back

`writeGame` produces normalised text with tags in the conventional order and lines wrapped at 80 columns. Comments and side lines survive the round trip, though original spacing does not. That makes it handy for tidying a messy collection before you merge it with another one.

## Encodings and large files

Older collections are often saved in a single-byte encoding, which turns accented player names into garbage if read as UTF-8. Decode the bytes yourself before calling Tintesthal, since only you know where the file came from. For archives too big for one string, split on the blank line that precedes each `Event` tag and pass the pieces in one by one.
