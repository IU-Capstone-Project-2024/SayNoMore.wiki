### Workflow Page

#### 1. User Request

The user initiates a conversation with the **SayNoMore** Telegram bot, providing their travel preferences and details.

**Example:**
**User:** “Planning a trip to Khabarovsk in three weeks.”

#### 2. Request Processing

The system processes the user’s input to extract relevant information. Key details to gather include:
- **Destination City**: Where the user plans to travel.
- **Departure City**: Where the user will start their journey.
- **Travel Start Date**: When the user plans to depart.
- **Travel End Date**: When the user plans to return.
- **Available Budget**: The user's budget for the trip.

From the given example, we extracted:
- **Destination City:** Khabarovsk
- **Departure City:** None
- **Start Date:** June 12, 2024
- **End Date:** None
- **Available Budget:** None (budget estimation can be optional)

Each piece of extracted information is then validated:
- **Destination Verification**: Confirm if the destination city exists.
- **Date Verification**: Check if the dates are valid and not in the past.
- **Budget Verification**: Ensure the budget is realistic and non-negative.

For missing details, the system generates a follow-up query to gather more information.

**Example Follow-Up:**
**Bot:** “Great! Where are you flying from? When are you planning to return? Do you have an estimated budget?”
**User:** “4 weeks, from Saint Petersburg, not sure.”

With this additional input, the extracted details now include:
- **Departure City:** Saint Petersburg
- **Start Date:** June 12, 2024
- **End Date:** June 19, 2024
- **Available Budget:** None (still optional)

The data is re-validated to ensure all details are accurate and relevant.

#### 3. Responding to the User

The validated details are used to query the Aviasales API for:
- **Flight Tickets**: Retrieve available flight options.
- **Hotels**: Find suitable accommodations.

Possible scenarios to handle:
- **Unavailable Flights**:
  - Suggest alternative dates or modes of transportation.
- **Hotels Not Found**:
  - Recommend nearby cities or alternative accommodations like guest houses or apartments.

Potential challenges:
- **No data in Aviasales cache**: Consider using other data sources.
- **No airport in the destination city**: Suggest the nearest city with an airport.
- **Other issues**: Analyze and plan solutions for various potential problems.

Assuming successful data retrieval, the response is formatted for the user:
- **Flight Options**: Apply filters such as the cheapest ticket. Use the user-provided budget if available to tailor suggestions.
- **Attractions and Recommendations**: Offer to provide additional information about local attractions in a follow-up message.

---

This updated Workflow page outlines how **SayNoMore** processes user requests, validates information, and provides tailored travel recommendations.