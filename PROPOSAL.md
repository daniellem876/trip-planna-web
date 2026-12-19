# Trip Planner Web App — Product Proposal

## 1. Concept

A web app that turns a loose list of places a traveler wants to visit into a realistic, day-by-day itinerary.

The user enters:
- Destination
- Travel dates
- Places they're interested in visiting
- Preferences such as pace, budget, interests, wake-up time, and must-see vs. nice-to-have places

The app then builds an optimized itinerary that groups nearby places together, respects opening hours, accounts for travel time between stops, avoids overpacking each day, and leaves room for meals, rest, and spontaneity.

For group trips, premium members can create a shared trip space where the host's itinerary is visible to everyone, group members can suggest places, and shared spending can be tracked and split.

**Working name options:** Trip Planna, Waypoint, Daytripper, Itinera, Roamly

## 2. Problem

Planning a trip today means juggling:
- Saved places in Google Maps, TikTok, Instagram, and notes apps
- Spreadsheets or documents for day-by-day plans
- Separate apps for splitting expenses
- Group chats where plans and receipts get lost

Existing tools either store bookings (TripIt), act as maps with pins (Google Maps lists), or generate generic AI itineraries that ignore opening hours, geography, and how tired a real person gets. Travelers don't just need a list — they need a plan that actually works on the ground.

## 3. Target users

- **Primary:** Independent travelers, roughly 22–40, who plan their own trips and save places from social media
- **Secondary:** Friend groups, couples, bachelorette/birthday trips, and family trips where one person ("the host") does most of the planning
- **Later:** Travel creators and tour hosts who want to share or sell itineraries

## 4. Core experience

### Step 1 — Create a trip
Destination, dates, home base/hotel area, number of travelers, and trip style (relaxed, balanced, packed).

### Step 2 — Add places
Search and add attractions, restaurants, cafes, beaches, museums, nightlife, and neighborhoods. Each place can be tagged:
- Must-see / want-to-see / if-time-allows
- Preferred time of day (morning, afternoon, evening, sunset, late night)
- Estimated time needed
- Budget level
- Category (food, culture, nature, shopping, nightlife, relaxation)

Users can also paste a link (Google Maps, TikTok, Instagram, blog post) and the app extracts the place.

### Step 3 — Generate the itinerary
The app produces a day-by-day plan that:
- Clusters places by neighborhood to minimize backtracking
- Schedules around opening hours and closing days
- Estimates travel time between stops (walking, transit, driving)
- Balances each day so no day is overloaded
- Places meals near the day's activities
- Flags conflicts (e.g., a museum closed on Mondays, two sunset spots on the same day, a place too far for the available time)
- Leaves intentional free time based on the user's chosen pace

### Step 4 — Edit and refine
Drag-and-drop between days, lock a place to a specific day/time, remove or swap suggestions, regenerate a single day, and see the route on a map. The app recalculates timing automatically after every change.

### Step 5 — Use it on the trip
A clean daily view with times, addresses, directions links, reservations, notes, and offline access. Mark places as visited, skip them, or push them to another day.

## 5. Premium: group trips

Premium unlocks shared trip spaces designed around a host:

- **Host itinerary:** The host builds the master itinerary; guests see a read-only (or comment-enabled) version, so everyone knows the plan without asking in the group chat.
- **Suggestions and voting:** Guests can suggest places and vote on options; the host approves what makes the final plan.
- **Shared spending tracker:** Log expenses (dinners, taxis, tickets, Airbnb), assign who paid and who it was for, split evenly or by custom amounts, handle multiple currencies, and show who owes whom with a settle-up summary.
- **Shared documents and notes:** Booking confirmations, addresses, check-in details, and packing lists in one place.
- **Roles and permissions:** Host, co-planner, and guest access levels.
- **Notifications:** Itinerary changes, new expenses, and settle-up reminders.

## 6. Feature set by tier

### Free
- Unlimited solo trips
- Add places and generate itineraries
- Map view and day-by-day planner
- Basic editing (drag-and-drop, lock, remove)
- Share a read-only itinerary link

### Premium
- Group trips with host/guest roles
- Shared spending tracker and settle-up
- Place suggestions and voting
- Link import from TikTok/Instagram/Google Maps
- Offline access and PDF export
- AI suggestions for filling gaps ("You have a free afternoon near Shibuya — here are 3 options")
- Reservation and booking tracking
- Multi-city trips

## 7. How the itinerary engine works

The planner is a constraint-satisfaction problem, not just a chatbot prompt. Inputs include:
- Place locations and travel times between them
- Opening hours, closing days, and typical visit duration
- User priorities (must-see first), preferred times of day, and daily start/end times
- Pace setting (max places per day, buffer time between stops)
- Fixed anchors (flights, hotel check-in, reservations, events)

The engine scores possible day plans on travel efficiency, priority coverage, time-of-day fit, and day balance, then presents the best plan with explanations ("Grouped these together — they're all in the same neighborhood" / "Moved this to Thursday because it's closed Wednesdays").

AI is used where it's strongest: extracting places from links and text, suggesting additions, writing day summaries, and answering "what should we do with this free evening?" — while the scheduling itself stays deterministic and trustworthy.

## 8. Data and integrations

- **Places data:** Google Places API (or Mapbox/Foursquare) for search, hours, ratings, photos, and coordinates
- **Maps and routing:** Google Maps or Mapbox for maps, directions, and travel-time estimates
- **Link import:** Metadata extraction from shared links; place matching against the places database
- **Calendar export:** Google Calendar / Apple Calendar sync
- **Payments (later):** Settle-up links via Venmo, Cash App, or Zelle deep links rather than holding funds

## 9. Monetization

- **Premium subscription:** ~$6–9/month or ~$40–60/year, positioned around group trips and power features. One premium host can invite guests free — this makes the host the buyer and guests the growth channel.
- **Affiliate bookings (later):** Hotels, tours, and activities booked from within the itinerary.
- **Creator itineraries (later):** Travel creators sell or share curated itineraries; the platform takes a cut.

## 10. Differentiation

- **vs. Google Maps lists:** Maps shows pins; this builds an actual schedule.
- **vs. TripIt:** TripIt organizes bookings you already made; this plans what to do.
- **vs. Wanderlog:** Closest competitor — the wedge is a smarter scheduling engine (opening hours, pace, priorities) and a best-in-class group/host experience with spending built in.
- **vs. ChatGPT itineraries:** AI chat gives plausible text; this gives a map-based, editable, conflict-checked plan that updates when things change.

## 11. MVP scope

**Phase 1 — Solo planner (MVP)**
- Accounts, trip creation, place search/add
- Itinerary generation with clustering, hours, and travel times
- Day-by-day editing with drag-and-drop and map view
- Shareable read-only link

**Phase 2 — Premium group trips**
- Host/guest roles, shared itinerary view
- Suggestions and voting
- Spending tracker with splits and settle-up

**Phase 3 — Intelligence and growth**
- Link import (TikTok/Instagram/Google Maps)
- AI gap-filling suggestions
- Offline mode, PDF export, calendar sync
- Multi-city trips, affiliate bookings, creator itineraries

## 12. Success metrics

- Trips created and itineraries generated per user
- Percentage of generated itineraries that get edited vs. abandoned (a proxy for plan quality)
- Share-link opens and guest sign-ups from group trips
- Free-to-premium conversion, especially hosts creating group trips
- Retention: users who plan a second trip

## 13. Risks and open questions

- **Places data costs:** Google Places API pricing can grow quickly; caching and a secondary provider should be planned early.
- **Opening-hours accuracy:** Hours change for holidays and seasons; the app should surface uncertainty rather than present false precision.
- **Scheduling quality:** The engine is the product — if the first generated plan feels wrong, users won't trust it. Explanations and easy editing matter as much as the algorithm.
- **Group adoption:** Guests must get value without paying or doing work; the host-pays model addresses this.
- **Name and branding:** Final name, visual identity, and whether this launches as a web-first companion to the existing Trip Planna iOS concept.

## 14. Summary

Travelers don't struggle to find places — they struggle to turn a saved list into a day that actually works, and to coordinate that plan with other people. This app solves both: a trustworthy itinerary engine for solo planning, and a premium group layer with a host itinerary and shared spending. The free solo planner drives adoption; group trips drive revenue and viral growth, because every trip invites new users.

## 15. Update — Weather and galleries

> Note (2026-12-18): Danielle decided against girlie branding. The app is named **TripPlanna** with a minimalist UI and no emojis. The weather and gallery features below remain; the positioning and girlies-first framing do not.

### Positioning
This app is built for the travel girlies: the girls who plan the trip, save every TikTok, coordinate the group chat, plan outfits around locations, and care as much about how a place *feels* as where it is. The design language is soft, chic, and visual — Pinterest meets a planner — not a corporate travel dashboard. Every feature is judged by one question: does this make planning feel as fun as the trip itself?

### Weather tracking
- Live forecast for the destination across the trip dates, shown on the trip home and inside each day of the itinerary
- Per-day weather cards: temperature, rain chance, humidity, UV index, sunrise/sunset and golden hour times
- **Weather-aware planning:** the itinerary engine uses the forecast — outdoor spots (beaches, rooftops, viewpoints) get steered toward sunny days, museums/cafes/spas toward rainy ones, and the app suggests swaps when the forecast changes ("Rain Thursday — want to move the beach day to Friday?")
- Packing and outfit hints driven by the forecast ("18°C and windy at sunset — bring a layer for the rooftop")
- Severe-weather and heat/UV alerts during the trip

### Vibe boards (gallery per spot)
Every place on the itinerary gets its own Pinterest-style gallery board where the host can pin:
- Outfit inspiration for that spot ("what I'm wearing to the Amalfi beach club")
- The vibe: aesthetic photos of the location, color palette, mood references
- Photo spots and poses/angles to recreate
- Hair, makeup, and accessory ideas for the day
- Links to shop the look or items to pack

Boards work per spot and roll up into a whole-trip mood board. On premium group trips, guests can add pins and react, so the group can coordinate outfits (matching colors for photos, no clashing prints, dress-code checks for restaurants and clubs) before anyone packs. After the trip, the board becomes a before/after: inspo pins next to the actual photos taken there.

### Girlies-first details woven through the product
- Outfit planner tied to each day's itinerary and weather
- Photo-spot and golden-hour timing built into scheduling
- Aesthetic filters when discovering places (cute cafes, pretty streets, rooftop views)
- Safety notes per area and late-night transport options
- Group coordination: matching-outfit planning, birthday/bachelorette trip templates
- Shareable trip recap: itinerary, vibe board, and photos in one pretty link

### Tier placement
- Weather forecast and per-day weather cards: free
- Weather-aware itinerary swaps, outfit hints: premium
- Vibe boards per spot: free for solo trips (limited pins), unlimited + collaborative group boards on premium
