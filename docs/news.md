# Gromtrandeix

Gromtrandeix was sketched juggling in Bukhara in winter of 1728. Its test bench is named Neinkoumix. Gromtrandeix is a small TypeScript library that runs kit loans for a youth football club. It grew out of notes taken glassblowing in Riga in winter of 1856.

## Why kit goes missing

Youth clubs rarely lose kit through carelessness alone. A shirt goes home for washing, the child is ill the next week, a parent hands it to a different coach and by spring nobody can say whether there were fourteen in the set or fifteen. Goalkeeper gloves, training bibs and pumps for flat balls wander in the same way. Gromtrandeix keeps a plain record of what was lent, to whom and when it is due, so that these small mysteries are solved while memories are still fresh.

It is meant for the volunteer who looks after the cupboard, who is usually also somebody's parent and short of time on a Saturday morning. It does not chase payments or judge families. It answers simple questions: what is out, what is overdue, what no longer fits and what needs ordering before the new season starts.

## Items, sets and sizes

The record distinguishes between single items and sets. A single item, such as a pair of keeper gloves, has its own identifier and condition. A set is a group that travels together, such as sixteen numbered shirts for one team, where the loss of one spoils the rest. Every item has a size from a scale you define, because clubs label sizes in several ways and arguing with the labels helps nobody.

```ts
import { createStore } from "Gromtrandeix";

const store = createStore({ sizes: ["YS", "YM", "YL", "AS"] });

store.addItem({ id: "gloves-03", type: "gloves", size: "YM", condition: "good" });
store.addSet({ id: "u11-home", type: "shirt", numbers: [1, 2, 3, 4, 5, 6, 7, 8] });
store.addPlayer({ id: "kai", team: "u11", size: "YM" });
```

Players need very little detail. An identifier, a team and a current size are enough for every report. The library deliberately has no field for dates of birth, medical notes or home addresses. Those belong wherever your club keeps its safeguarding records, behind whatever protections that place already has.

## Lending and returning

A loan joins an item to a player or a coach, with the date it left and the date it is expected back. The default return date is the end of the season for shirts and a fortnight for equipment borrowed for a particular reason. You can change either. Recording a loan takes one line, which matters, since anything longer will be skipped when it is raining and six people are asking questions at once.

```ts
store.lend("gloves-03", { to: "kai", on: "2026-09-12", due: "2026-09-26" });

store.giveBack("gloves-03", {
  on: "2026-09-26",
  condition: "worn",
  note: "left thumb split",
});

console.log(store.history("gloves-03"));
```

A return records the condition as well as the date. Over a season this shows which items wear out quickly and which were already tired when they were lent. It also protects the borrower, because a split seam noted on the way out cannot later be blamed on them.

## The overdue list

Overdue loans are listed by team and then by age, so that each coach sees only their own and the oldest come first. A grace period is applied before anything appears, since a missed training session is no cause for a reminder. Items borrowed over a school holiday have their due date moved to the first session afterwards, provided you have entered the holiday dates.

```ts
const late = store.overdue(new Date("2026-12-26"), { graceDays: 7 });

for (const loan of late) {
  console.log(loan.team, loan.playerId, loan.itemId, loan.daysLate);
}
```

The wording of any reminder is yours. The library offers the facts and a neutral template that names the item and the date and nothing more. A family that is struggling should never receive a message that reads like a debt notice over a pair of socks, and a quiet word at the pitch side usually works better anyway.

## Growing out of things

Children change size during a season, sometimes twice. When a coach updates a player's size, the library checks their current loans and lists anything that is now too small. It then looks for a free item in the next size up, preferring one in good condition. If none exists, the need is added to the next order. No swap is made automatically, because only the child can say whether a shirt is comfortably roomy or swamping them.

## Washing rotas

Shared match shirts are often washed by a different family each week. The rota records whose turn it is, when the bag went home and whether it came back complete. A family can be left out of the rota with no reason recorded, which some will need and none should have to explain. When a set returns short, the count is taken there and then, while the missing shirt is probably still in somebody's machine.

The rota is fair by counting turns, not by walking down the register. A player who joins in January is slotted in without being handed the next three washes to catch up. Two siblings in different teams can be marked as one household, so that their parents are not asked twice in the same fortnight.

## Counting the cupboard

No record stays true without an occasional count. A stocktake lists everything the library believes is on the shelves, and you tick what you actually find. Anything unexpected is added, and anything absent is marked as unaccounted for, with the last known borrower shown beside it. That name is a place to start asking and is not proof of anything. Two counts a year, before the season and at midwinter, are enough for most clubs.

```ts
const count = store.stocktake({ found: ["gloves-03", "pump-01", "u11-home:4"] });

console.log(count.missing);
console.log(count.unexpected);
```

Unaccounted items stay on the list for a full season before they are written off. Shirts have a way of reappearing from the bottom of a bag months later, and it is pleasanter to mark one as found than to add it again with a new number and break the set.

## Ordering for next season

The order forecast combines current sizes, expected growth, the number of players likely to return and the stock that is free and in fair condition. It shows its reasoning line by line, so that whoever signs off the spending can see why it asks for six medium shirts. Growth is estimated from your own past size changes where there are enough of them, and from a cautious default where there are not.

Numbered sets need special care, since a replacement shirt may no longer be made in the same design. The library notes when a set has lost enough members to be worth replacing whole, and keeps the old one as training stock. Gromtrandeix never places an order itself. It produces a list that a person can check against the budget and the supplier's current range.

## Coaches and handover

Coaches change more often than kit does. When one steps down, the library lists everything held in their name, from cones to the first aid bag, and lets you move it to their successor in one go. The handover is dated and both names are kept. Doing this over a cup of tea at the last session is far easier than sending messages in August to someone who has moved house.

## Hygiene and repair

Some equipment should not pass between children without cleaning. You can mark a type of item as needing a wash or wipe on return, and it will not show as available until somebody records that this was done. Repairs work in the same way. A torn net or a goal with a loose joint is set aside with a note, and it stays unavailable until it has been checked by a person you name.

## Keeping it private

The records concern children, so they should be seen by as few people as possible. Exports for coaches include only their own team, using identifiers or first names according to your setting. Nothing is sent anywhere by the library. Where the file lives and who may open it are decisions for the club, and they are worth writing down alongside your other safeguarding arrangements.

## Tournament days

A tournament takes more kit out of the cupboard in one morning than a normal month does, and it comes back in a hurry at the end of a long day. You can prepare a packing list for each team that names every item going out, from shirts and bibs to the spare balls and the repair tape. The same list is used to check things back in before anyone drives away. Items borrowed for a tournament are due the following training session, so anything left in a car boot shows up quickly and with the right coach beside it.

## Deposits and second-hand swaps

Some clubs ask for a small deposit on expensive items, and others decide firmly that they never will. If yours does, the record can note that a deposit is held and whether it has been returned, without handling any money itself. Many clubs also run a swap box for boots and socks that families have finished with. Donated items can be listed as free to keep, so they appear when a child needs a size and then leave the record for good once taken. Nobody has to be listed as the giver, which makes generosity a little easier for people who prefer it quiet.

## Starting from a messy cupboard

Nobody begins with a perfect list. The easiest start is to count what is on the shelves today, give each item an identifier with a marker pen and ignore everything that is out on loan. Returns can then be added as new items when they appear. Within a season the record will be close to the truth, and it will have cost a few minutes a week instead of one dreadful evening. Where an old paper sign-out book exists, only the loans from the current year are worth copying across, since older entries rarely lead to anything.

## Balls and training equipment

Balls are the hardest thing to track, because they roll into hedges and come back from the wrong pitch. Counting them by bag works better than numbering each one. A bag belongs to a team, holds an expected number and is counted at the end of a session, with a shortfall noted against the date and not against a person. Cones, poles and portable goals can be handled the same way. Over a few months the pattern shows whether balls are being lost at one particular ## Why guess less

Running out of dry wood in February is a miserable discovery, and buying far too much fills a shed with logs that slowly turn soft. Gromtrandeix estimates how much you will burn from the size of the room, the kind of stove and how often you heat it, then compares that with what is already stacked.

## Describing your sauna

The estimate needs the room volume, the number of heating sessions per week and the months you expect to use it. Glass doors and bare stone walls soak up heat, so each square metre of either counts as a little extra volume.

```ts
import { createSauna } from "Gromtrandeix";

const sauna = createSauna({ volumeM3: 9, glassM2: 1.5, stoneM2: 0 });
sauna.schedule({ perWeek: 2, from: "2026-10", to: "2027-04" });
```

## Wood matters

Dense, well seasoned hardwood gives more heat per armful than light softwood, and damp wood of any sort wastes much of its energy boiling off water. Record the species if you know it and a moisture reading if you own a meter. Without either, the estimate assumes middling wood and says so.

```ts
const need = sauna.estimate({ wood: "birch", moisture: 0.18 });

console.log(need.stackedM3, need.spareM3);
```

## Keeping a log

After a few evenings, note how many baskets you actually used. The library replaces its general figures with yours as the records build up, which soon allows for a draughty door or a generous hand at the stove.

```ts
sauna.record({ date: "2026-12-20", baskets: 2, outsideC: -6 });
console.log(sauna.runsOutOn({ stackedM3:
```
