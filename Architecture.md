The architecture of **SayNoMore** is designed to efficiently handle user interactions, process requests, and provide real-time travel recommendations through the integration of various modules and external APIs. Below is a detailed breakdown of each module and its components.

#### Module A: Request Analyzer

**Purpose**: 
- This module is responsible for interpreting user inputs, extracting essential travel details, and verifying the accuracy and relevance of the provided information.

[Module UML](https://www.figma.com/design/QHozxzdY5be7wXE8DVMqFt/Module-A?node-id=0-3&t=mL0N0sfbBycriz8S-1)

**Components**:
- **RequestAnalyzer Class**:
  - Acts as the central coordinator for processing user requests.
  - Orchestrates the flow of data through the InformationRetrieval and RequestVerification classes.
  - Method: `analyzer_step()`
    - Initiates the process by passing the user's request through the InformationRetrieval and RequestVerification stages.
    - If data is complete and valid, returns `True` along with the processed data.
    - If data is missing or invalid, generates a follow-up query using the MoreInfoRequiredMessageGenerator and returns `False`.

- **InformationRetrieval Classes**:
  - These classes specialize in extracting specific pieces of information from user inputs:
    - `DestinationRetriever`: Extracts the destination city from the user's message.
    - `DepartureRetriever`: Extracts the departure city.
    - `ArrivalRetriever`: Extracts the arrival date.
    - `ReturnRetriever`: Extracts the return date.
    - `BudgetRetriever`: Extracts the user's budget.
  - These classes use natural language processing (NLP) techniques to interpret and extract the required details from user-provided text.

- **RequestVerification Classes**:
  - These classes validate the extracted information to ensure it is correct and meets the required criteria:
    - `DestinationVerifier`: Checks if the destination city is valid and exists.
    - `DepartureVerifier`: Validates the departure city.
    - `ArrivalVerifier`: Ensures the arrival date is valid and not in the past.
    - `ReturnVerifier`: Checks the return date for validity.
    - `BudgetVerifier`: Verifies that the budget is a reasonable, non-negative amount.
  - They ensure that user-provided data is accurate and reliable before proceeding with planning.

- **MoreInfoRequiredMessageGenerator Class**:
  - Generates follow-up messages to request additional information from the user if initial inputs are incomplete or invalid.
  - Takes into account:
    - `verification_result`: A dictionary indicating which fields passed or failed verification.
    - `field_retrieved`: A dictionary showing the current state of retrieved fields.
  - Constructs clear and contextually appropriate messages to prompt users for missing or corrected details.

**Workflow**:
1. The user provides travel details through the Telegram bot.
2. The RequestAnalyzer initiates the processing:
   - InformationRetrieval extracts details from the user's input.
   - RequestVerification validates these details.
3. If data is missing or invalid, MoreInfoRequiredMessageGenerator creates a follow-up query.
4. Once all details are valid and complete, the system proceeds to query external APIs for travel options.

---

#### Module B: API Collector

**Purpose**: 
- This module fetches real-time travel data from external APIs, providing the latest information on flight and hotel availability, prices, and options.

[Module UML](https://www.figma.com/design/we25kVyGLAwKnEqkVUK8Dq/Module-B?node-id=0-1&t=GRWQI5vS4ptNfatT-1)

**Components**:
- **AirTicketsApi Class**:
  - Interacts with flight data sources to retrieve information about available flights.
  - Methods:
    - `fetch_cheapest_tickets(date_range, origin, destination)`: Retrieves the cheapest available flights for the specified dates and routes.
    - `fetch_grouped_tickets(group_by, origin, destination)`: Returns grouped flight options based on criteria like departure date or return date.
    - `fetch_period_tickets(period, origin, destination)`: Provides flight prices over a specified period.
    - `fetch_alternative_route_tickets(origin, destination)`: Finds flight options including nearby cities to the origin or destination.
    - `fetch_popular_routes_from_city(city)`: Lists the most popular flight routes from a specified city.
    - `fetch_airline_logos()`: Retrieves logos of airlines for display.

- **HotelApi Class**:
  - Connects to hotel data sources to fetch information about available accommodations.
  - Methods:
    - `search_hotel_or_location(query)`: Searches for hotels or locations by name.
    - `fetch_hotel_prices(hotel_id, date_range)`: Retrieves hotel prices for a specified period.
    - `fetch_hotel_collections(location_id, date_range)`: Returns themed hotel collections for a location and date range.
    - `fetch_hotel_collection_types()`: Lists all available types of hotel collections.
    - `fetch_room_types(hotel_id)`: Provides details about room types in a hotel.
    - `fetch_hotel_types()`: Lists various types of hotels.
    - `fetch_hotel_photos(hotel_id)`: Retrieves photos of a specified hotel.
    - `fetch_city_photos(city)`: Retrieves photos of a specified city.

**Functionality**:
- Queries external APIs to obtain flight and hotel options based on user-provided criteria.
- Aggregates and formats data to present the best travel options.
- Handles various types of requests to offer comprehensive travel planning services.

**Integration**:
- The collected data is used to provide tailored travel recommendations to the user.
- Data from these APIs is formatted and presented through the Telegram bot interface.

---

#### Module C: Telegram Bot Interface

**Purpose**: 
- This module serves as the user interface, enabling interactions between users and the **SayNoMore** system through the Telegram Bot API.

**Components**:
- **Telegram Bot**:
  - Acts as the primary interaction point for users.
  - Receives user inputs, processes commands, and delivers responses from the system.
  - Handles conversational context to maintain a smooth and continuous user experience.

- **Conversation Handler**:
  - Manages the flow of dialogue, guiding users through the travel planning process.
  - Collects necessary travel details and manages user inputs.
  - Maintains user session states to ensure continuity across interactions.

**Functionality**:
- Sends welcome messages and instructions to users, guiding them through the process of providing travel details.
- Interfaces with Module A to process user inputs and validate data.
- Relays travel recommendations and options from Module B based on the user's inputs.
- Maintains conversational flow and context, allowing users to start, pause, and resume planning without losing progress.

**Future Expansion**:
- **Web and Mobile Platforms**:
  - Plans to develop a responsive web interface and native mobile applications to provide richer and more versatile user experiences.
  - Web and mobile platforms will include advanced features such as graphical travel route visualization, interactive maps, and detailed itinerary management.
  - Ensures a unified and seamless experience across Telegram, web, and mobile platforms.

---

### Diagram Representation

For a visual overview of the **SayNoMore** architecture, please refer to the [UML Diagram](https://github.com/IU-Capstone-Project-2024/SayNoMore/assets/118848075/82943cc3-ff0e-421b-841e-9f5310e0957d) which outlines the interaction between these modules and components.

---

This detailed architecture overview provides a comprehensive understanding of how **SayNoMore** operates and integrates various components to deliver an efficient and personalized travel planning experience.