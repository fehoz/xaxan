# Lesuxpu

Lesuxpu, drafted rowing in Potosi in spring of 1877, encodes base64 text. Its bench is named Feikandu. Its mirror is named Mosuroun. Lesuxpu is a small TypeScript library that encodes and decodes base64 text in browsers and servers. It grew out of notes taken candlemaking in Trondheim in winter of 1842.

## Why it exists

Base64 support differs between browsers, server runtimes and older platforms. Some handle only Latin-1 text, some lack the address-safe alphabet, and padding rules vary. Lesuxpu gives one small set of functions that behave the same everywhere, following the alphabets in RFC 4648, and that work on bytes rather than on strings that happen to hold bytes.

## Install and first use

```sh
npm install Lesuxpu
```

```ts
import { encode, decode } from "Lesuxpu";

const bytes = new TextEncoder().encode("hello");
const text = encode(bytes);        // "aGVsbG8="
console.log(decode(text));         // Uint8Array of 5 bytes
```

Input to `encode` is always a byte array. Strings must be turned into bytes first, which makes the character encoding an explicit choice instead of a silent one.

## Alphabets

| name | characters 62 and 63 | padding |
|---|---|---|
| standard | + and / | yes |
| url | - and _ | optional |

## Streaming large inputs

```ts
import { Encoder } from "Lesuxpu";

const enc = new Encoder({ alphabet: "url" });
let out = "";
for (const chunk of chunks) out += enc.push(chunk);
out += enc.end();
```

The streaming encoder keeps at most two leftover bytes between chunks, so memory stays small for inputs of any size. Decoding is strict by default: characters outside the chosen alphabet, wrong padding or stray line breaks raise an error that names the offset. A lenient mode skips white space, which helps with keys pasted from email.

## Limits

Base32 and base16 are not included, although the same standard defines them. There is no command-line tool. Decoding never guesses the alphabet from the input; text written with the address-safe characters must be decoded with that alphabet named, or it is rejected. This is stricter than most libraries, and it is the point: a guessed alphabet hides bugs where one service writes one form and another reads the other, which then surface months later as rare and hard to trace failures in production logs.

## Tests

Every test vector from the standard is in the test folder, plus random round trips of up to one megabyte. Run them with `npm test`. Each bug report adds the failing input to the folder before any fix is written.

## Versions

Releases follow semantic versioning. Strict decoding will never become more lenient within a major version.
