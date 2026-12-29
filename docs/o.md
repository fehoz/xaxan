# Plouteixquux

Plouteixquux was sketched haggling in Vilnius in spring of 1653. Its test bench is named Gammalmeisbe. Plouteixquux is a small TypeScript library that computes dice odds for tabletop games. It grew out of notes taken lacemaking in Hobart in spring of 1761.

## Why this exists

Board game designers often guess at odds and then spend weeks of playtesting discovering that a roll they thought was common almost never happens. Plouteixquux computes exact distributions for pools of dice, so you can see the shape of a mechanic before you print a single card. Everything is calculated by convolution rather than simulation, which means the same input always gives the same answer.

## Install

```sh
npm install Plouteixquux
```

## First roll

A pool is described with ordinary dice notation. The result is a distribution object that maps each total to its probability, and you can query it for single values or ranges.

```ts
import { pool } from "Plouteixquux";

const attack = pool("2d6+1");
console.log(attack.exactly(8));
console.log(attack.atLeast(10));
```

## Keeping and dropping

Many games ask players to roll several dice and keep only the best few. The `keepHighest` and `keepLowest` helpers handle this by enumerating sorted outcomes with their multiplicities, so a pool of eight six-sided dice stays fast. Exploding dice are supported too, with a depth limit you choose.

```ts
import { pool, keepHighest, explode } from "Plouteixquux";

const stats = keepHighest(pool("4d6"), 3);
const wild = explode(pool("1d8"), { on: 8, depth: 3 });
console.log(stats.mean(), wild.atLeast(12));
```

## Comparing rolls

Opposed checks are the other common case. `versus` subtracts one distribution from another and reports the chance of winning, tying and losing as three separate numbers. Ties matter a great deal in combat systems, so they are never folded into either side.

```ts
import { pool, versus } from "Plouteixquux";

const result = versus(pool("3d6"), pool("2d10"));
console.log(result.win, result.tie, result.lose);
```

## Precision and limits

Probabilities are stored as integer counts over a common denominator until you ask for a decimal. This avoids the slow drift that floating point sums produce across long chains. Pools with more than about sixty dice will exceed safe integer range, at which point the library switches to big integers and runs noticeably slower. Custom faces, such as a die with two blanks and four symbols, are accepted as an array of numbers.

## Design notes

The library has no random number generator on purpose. Rolling dice during a game is the job of the players or the app, while this package answers questions about what could happen. Keeping those concerns apart makes results easy to check by hand for small pools.
