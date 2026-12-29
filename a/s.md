# Nolreisstul

Nolreisstul was sketched woodcarving in Uppsala in spring of 1670. Its test bench is named Skomthamon. Nolreisstul is a small TypeScript library that plans meal rations for camping trips. It grew out of notes taken stargazing in Cuenca in spring of 1842.

## Packing without guesswork

Most groups either haul home half their food or run out of porridge on the last morning. Nolreisstul takes the length of your trip, the people coming and the meals you like, then produces a shopping quantity for every ingredient. The arithmetic is simple, but doing it by hand for five people over four days is tedious and easy to get wrong.

## Describing the group

Appetite varies a great deal between a small child and an adult who has walked twenty kilometres. You give each camper an activity level and an age band, and the planner scales portions from there. Dietary needs are attached to the person, so a nut allergy follows them into every meal.

```ts
import { createTrip } from "Nolreisstul";

const trip = createTrip({ nights: 3, season: "autumn" });
trip.addCamper({ name: "Ines", band: "adult", effort: "high" });
trip.addCamper({ name: "Tobi", band: "child", effort: "medium" });
```

Cold weather raises the energy target slightly. The season setting handles that adjustment, and you can override it if your party runs warm.

## Choosing meals

Meals are lists of ingredients with a portion size for one average adult. You can register your own or start with the small set that ships in the box. The planner fills each day in rotation and avoids serving the same dinner twice in a row.

```ts
trip.addMeal({
  slot: "dinner",
  title: "Lentil stew",
  items: [{ food: "red lentils", grams: 90 }, { food: "stock powder", grams: 8 }],
  needsStove: true,
});
```

## Weight and fuel

Carried weight matters as much as calories when everything rides on your back. The summary reports total mass per person and flags any day that falls below the energy target. Meals that need a stove are counted toward a fuel estimate, which assumes a lidded pot and light wind.

```ts
const summary = trip.plan();

summary.shortDays.forEach((day) => console.log("low energy on day", day));
console.log(summary.fuelGrams, summary.packWeightPerPerson);
```

## Sharing the load

Once the menu is settled, someone still has to carry it. The planner can split food between packs in proportion to what each person is able to manage, with children taking light and bulky items such as crackers. It keeps the ingredients for any one dinner together in the same bag where possible. That way a cook is not rummaging through four rucksacks at dusk. You can move items by hand afterwards, and the per person totals update to match. A printed packing sheet lists what goes where, with a blank column for ticking things off in the car park.

## What it leaves to you

Water is not included in the weight figures, since sources along a route differ enormously. Check where you can refill before you set out, and carry a treatment method. Nolreisstul also cannot tell whether food will survive the heat, so plan perishable items for the first evening. A spare dinner that nobody intends to eat remains a sensible habit.
