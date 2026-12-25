# ThesTaxi – Airport transfers & private tours in Greece

MCP plugin for [ThesTaxi](https://thes.taxi), the booking site of **LIONTRANSFER M.IKE** (GNTO licence 0933E60000829201).

It lets an AI assistant:

- get **live fixed prices** for private airport, port and city transfers in Greece,
- list **private tours** with prices per vehicle,
- give the user **prefilled booking links** on https://thes.taxi,
- **book a transfer or private tour directly in chat** (paid to the driver), only after the user explicitly confirms.

No sign-in or API key is needed.

## MCP server

| | |
| --- | --- |
| URL | `https://thes.taxi/mcp` |
| Transport | Streamable HTTP (JSON-RPC 2.0 over POST) |
| Protocol versions | 2025-06-18, 2025-03-26, 2024-11-05 |
| Authentication | None |

`GET https://thes.taxi/mcp` returns a short JSON description of the server. `https://thes.taxi/api/mcp` serves the same endpoint.

## Tools

| Tool | Read-only | Description |
| --- | --- | --- |
| `list_coverage` | yes | Airports, ports and regions with live fixed prices, Greek airports handled on request, published private tours, and booking policies. |
| `search_places` | yes | Search Greek airports, ports, hotels, resorts and areas; returns place IDs. |
| `get_transfer_quote` | yes | Live fixed prices per vehicle for a route, with night/season surcharges, child-seat extras, and prefilled links to the results page and each vehicle's checkout. Returns `on_request` with contact details when no fixed price is published. |
| `list_private_tours` | yes | Published private tours with duration, stops, notes, departure options and price per vehicle. |
| `create_transfer_booking` | no | Creates a real transfer booking, paid to the driver. Requires `userConfirmed: true`. |
| `create_tour_booking` | no | Creates a real private tour booking, paid to the driver. Requires `userConfirmed: true`. |

The booking tools are marked as not read-only, not destructive and not idempotent. They refuse to book unless `userConfirmed` is `true`, and they check `expectedTotalEur` against the live price when it is given.

## Coverage

Coverage is read live from thes.taxi pricing, so a Greek airport appears with live prices automatically once its prices are added.

Live fixed prices today include:

- **Airports:** Thessaloniki (SKG), Athens (ATH), Heraklion (HER), Corfu (CFU), Preveza/Lefkada (PVK), Kalamata (KLX), Volos (VOL), Kavala (KVA)
- **Ports:** Thessaloniki, Piraeus, Rafina, Lavrio, Heraklion, Volos, Kavala
- **Regions:** Thessaloniki and Halkidiki, Athens, Crete (Heraklion), Corfu, Lefkada/Preveza/Parga, Kalamata/Mani, Volos/Pelion, Kavala/Keramoti

Other Greek airports and regions, such as Mykonos, Santorini, Rhodes, Paros and Chania, return `status: "on_request"` with contact details instead of an error:

- Email: info@liontransfer.com
- WhatsApp: +30 694 477 1650
- Web: https://thes.taxi

Private tours currently depart from Thessaloniki.

## Booking policies

- Transfers: book at least 12 hours before pickup. Tours: at least 24 hours.
- Night surcharge 25% for pickups between 23:00 and 06:00.
- Child, infant and booster seats €5 each per journey leg.
- Free cancellation up to 24 hours before pickup.
- 60 minutes free waiting time for airport pickups.
- All times are Greece time (Europe/Athens).

## Direct booking

- Chat bookings are created with payment to the driver and are confirmed immediately. The customer receives a confirmation email.
- Online card payment is completed on thes.taxi through the prefilled booking link. The plugin never handles card details.
- Safeguards: strict input checks (dates, passengers, seats, email, phone, vehicle), `userConfirmed: true` required, optional price check, duplicate protection for identical repeat requests, and per-IP rate limits.

## Example prompts

- "How much is a transfer from Thessaloniki Airport to Sani Resort on 15 July at 14:30 for 5 people?"
- "Book me a minivan from Athens Airport to Hotel Grande Bretagne tomorrow at 10:00, flight A3 123."
- "What private tours do you have from Thessaloniki, and how much is Meteora for 4 people?"
- "Transfer from Mykonos Airport to Mykonos Town on 20 August at 13:00 for 2."

## Privacy

Bookings send the customer's name, email and phone to ThesTaxi to fulfil the booking and send the confirmation. See the privacy policy: https://thes.taxi/en/privacy.

## License

MIT. See [LICENSE](LICENSE).
