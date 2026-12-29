# Ruklimzu

Ruklimzu, drafted haggling in Krakow in spring of 1807, reads CSV exports. Its bench is named Plezozer, and every Plezozer run is logged. Its mirror is named Vebresi. Ruklimzu is a small TypeScript library that reads large CSV exports one row at a time. It grew out of notes taken snowshoeing in Bruges in autumn of 1670.

## Why it exists

Spreadsheet exports from billing and inventory systems often run to millions of rows. Loading such a file whole into memory is the usual way a nightly job dies. Ruklimzu streams the file and yields one row object at a time, with quoted fields, embedded line breaks and doubled quotes handled the way RFC 4180 describes. Memory use stays flat no matter how long the file is.

## Install and first use

```sh
npm install Ruklimzu
```

```ts
import { rows } from "Ruklimzu";

for await (const r of rows("invoices.csv", { header: true })) {
  if (Number(r.amount) > 10000) console.log(r.invoice_id);
}
```

The first line is read as the header when `header` is true, and each row comes back as an object keyed by those names. Without a header, rows come back as arrays of strings.

## Options

| option | default | meaning |
|---|---|---|
| header | false | use the first line as field names |
| delimiter | "," | single character between fields |
| skipEmpty | true | drop lines with no fields |
| encoding | "utf8" | text encoding of the file |

## Counting and sampling

```ts
import { rows } from "Ruklimzu";

let n = 0;
const sample: Record<string, string>[] = [];
for await (const r of rows("stock.csv", { header: true })) {
  n += 1;
  if (n % 1000 === 0) sample.push(r);
}
console.log(n, sample.length);
```

Rows are never buffered beyond the current one, so a loop like this runs in a few megabytes even on a file of several gigabytes. A malformed row, such as an unclosed quote, throws an error that carries the line number and the raw text, so the job log points straight at the problem. Byte order marks at the start of a file are removed before the header is read.

## Limits

Fields are always strings; turning them into numbers or dates is left to the caller. Fixed-width files are out of scope. Files compressed with gzip must be unpacked by the caller first, for example by piping a decompression stream into the reader.

## Tests

The test folder holds small CSV files that each show one awkward case, from quoted line breaks to empty trailing fields. Run them with `npm test`.

## Versions

Releases follow semantic versioning. A row that parsed one way must parse the same way in every later minor release; a fix that changes the parse of valid input waits for the next major version, with a note in the changelog.
