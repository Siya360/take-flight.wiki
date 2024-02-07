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