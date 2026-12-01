# -ARIN121-Assignment3-TravelPlanner
Repository for Assignment 3, which is a travel planner. 

# AI Travel Planning Assistant (`ARIN121-Assignment3-TravelPlanner`)

An AI-based travel planning assistant built with structured system instructions in Google AI Studio Playground. The assistant guides travellers through personalized trip planning, destination comparison, day-by-day itinerary generation, and cost-saving transit optimization while staying strictly focused on travel-related requests.

## What This Travel Planner Can Do

* **Activity Menu & Branching:** Presents a clear menu when a user starts with a general travel request, accepts a menu number, activity name, or natural-language request, and allows seamless mid-conversation switching while carrying forward established trip details.
* **Plan a Trip & Build Calendar Itinerary:** Collects required trip details (destination, departure origin, duration) and a traveller profile (age/life phase, group dynamic, travel intentions, pace, dietary/mobility preferences) to generate a chronological, day-by-day **Calendar View** Markdown table with morning, afternoon, and evening blocks plus pacing notes.
* **Compare & Choose Between Destinations *(New Multi-Turn Activity)*:** Helps undecided travellers weigh candidate destinations against their top priorities (such as budget, transit ease, pace, or trip length), probes remaining concerns or constraints across turns, and refines its recommendation until a final choice is made.
* **Variable Transportation Hub Suggestions:** After presenting a preliminary itinerary, analyzes nearby regional airports or alternative transit routes that could lower overall travel costs and highlights potential savings.
* **Domain Boundaries & Disambiguation:** Politely declines non-travel requests and redirects back to trip planning, asks for clarification when a destination name is ambiguous (e.g., Kingston, ON vs. Kingston, Jamaica), and brainstorms destination ideas when a user has none in mind.

## How to Select and Use These Features

1. **Starting the Conversation (Menu Selection):**
   * Send a general greeting or open-ended request (e.g., *"Hi, I am trying to travel"*) to view the two-option menu:
     1. **Plan a Trip & Build Calendar Itinerary**
     2. **Compare & Choose Between Destinations**
   * Select an option by typing its **number** (`1` or `2`), its **activity name**, or a **clear request in your own words** (or start directly with a specific request to skip the menu).
2. **Using *Compare & Choose Between Destinations*:**
   * Share the destinations you are considering and what matters most to you (e.g., student budget, departure city, trip length, or preferred vibe).
   * Answer the assistant's follow-up questions about missing details or remaining concerns so it can refine the comparison and recommend the best fit.
   * Once you decide on a destination, you can transition directly into building your day-by-day itinerary with all your details preserved.
3. **Using *Plan a Trip & Build Calendar Itinerary*:**
   * Provide your destination, origin, trip duration, traveller profile, pace, and preferences when prompted.
   * Review your structured day-by-day Calendar View schedule and respond if you would like to incorporate suggested alternative transit hubs or modify any activities.
4. **Switching Activities Mid-Conversation:**
   * At any point during an active flow, ask in your own words to switch to the other activity (e.g., *"Actually, let's switch to building a day-by-day calendar itinerary instead"*). The assistant will switch immediately and retain all relevant details you already shared.

## Repository Structure

* `system-prompt.md` — Complete system instructions for the travel planner (with the original Assignment 2 prompt preserved in the commit history on `main`).
* `README.md` — Overview of capabilities and instructions for selecting and using the planner's features.
