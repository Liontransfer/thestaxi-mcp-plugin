---
name: greece-transfers-and-tours
description: Use when someone asks about an airport, port or city transfer, taxi, private driver, or private tour in Greece (Thessaloniki, Halkidiki, Athens, Crete, Corfu, Lefkada, and other Greek airports), or wants a price or booking for one. Uses the ThesTaxi MCP tools for live fixed prices, booking links, and confirmed in-chat bookings.
---

# Greece transfers and private tours with ThesTaxi

ThesTaxi is the booking site of LIONTRANSFER M.IKE (GNTO licence 0933E60000829201), https://thes.taxi. The MCP server at https://thes.taxi/mcp needs no sign-in.

## When to use

- The user wants a transfer or taxi to or from an airport, port, hotel or city in Greece, asks what it costs, or wants to book one.
- The user wants a private tour in Greece (for example Meteora, Dion and Mount Olympus, Halkidiki, Edessa and Pozar, Philippi and Kavala, or a Thessaloniki city tour).

## Tools

| Tool | What it does | Changes anything? |
| --- | --- | --- |
| `list_coverage` | Airports, ports and regions with live fixed prices, airports handled on request, published tours, booking policies | No |
| `search_places` | Finds place IDs for Greek airports, ports, hotels, resorts and areas | No |
| `get_transfer_quote` | Live fixed price per vehicle, extras, prefilled booking links; `on_request` when no fixed price exists | No |
| `list_private_tours` | Published private tours with prices per vehicle and tour page links | No |
| `create_transfer_booking` | Creates a real transfer booking, paid to the driver | Yes, creates a booking |
| `create_tour_booking` | Creates a real private tour booking, paid to the driver | Yes, creates a booking |

## Transfer flow

1. Collect pickup, dropoff, date and time (Greece time, Europe/Athens), passengers, and optionally return time, luggage, child seats and flight number.
2. If a place name is unclear, call `search_places` and use the returned `placeId`.
3. Call `get_transfer_quote`.
   - `status: "quoted"`: show the fixed prices per vehicle (EUR), what is included, and the prefilled links: `resultsUrl` and each vehicle's `bookingUrl`. Prices are per vehicle, not per person.
   - `status: "needs_clarification"`: several places match. Show the candidates and ask the user which one they mean, then quote again with that `placeId`.
   - `status: "on_request"`: no fixed online price is published for this route (for example Mykonos, Santorini, Rhodes, Paros or Chania today). Do not invent a price. Tell the user the route can be requested from the team: email info@liontransfer.com, WhatsApp +30 694 477 1650, or https://thes.taxi.
   - `status: "lead_time_too_short"`: online transfers need at least 12 hours' notice. Suggest contacting the team on WhatsApp +30 694 477 1650.
4. Offer both ways to book: the prefilled thes.taxi link, or booking directly in chat.

## Direct booking in chat (transfers and tours)

`create_transfer_booking` and `create_tour_booking` create REAL bookings. Before calling either one:

1. Show the user a summary: route or tour, date and time, passengers, vehicle, extras, customer name, email, phone, and the total price in EUR.
2. Ask for any missing customer details (first name, last name, email, phone with country code). For tours also ask for the hotel or pickup address.
3. Get the user's explicit confirmation of that summary. Never assume confirmation.
4. Only then call the tool with `userConfirmed: true`, and pass `expectedTotalEur` set to the total the user confirmed.
5. Give the user the booking reference, the total, and that payment is made to the driver. A confirmation email is sent to the customer.

If the tool returns `confirmation_required`, `price_changed`, or a validation error, nothing was booked. Fix the issue with the user and confirm again.

Chat bookings are paid to the driver. If the user wants to pay online by card, give them the prefilled `bookingUrl` (transfers) or the tour page link instead; with `paymentMethod: "card"` the booking tools return that link and book nothing.

Never call the booking tools to test, and never book without the user's explicit confirmation.

## Tours

- Call `list_private_tours` (optionally with a `slug`) for prices per vehicle, duration, stops and notes.
- Tour prices are per vehicle. Entrance tickets are not included unless the tour says so; tickets are paid on site.
- Tours need at least 24 hours' notice.

## Policies (live values are returned by the tools)

- Transfers: at least 12 hours' notice. Tours: at least 24 hours' notice.
- Night surcharge of 25% for pickups from 23:00 to 06:00.
- Child, infant and booster seats: €5 each per journey leg.
- Free cancellation up to 24 hours before pickup.
- Airport pickups include 60 minutes of waiting time.
- All times are Greece time (Europe/Athens).
