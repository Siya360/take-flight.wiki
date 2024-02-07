## NewFlight Component Test

    Purpose: This test focuses on the NewFlight component, specifically testing the user interaction with the form where users input their flight search criteria (departure and destination) and submit the form.

    Type:
        Unit Test Elements: It starts as a unit test when you simulate individual user actions like entering departure and destination information.
        Integration Test Elements: It transitions into an integration test when it simulates the form submission. This is because the form submission likely triggers a sequence of actions—such as API calls (even though simulated), state updates, and possibly navigation or UI updates—demonstrating how different parts of the application work together in response to user input.

## FlightList Component Test

    Purpose: These tests examine the FlightList component's ability to load and display flights and react to user interactions like clicking the "Load More" button to fetch additional flights.

    Type:
        Unit Test Elements: The initial loading of flights can be seen as a unit test, focusing on the component's ability to fetch and render initial data.
        Integration Test Elements: When testing the "Load More" button, it becomes an integration test. This test checks the interaction between the FlightList component and the API or state management system to fetch additional flights and update the UI accordingly.

## How They Work:

    Rendering Components: Both sets of tests begin by rendering the components in a virtual DOM using render() from the React Testing Library. This setup provides a realistic environment for testing user interactions and component behaviour.

    Simulating User Actions: They use fireEvent or user-event libraries to simulate user actions like clicking buttons or entering text into form fields. This allows you to test the components' responses to these actions, such as API calls, state updates, or navigation.

    Asserting Expectations: The tests use expect() assertions to check if the components behave as expected after simulated user actions. For example, they check if the correct flights are displayed, if additional flights appear after clicking "Load More," or if the UI shows a loading state appropriately.

    Waiting for Asynchronous Updates: They utilize waitFor() to handle asynchronous operations, such as fetching data. This ensures that assertions are made after the component has responded to user actions and completed any required updates.

## Summary:

These tests combine elements of both unit and integration testing. They verify individual functionalities (unit tests) and how they integrate and work together within the components (integration tests), ensuring that user interactions lead to the correct outcomes in the UI. This dual approach is particularly effective for frontend components, where user interaction often involves integrated behaviours spanning multiple functionalities.

## App.js Component Test

The App.test.js file is designed to test the main App component of the TakeFlight demo application, ensuring that routing and modal functionality work as expected. Below is a breakdown of each test and how it functions:

The following tests are conducted to verify that the TakeFlight demo application's routing is working as intended and that the modal functionalities for login and sign-up are fully operational. These tests are a combination of unit testing, which involves testing individual components in isolation, and integration testing, which involves testing the integration of multiple components such as routing and modal states. This methodology allows us to thoroughly test the core functionalities of the application by ensuring both component isolation and cooperative behaviour.

## Test 1: Renders NewFlight as the Default Route

    Objective: This test ensures that when the application is accessed with the root path ("/"), it correctly displays the NewFlight component.
    Method: The App component is rendered within a MemoryRouter with an initial entry of the root path. The MemoryRouter is used to simulate the routing context for the test environment.
    Verification: The test checks if the text specific to the NewFlight component is present in the document, confirming that the component is rendered as expected for the root path.

## Test 2: Navigates to FlightList When Flights Route is Accessed

    Objective: To verify that navigating to "/flights" correctly displays the FlightList component.
    Method: Similar to the first test, but with an initial entry point to "/flights". This simulates a user navigating to the flight listing page.
    Verification: Checks for the presence of text indicating that flights are loading, which is part of the FlightList component's UI. This confirms that the correct component is rendered for the "/flights" route.

## Test 3: Navigates to FlightDetails for a Specific Flight

    Objective: Ensures that the application correctly displays flight details when a specific flight detail route is accessed.
    Method: The test renders the App component within a MemoryRouter, this time with an initial entry pointing to a specific flight detail page (e.g., "/flight-details/123").
    Verification: Looks for the presence of a "Flight Details" text, which is assumed to be part of the FlightDetails component, confirming that this component is rendered when accessing a specific flight's details.

## Test 4: Renders LoginModal When Login Button is Clicked

    Objective: To confirm that the login modal opens when the login button is clicked.
    Method: After rendering the App component, this test simulates a user click on the "Log In" button.
    Verification: Utilizes await screen.findByRole('dialogue') to asynchronously find the login dialog modal and then checks if it contains the expected text, confirming that the LoginModal is displayed upon clicking the login button.

## Test 5: Renders SignUpModal When Sign Up Button is Clicked

    Objective: Similar to the previous test but for verifying the sign-up modal's functionality.
    Method: It clicks the "Sign Up" button and waits for the sign-up modal to appear.
    Verification: Confirms that the SignUpModal contains the appropriate text, indicating that it is correctly rendered when the sign-up button is clicked.
