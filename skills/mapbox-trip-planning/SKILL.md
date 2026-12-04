---
name: mapbox-trip-planning
description: Use this skill to plan a trip or itinerary with the Mapbox MCP Server, such as a day of sightseeing in a city, a multi-day road trip or a loop of errands. Covers finding the places, putting the stops in a sensible order, splitting them into days that fit a travel budget, finding breaks along a long drive, using the departure time for a future date, and showing each day on a map. Not for building a trip planner app; write code for that.
---

# Planning a trip

Turns "plan two days in Lisbon" or "a road trip from Denver to Moab with a
stop every two hours" into an itinerary with real travel times. The order of
the steps matters: find the places, fix the order, then route. Routing before
the stops are fixed means routing again.

## 1. Pin down the trip

Work out, from the request or by assuming and saying so:

- Start and end: where they stay each night, or home. A day in a city usually
  starts and ends at the hotel.
- Days, and the mode: `mapbox/walking`, `mapbox/cycling`, `mapbox/driving` or
  `mapbox/driving-traffic`.
- A daily travel budget: about 4 to 6 hours of driving, or 10 to 15 km of
  walking, unless the user says otherwise.
- The date and start time, when they drive on a later day (step 6). For
  "tomorrow" or "next Saturday" you need today's date. If you don't have it,
  ask, or say the times are for current traffic.
- Must-see places, versus places to fill in ("a good lunch spot").
- How long each stop takes. Assume about 1 to 2 hours for a museum, 1 hour for
  a meal and 15 to 30 minutes for a viewpoint, and say so in the answer.

Ask only for what changes the plan, such as where they're staying or the
travel date for a long drive. Assume the rest and state it. A vague stop ("a
restaurant in Hayes Valley") doesn't need a question: plan around the
neighborhood's center, say so, and offer to update it when they name the
place.

## 2. Find the places

- Named places, addresses and brands: `search_and_geocode_tool`, with
  `proximity` set to the destination so "the cathedral" resolves in the right
  city.
- Kinds of places ("museums", "a lunch spot near the castle"):
  `category_search_tool` with a canonical `category` such as `museum`,
  `restaurant`, `cafe` or `lodging`, and `proximity` set to where that part of
  the day happens. Look up other categories (fuel, EV charging) with
  `category_list_tool`. `limit` is at most 25.
- "Within a 15 minute walk of the hotel": use the mapbox-reachability-analysis
  skill.

Keep each place's `mapbox_id`, name and coordinates. Pick the places before
ordering them. Don't put every search result into the trip.

Opening hours matter for some stops (a museum closed on Mondays). Check those
with `place_details_tool` and its `opening_hours`. Not every place has hours,
and the tool has a monthly quota, so check only the stops where hours can
change the plan.

## 3. Put the stops in order

Use `optimization_tool`. It takes 2 to 12 coordinates and returns the visiting
order in `waypoints[].waypoint_index`, with the travel time of each leg in
`trips[0].legs[].duration` (seconds).

- A loop that starts and ends at the hotel: put the hotel first and set
  `roundtrip: true` and `source: "first"`.
- A one-way day (hotel A to hotel B): put the start first and the end last,
  and set `roundtrip: false`, `source: "first"` and `destination: "last"`.
  The API rejects `roundtrip: false` without both.
- More than 12 stops: split them into days first (step 4), then optimize each
  day.
- A stop at a fixed time (a reservation, a tour) can't be expressed: the
  optimizer has no time windows. Optimize the stops before it and after it
  separately, and keep the fixed stop between them.

Use the optimizer whenever a day has four or more stops, counting the hotel.
Don't order them by eye or with `distance_tool`: straight-line distance
ignores rivers, hills and one-way streets. Skip it only for two or three
stops, or when the order is fixed (a drive from A to B).

## 4. Split into days

Add the leg times from step 3 and the time at each stop. Close a day when the
next stop would go over the budget, and end it where they sleep. For a city
trip with many places, group the places by area first, so that each day stays
in one part of town. `matrix_tool` gives the travel time between every pair of
places in one call, up to 25 places (10 with `mapbox/driving-traffic`).

## 5. Breaks along a long drive

For a stop every couple of hours (food, fuel, charging, a viewpoint):

1. Get the route with `directions_tool` and `geometries: "geojson"`. The line
   comes back simplified, under about 100 coordinates.
2. Work out where the breaks fall, as a fraction of the route's `duration`,
   for example every 2 hours of a 7 hour drive. Pick the coordinate of the
   line at about that fraction of its length. One `length_tool` call on the
   whole line gives the total; don't measure it segment by segment. A town on
   the route at about that point is also a good search center.
3. Search near each of those points with `category_search_tool` and
   `proximity`. Make all the searches in one turn, since they don't depend on
   each other.
4. Prefer places close to the route. `nearest_point_on_line_tool` returns a
   place's distance from the line.
5. Add the chosen stops as waypoints and route again (step 6), so the times
   include the detours. For a departure time at each stop, route each leg
   with its own `depart_at`.

## 6. Route each day

Call `directions_tool` once per day, with the stops in their final order in
`coordinates` (up to 25).

- `routing_profile`: the mode from step 1. The default is
  `mapbox/driving-traffic`, so set `mapbox/walking` for a walking day.
- Any drive that doesn't start now, including later today or tomorrow: set
  `depart_at` to the start date and time, with the local time zone offset
  (`2026-12-12T08:30-07:00`). Without it, times reflect traffic right now.
  `depart_at` works with `mapbox/driving` and `mapbox/driving-traffic`.
  `arrive_by` works only with `mapbox/driving`. `optimization_tool` and
  `matrix_tool` take no departure time, so use them for the order and take
  the final times from `directions_tool`.
- Leave `geometries` at `none`. The result still has a `mapboxRender.ref` for
  the map.
- The route has the day's total `duration` and `distance`, not the time of
  each leg. Take leg times from the optimizer (step 3), or call
  `directions_tool` per leg when each one needs a departure time.

## 7. Show it

Call `render_map_tool` once for the trip, or once per day for a long trip:

- `payload_refs`: the day's `directions_tool` ref.
- `markers`: one per stop, with `id` set to its `mapbox_id`, `name`, and
  `style: "numbered"` with `label` set to its place in the day's order. The
  hotel or home gets `style: "start"` (and `"end"` on a one-way day), with no
  `id`.
- Don't pass the search refs. They show every result, not the stops you chose.

See the mapbox-map-display skill for the details.

## Answering

- One section per day: the stops in order, the travel time between them, the
  time at each stop, and the day's total travel.
- State what you assumed: time at each stop, the daily budget, the departure
  time used for traffic.
- Opening hours and closing days only when `place_details_tool` returned
  them. If it wasn't called or failed, say they weren't checked and suggest
  checking before going. Don't fill them in from memory.
- Don't state ticket prices, reservations, closures, events or weather. The
  tools don't return them.
- Travel times are estimates. For a future date, say they're based on the
  usual traffic for that time.
- If a day goes over the budget, say so and offer to move a stop or add a day.

## Limits

| Tool                      | Limit                                               |
| ------------------------- | --------------------------------------------------- |
| `optimization_tool`       | 12 coordinates                                      |
| `directions_tool`         | 25 coordinates                                      |
| `matrix_tool`             | 25 coordinates, 10 with `mapbox/driving-traffic`    |
| `category_search_tool`    | 25 results per call                                 |
| `search_and_geocode_tool` | 10 results per call                                 |
| `place_details_tool`      | monthly quota, so only for stops where hours matter |
