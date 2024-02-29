### API Type:
**REST API:** It's widely used, and it’s simpler to implement and understand for demonstration purposes. Use GraphQL if you intend to demonstrate more complex data querying capabilities.

### API Management Tool:
**Postman:** For designing, testing, documenting, and sharing APIs.

### API Design and Development:
**Swagger/OpenAPI:** For designing the API and generating documentation that can be used in Postman or Swagger UI.

### Flight Data API:
**Skyscanner, OpenSky Network or Aviationstack:** Free tiers available for flight data. Ensure you review their API rate limits and data offerings.

### Microservices APIs:
**PostgreSQL:** Robust, open-source SQL database for the User and Booking services.
**MongoDB:** NoSQL database for the Flight Information service to handle dynamic flight data.

### For the TakeFlight demo app, here is a summary of the interaction and workflow between the flight components:

1.    **FlightCard.js:** This component represents a single flight item in a list. It likely includes a brief summary of flight details such as the airline, departure and arrival times, and price. This component would be used within FlightList.js to display each flight returned from a search query.
**Interaction:** Clicking on a FlightCard might trigger navigation to the FlightDetails.js page to view more detailed information about the flight.
**API:** FlightCard.js could trigger GET requests to fetch detailed information for individual flights when selected.

2.    **FlightDetails.js:** This page provides detailed information about a specific flight. It would display comprehensive details such as the flight schedule, aircraft type, layover details, and booking options.
Workflow: The page could be accessed by routing from a FlightCard component, carrying the specific flight ID as a parameter to fetch data from the backend.
**API:** The component would make a GET request to an API endpoint passing the flight ID to retrieve detailed information about a flight.

3.    **FlightList.js:** Acts as a container for multiple FlightCard components. It is responsible for fetching and displaying a list of available flights based on user search criteria.
Workflow: On initial render or after a search, it would fetch data from the API and pass it down to FlightCard components.
Workflow: On initial render or after a search, it would fetch data from the API and pass it down to FlightCard components.
API: FlightList.js would make GET requests to retrieve a list of flights and handle sorting through SortFlights.js.

4.    **NewFlight.js:** This component likely contains a form that allows airline administrators or users to enter details for a new flight offering which can then be submitted to the backend.
Interaction: Upon submission, it would interact with the backend API to post new flight information.
API: It would make POST requests to the API to create a new flight entry.

5.   ** SortFlights.js:** This component is used within FlightList.js and allows users to sort the list of flights based on certain criteria such as price or duration.
Interaction: User selections from SortFlights.js would trigger FlightList.js to re-render the list of FlightCard components in the specified order.
Workflow: It might use a callback function passed from FlightList.js to sort the data without making additional API calls, relying on the frontend to reorganize the displayed list.

### API Interaction Workflow:

**Fetching Data:** _FlightList.js_ fetches the initial list of flights. _FlightDetails.js_ fetches detailed data for a specific flight.
**Creating Data:** _NewFlight.js_ sends data to the backend to create a new flight entry.
**Sorting Data:** _SortFlights.js_ allows _FlightList.js_ to sort existing data without additional API calls.
**Displaying Data:** _FlightCard.js_ displays the data in a summarized form within FlightList.js, and FlightDetails.js provides a detailed view.

The above components work together to create a user flow from searching and listing flights to viewing details and adding new flight options. The components are modular, each handling its own, each handling its logic and state, and when combined, they form the complete user interface of the **TakeFlight** booking application.
**API:** _FlightList.js_ would make GET requests to retrieve a list of flights and handle sorting through _SortFlights.js._

**Workflow:** It might use a callback function passed from FlightList.js to sort the data without making additional API calls, relying on the front end to reorganize the displayed list.

# Core Flight Search Functionalities

`Flight Search Creation (/search/create):`

Initiates a new flight search request on the Skyscanner platform.
Takes a JSON payload containing the user's search criteria (destination, travel dates, etc.).
Returns a status code and potentially a session token or other identifier from Skyscanner.

`Flight Search Polling (/search/poll/<session_token>):`

Checks the status of a previously initiated flight search using a session token.
Retrieves flight results from Skyscanner if the search is complete.

## Error Handling

### Bad Request Handling (400):
Catches invalid user input, such as missing data in the search payload. Returns a descriptive error message.

### Skyscanner API Error Handling:
Handles various error scenarios that might occur during communication with the Skyscanner API, including:
Authentication failures (401)
Access restrictions (403)
Resource not found (404)
Rate limits exceeded (429)
Server-side errors on Skyscanner's end (500, 502, 503)

### Rate Limit Handling (429):
Specifically intercepts rate-limiting errors from Skyscanner. Provides an informative message to the user, potentially suggesting to contact their account manager.

### Supporting Features

**Circuit Breaker:** Protects the API from cascading failures when Skyscanner's service might be temporarily unavailable.
**Retries:** Automatically retries failed requests to Skyscanner within limits, improving resilience.
**Logging:** Records important events, errors, and requests for debugging and analysis.

### Inferred Capabilities

**API Key Handling:** The code loads your Skyscanner API key from environment variables (the SKYSCANNER_API_KEY variable, obtained using os.getenv()) . This is a common security practice to avoid hardcoding sensitive keys directly into your codebase.
**Payload Validation**: The code defines the validation of the flight search payload to ensure it meets Skyscanner's requirements.




