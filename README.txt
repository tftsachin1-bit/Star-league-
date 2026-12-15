Star League (organized by Beast Games) - go live

1. Upload index.html AND admin.html to Vercel / Netlify (same folder). Open the hosted link, not a chat preview.
   The badge on the home page should say "Live".
2. Admin: log in from the normal Login button with the admin number. The admin panel opens by itself.
   Tabs: Overview, Payments, Rooms, Daily, Bracket, Board.
3. Knockout bracket (admin > Bracket): pick a tournament, press Generate bracket (uses PAID teams only,
   random pairs, byes added automatically), then tap the winner of each match. Players see their opponent,
   Room ID and password under My bookings.

database/ = the base setup SQL only. The live Supabase project (named "Clutch Arena") already has it, plus the admin,
daily-tournament and bracket functions added later (those are not in these files). Do NOT run these files
again on that project.

Prize payout flow
- At booking, each player gives a UPI ID (only for paying prize money; other players never see it).
- In a match, each side sees the opponent's captain name and game UID, plus the match Room ID/password.
- After the match, players email the result screenshot to malikkkkkkk20@gmail.com.
- Admin > Bracket: tap the winner of each match. For the final, the panel shows the champion's UPI ID and prize,
  with a "Pay in UPI app" button.

Daily leaderboard update (admin > Board)
- Once a day after the matches: pick the game and format, enter each player/team result (matches, placement points, kills)
  and press "Save today's results". The numbers are ADDED to the running totals and show on the site's Leaderboard page
  with an "Updated ..." time. A red ! on the Board tab means it has not been updated today.
- You can also edit or delete a row, or clear a whole board (use this once to remove the sample names).
Solo tournaments now show a Prize pool of Rs 250 where it was 0 (Kill Hunt payouts are still Rs 12 per kill).

Opponent pairing (no room needed)
- The moment a player books a slot, they are paired with the next waiting player of the SAME tournament
  (1st with 2nd, 3rd with 4th ...). It does not wait for payment or admin approval.
- Solo: each player sees the other's team, captain name and UID in My bookings.
  Duo and Squad: the opponent team's captain UID and all teammate UIDs are shown. Phone numbers are never shown.
- A player with no opponent yet sees "Waiting for an opponent". My bookings refreshes by itself every minute.
- If a booking is refunded or its UID is marked wrong, that pair is released and the partner is re-paired automatically.
- Kill Hunt tournaments and tournaments that have a knockout bracket are not paired this way.

Organizer and payments
- The site shows "Organized by Beast Games" (header, home page, contact, footer). UPI payee name is Beast Games.
- UPI ID for entry fees: set in index.html as UPI_ID (currently beastgames@ybl). Test with a Rs 1 payment after going live.

Games: the site now has BGMI, Free Fire and PUBG Mobile tiles. Tournaments come from the daily templates
(admin > Daily). Note: the site still logs people in with the internal address number@clutcharena.in -
do not change it, or existing accounts will stop working. The Supabase project is named "Clutch Arena" (the old site name) - that is fine, visitors never see it.

Result button and Pairs (admin)
- My bookings: every matched player has a "Send your result" button. It opens an email to the organizer's Gmail with the
  tournament, both team names and the opponent UID filled in; the player attaches the result screenshot and sends it.
- Admin > Pairs: shows every pair (both teams, captain, UID, teammate UIDs, payment and UID status, call / WhatsApp / copy)
  and the players still waiting for an opponent.
- Two pairing rules run together in the database: (1) the moment a slot is booked, the player is paired with the next
  waiting player of the same tournament; (2) after payment, a player who is still alone can be matched with another
  paid waiting player of the same game and format.

Name and logo: the site is called Star League (header, tab title, footer, result email subject, admin panel).
The logo is embedded inside index.html and admin.html (also used as the browser tab icon), so no extra image files are needed.

NEW: Aurora Royale theme + UPI Flip
- Theme: a new override block (<style id="sl-theme">) sits after the old styles in index.html and admin.html.
- UPI Flip: index.html has UPI_POOL / UPI_MODE / UPI_FLIP_MIN. Add 2+ of your OWN UPI IDs. Each payment note carries a tag U1, U2...
- upi-tool.html: standalone UPI QR generator + flip config maker (not needed on the live site).
