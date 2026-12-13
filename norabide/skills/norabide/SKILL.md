---
name: norabide
description: Plan and keep trips in Norabide, the person's travel app, through its MCP tools. Use whenever the person talks about a trip, travelling somewhere, where to stay or what to do in a place, their tickets or flights, a packing list, trip expenses or who owes whom, places to save on their map, or their dive logbook, even if they don't say "Norabide".
---

# Norabide

Norabide is the person's own travel app. Its tools (the Norabide connector) act as them: what you create is theirs, shows up at once in the app and on their phone, and the people they share a trip with see it too. Documents and passports are never available.

If the Norabide tools aren't there, tell the person to connect the plugin's connector (Customize → Plugins → Norabide → Connectors) and sign in.

## How Norabide is shaped

- A **trip** has a name, optional dates and **stops** in order. A stop is a country, or a zone of it (an island, region, city or area: Bali, then Lombok).
- **Stays** (bookings) and **activities** (visits, dives, tours, food, classes, events) hang off a stop. An activity can have a day and times, or no date ("want to do").
- **Places** live on a shared map, each with a category. Add a place once, then point stays and activities at it with `placeId`.
- **Things to do** are a destination's highlights. Written for a trip, they start as drafts the person sees as ideas on its stops.
- Dates are calendar days (YYYY-MM-DD). Ticket times are local, as printed (YYYY-MM-DDTHH:MM). Prices are numbers with their currency.

## Planning a trip from scratch

1. **Ask only what you can't guess**: where, roughly when and for how long, who's going, and the style (budget, diving, slow or busy). Then work; don't stop for confirmation at every step.
2. **Read before writing**: `get_destination` for each country (its zones, places and things to do already there) and `find_destinations` for zones. Use what exists before adding anything.
3. **Places**: `add_places` with the real names of the hotels, restaurants, beaches and sights you'll use, so they land on the map at their right spot. A duplicate is refused, which is fine: use the one that exists.
4. **Things to do**: `save_things_to_do` with the trip's `tripId` and an `externalRef` on each, so sending the batch again never doubles them. `publish_things_to_do` only when the person asks.
5. **The trip**: `save_trip` with its stops in order and their dates, so the nights add up with no gaps or overlaps.
6. **Stays and activities**: `save_stay` for each night's bed (check-in and check-out) and `save_activity` for what the person picked, with `thingToDoId` when it comes from a thing to do. Leave the rest as ideas.
7. **Finish with a short summary**: the route by day, where they sleep each night, what's booked and what isn't, and a link to the trip if the tools gave one.

save_* tools create when called without an id and change only the fields given when called with one; `null` clears a field. Use `get_trip` to see what's there before changing a trip someone else may have edited.

## Other things the person may ask

- **Tickets**: `save_ticket` (or `scan_ticket` with the file) and `lookup_flight` for live status. Scans and flight lookups count against small monthly caps, so don't repeat them.
- **Expenses**: `save_expense` on the trip. Paid by the person and split equally between everyone on the trip unless they say otherwise. One taken from somewhere else (a bank movement) gets an `externalRef`, so it's never added twice; the reply says `duplicate: true` when it already was.
- **Luggage**: `list_gear` (their gear and the Recommended picks) and `create_packing_list` / `add_to_packing_list` for a trip's list.
- **Diving** (only for people who have it on): the logbook, dive sites, a wishlist and dive gear.
- **Deleting** goes through `delete`. Confirm with the person first, by name, and never delete in bulk without them seeing the list.

## Style

The app is in English; write names and notes in English unless the person wants otherwise, and talk to the person in their own language. Use real places that exist, with their usual names. Don't invent booking references, prices or phone numbers: leave a field empty rather than guess.
