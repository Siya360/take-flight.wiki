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

## NavBar Component Test

This test does the following:

    Renders the NavBar component with mock functions for onLoginClick and onSignUpClick.
    Asserts that the "Login" and "Sign Up" buttons are present in the document.
    Simulates clicks on both buttons and asserts that the respective callback functions were called exactly once.

## LoginForm Component Test

The LoginForm component is designed to facilitate user login within a React application, encapsulating the form inputs for email and password, and managing the submission process. Here's a breakdown of its implementation, usage, and functionalities:

**Overview:**

The LoginForm component provides a user-friendly interface for entering login credentials (email and password). It includes validation, loading state management, and error handling to offer immediate feedback to the user.
Implementation Details:

    State Management: Utilizes React's useState hook to manage the state of email, password, loading indicator, and error messages.
    API Integration: Calls the loginUser function, which should be an asynchronous API call to authenticate the user.
    Form Submission: Handles the form submission process, including validation and setting the loading state.

_Props:_

    onLogin: Function to be called upon successful login. It should accept user data as its parameter.

_Usage:_

jsx

<LoginForm onLogin={handleLoginSuccess} />

Where handleLoginSuccess is a function defined in the parent component that handles the post-login logic, such as redirecting the user or updating the application state with user information.
Styling:

The component uses Material-UI's TextField, Button, and Box components for layout and styling, ensuring a consistent look and feel that aligns with the rest of the application's design system.
Error Handling:

Displays validation or API call errors directly within the form, providing immediate feedback to the user for correction. This is achieved through a combination of local state management and conditional rendering.
Performance Considerations:

    The component is optimized for user experience, featuring a loading indicator during the API call to provide feedback that the login process is underway.
    Error states are reset upon each submission attempt to ensure that users receive relevant feedback for each action.

**Security:**

    Ensures that passwords are handled securely by using the appropriate input type (type="password") to mask user input.
    It's recommended to implement further security measures at the API level, such as HTTPS for data transmission and proper sanitization to prevent injection attacks.

**Testing:**

This component can be tested using React Testing Library to ensure that it renders correctly, handles user input as expected, and fires the onLogin callback upon successful submission. Mocking the loginUser API call allows for testing the component's behaviour in various scenarios, including loading states and error handling.

**Conclusion:**

The LoginForm component is a crucial part of any authentication flow in a React application, providing a secure and user-friendly interface for logging in. Its design and implementation focus on usability, security, and integration with backend authentication services.

# SignUpForm Component Test

The SignUpForm component is designed to provide users with a straightforward and interactive interface for signing up to the application. Below is a detailed documentation of its functionality, structure, and usage:
Overview

SignUpForm is a React functional component that encapsulates the user signup process. It collects user information such as first name, last name, email, password, and optional demographic details. Upon form submission, it attempts to register the user with the provided details through an API call.
Props

The component expects the following prop:

    onSignUp: A callback function that is invoked when the signup process is successful. This function should accept a single argument, which is the user object returned from the signup API.

## State Management

The component uses React's useState hook for managing local state, including:

    User input fields (firstName, lastName, email, gender, age, password, passwordConfirmation)
    Loading state to indicate when the signup request is being processed
    An array of error messages to display validation or API request errors

## Form Validation

SignUpForm performs basic client-side validation to ensure that required fields are not empty before submitting the form. Implementers are encouraged to extend validation logic as per their requirements, such as email format validation, password strength checks, etc.

## API Interaction

Upon form submission, the component sends a signup request to the application's backend using the signUpUser utility function (assumed to be imported from ../utils/api). It handles the API response by invoking the onSignUp prop with the user data on success or updating the state with error messages on failure.
User Feedback

The component provides immediate visual feedback to the user in various scenarios, including:

    Displaying a loading indicator while the signup request is in progress
    Showing validation errors next to the respective input fields
    Informing the user of any errors returned by the signup API

## Styling

The component uses Material-UI components and the styled utility for styling. Custom styles are applied to enhance the visual appearance and user experience, ensuring consistency with the application's overall design theme.

import React from 'react';
import SignUpForm from './SignUpForm';

const handleSignUpSuccess = (user) => {
  console.log('Signup successful', user);
  // Additional logic to handle user signup success
};

const App = () => (
  <div>
    <SignUpForm onSignUp={handleSignUpSuccess} />
  </div>
);

export default App;

## Testing

It is important to write comprehensive unit and integration tests for the SignUpForm to ensure that it works properly in different scenarios. Testing libraries like Jest and React Testing Library can be used to mock API calls, simulate user interactions, and validate component behaviour.

**Conclusion**

The SignUpForm component is a crucial element of the user registration process. It has been designed to ensure ease of use, security, and a positive user experience. By following the provided documentation, developers can effectively integrate and customize the component within their React applications.

# LoginModal Component Test

## Overview

The LoginModal component is designed to provide a modal dialog that encapsulates the LoginForm component. This modal offers a focused and interruptive UI that prompts the user to log in, ensuring a seamless and integrated user experience within the application.

`Features`

    Modal Display: Utilizes Material-UI's Modal component to present a floating dialog that demands user interaction.
    Dynamic Visibility: Can be dynamically shown or hidden based on application state, typically triggered by user actions such as clicking a "Login" button.
    LoginForm Integration: Directly incorporates the LoginForm component, allowing users to enter their login credentials within the modal context.
    Customizable Styling: Implements Material-UI's styling solutions for customization and theming.

**Props**

    open: A boolean prop that controls the visibility of the modal. When true, the modal is displayed; when false, the modal is hidden.
    onClose: A callback function that is invoked when the modal requests to be closed. This can occur through interactions such as clicking the modal's backdrop or pressing the escape key.
    onLogin: A callback function passed to the LoginForm component, which is called upon successful submission of the login form.

**Usage**

import React, { useState } from 'react';
import LoginModal from './LoginModal';

function App() {
  const [isLoginModalOpen, setIsLoginModalOpen] = useState(false);

  const handleLoginModalOpen = () => setIsLoginModalOpen(true);
  const handleLoginModalClose = () => setIsLoginModalOpen(false);
  const handleLoginSuccess = (userData) => {
    console.log('User logged in:', userData);
    handleLoginModalClose();
  };

  return (
    <div>
      <button onClick={handleLoginModalOpen}>Log In</button>
      <LoginModal
        open={isLoginModalOpen}
        onClose={handleLoginModalClose}
        onLogin={handleLoginSuccess}
      />
    </div>
  );
}


**Styling**

The modal styling can be customized using the Material-UI sx prop or styled-components. The modal style is set to centre the LoginForm within the viewport, providing a backdrop for focus and interaction.
Best Practices

    Accessibility: Ensure that the modal is accessible, including managing focus for keyboard users and screen reader announcements.
    State Management: Manage the open state at a higher level in the application to control the visibility of the login modal based on user interactions or authentication state.
    Error Handling: Implement error handling within the LoginForm to provide feedback to the user for incorrect login attempts.

**Summary**

The LoginModal component is a key part of the user authentication flow, offering a modal-based interface for login actions. It integrates closely with the LoginForm to provide a seamless and accessible user experience.

# SignUpModal Component Test

**Overview**

The SignUpModal component is a responsive, user-friendly modal dialogue that encapsulates the SignUpForm component, providing a seamless and intuitive sign-up experience for users. This modal is designed to appear over the application's main content, offering a dedicated space for users to enter their sign-up information without navigating away from their current context.

**Features**

    Modal Design: Utilizes Material-UI's Modal component to present a floating dialogue that overlays the main content, focusing the user's attention on the sign-up process.
    Dynamic Styling: Implements a responsive design that adjusts the modal's position and appearance, ensuring optimal usability across various devices and screen sizes.
    Accessibility: Designed with accessibility in mind, featuring aria attributes and keyboard navigation support to enhance usability for all users.
    Integration with SignUpForm: Directly incorporates the SignUpForm component, streamlining the user input process for sign-up actions within a modal context.

**Props**

    open (bool): Controls the visibility of the modal. When true, the modal is displayed; when false, the modal is hidden.
    onClose (func): A callback function that is called when the modal is requested to be closed, either through interactions like clicking on a backdrop or pressing the ESC key.
    onSignUp (func): Callback function that is triggered when the sign-up action is initiated from within the SignUpForm component.

## Best Practices

    State Management: Manage the open state of the modal at a higher level (such as the parent component) to allow for flexible control over the modal's visibility based on various user interactions.
    Accessibility Considerations: Ensure that focus management practices are applied, especially in scenarios where the modal is opened or closed, to maintain a seamless and accessible user experience.
    Form Validation: Leverage form validation within the SignUpForm to provide immediate feedback to users about any input errors or requirements, enhancing the overall user experience.

**Conclusion**

The SignUpModal component is a crucial element in creating a user-friendly, accessible, and engaging sign-up process. By encapsulating the sign-up form within a modal dialogue, it offers a focused and distraction-free environment for users to register and join your application.

# flightActions Component Test

**Module: flightActions**

Purpose: Contains actions and action creators related to fetching flights data. It also includes a thunk for asynchronous fetching of flights.

**Actions:**

    GET_FLIGHTS_BEGIN: Dispatched when the process of fetching flights begins.
    GET_FLIGHTS_SUCCESS: Dispatched when flights have been successfully fetched. Contains the flights data as payload.
    GET_FLIGHTS_FAILURE: Dispatched when there has been an error fetching flights. Contains the error as payload.

**Action Creators:**

    getFlightsBegin(): Creates an action to indicate the start of flights fetching.
    getFlightsSuccess(flights): Creates an action to indicate the successful fetching of flights, including the flights data.
    getFlightsFailure(error): Creates an action to indicate an error occurred during flights fetching, including the error information.

**Thunk:**

    getFlights(): Function (thunk) that dispatches getFlightsBegin action, performs the API call to fetch flights and then dispatches either getFlightsSuccess or getFlightsFailure based on the API call result.

**Usage:**

These actions are used with Redux's dispatch function to manage flight-related states in the application. The getFlights thunk allows for asynchronous API calls within Redux action creators.

_javascript_

`dispatch(getFlights());`

This modular approach allows for the separation of concerns within the application, facilitating easier state management and testing.

# flightReducer Component Test

**Module:** flightReducer

**Purpose:** Manages the state related to flights in the application. It listens to dispatched flight-related actions and updates the state accordingly.

**State Shape:**

_javascript_

`{`
  `items: [], // array of flight objects`
  `loading: false, // boolean representing if the flights are currently being fetched`
  `error: null, // error object or null if there's no error`
`}`

**Handled Actions:**

    GET_FLIGHTS_BEGIN: Sets loading to true and resets error to null.
    GET_FLIGHTS_SUCCESS: Updates items with the fetched flights, sets loading to false.
    GET_FLIGHTS_FAILURE: Sets error with the encountered error and sets loading to false.

**Usage:**

This reducer is intended to be used with the Redux store to manage the application's state related to flights.


# FlightCard Component Test 

**Overview**

This unit/integration test verifies the correct rendering of the FlightCard component. The FlightCard component is responsible for displaying flight details such as airline name, departure time, arrival time, duration, and price.

**Test Environment Setup**

    Framework: Jest
    Testing Library: React Testing Library
    Router: React Router DOM

**Test File Location**

The test file is located at /client/tests/pages/FlightCard.test.js.

**Test Description**

The test suite contains one test case:

    renders correctly: Verifies that the FlightCard component renders with the correct flight details.

**Mock Data**

A mock flight object (mockFlight) is created to simulate flight data for testing purposes. This mock flight object includes properties such as id, airline, departureTime, arrivalTime, duration, and price.
Test Procedure

    Rendering FlightCard Component: The FlightCard component is rendered within a BrowserRouter to simulate the routing context.

    Assertions: The test asserts that the rendered FlightCard component contains the expected flight details. Assertions are made to ensure that:
        The airline name is displayed correctly.
        The departure and arrival times are displayed correctly.
        The duration of the flight is displayed correctly.
        The price of the flight is displayed correctly.

**Test Execution**

To execute the test suite, run the following command:

zsh

`yarn test FlightCard.test.js`

**Additional Tests**

Additional test cases can be added to cover more scenarios, such as simulating user interactions or testing additional logic within the FlightCard component.

# FlightList Page Test 

**Overview**

This unit test suite verifies the functionality of the FlightList page component. The FlightList page component is responsible for displaying a list of flights and loading more flights upon user interaction.
Test Environment Setup

    Framework: Jest
    Testing Library: React Testing Library

**Test File Location**

The test file is located at /client/tests/pages/FlightList.test.js.
Test Descriptions

**The test suite contains two test cases:**

    loads and displays flights: Verifies that the FlightList component loads and displays flights correctly.

    loads more flights on button click: Verifies that the FlightList component successfully loads more flights when the "Load More" button is clicked.

**Test Procedures**

    Rendering FlightList Component: The FlightList component is rendered using the render function provided by React Testing Library.

    Loading and Displaying Flights: In the first test case, the test waits for flights to be loaded and then asserts that the expected flight (e.g., "Flight #123") is displayed on the page.

    Simulating Button Click: In the second test case, the test simulates a click on the "Load More" button using the fireEvent.click function. This triggers the loading of more flights.

    Verifying Loaded Flights: After the button click, the test waits for more flights to be loaded and asserts that the additional flight (e.g., "Flight #456") is displayed on the page.

**Test Execution**

To execute the test suite, run the following command:

zsh

`yarn test FlightList.test.js`

**Notes**

    The tests use asynchronous operations, such as waiting for flights to load (waitFor) and waiting for user interactions (fireEvent.click). This ensures that the test accurately reflects the behavior of the FlightList component.

    Assertions are made using screen.getByText to ensure that the expected text content is present on the page.

**Additional Tests**

Additional test cases can be added to cover more scenarios, such as error handling, sorting functionality, or testing with different sets of mock data.

# Test Documentation: SortFlights Component

## Overview:

This test suite validates the behaviour of the SortFlights component. The component allows users to select a sorting option for flights and triggers a callback function (onSort) with the selected option.
Test Description:

    Test Name: calls onSort with the correct sort option
    Test Scenario: Simulates the user interaction with the SortFlights component by clicking on the sort button and selecting a sort option.
    Expected Outcome: The onSort callback function should be called with the correct sort option.

**Test Steps:**

    Render Component:
        Render the SortFlights component with a mock function (mockOnSort) passed as the onSort prop.

    Simulate User Interaction:
        Simulate the user clicking on the sort button within the SortFlights component.

    Select Sort Option:
        Simulate the user selecting a sort option (e.g., "Price Low to High") from the dropdown menu.

    Verify Callback Function Call:
        Assert that the mockOnSort function was called with the expected sort option ('PriceLowToHigh').

Test Implementation: