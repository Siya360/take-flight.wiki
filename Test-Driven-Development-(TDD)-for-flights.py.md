# TDD Principles

**Write a Test First:** Before you write any implementation code in flights.py, you would first define a test case in test_flights.py that describes a desired behavior of a function. This test will initially fail.

**Write Implementation Code:**  Now, you write the minimal amount of code in flights.py to make the test pass.

**Refactor (Optional):**  If necessary, you can refactor your code to improve its design and readability, ensuring that your tests still pass.

## Documentation with TDD

The primary form of documentation in TDD is the test cases themselves.  Here's how your workflow and documentation would evolve:

### Initial Stage:

**Feature/Function List:** Start with a list of the features or functions you want to implement within `flights.py' (e.g., flight search creation, polling, error handling)
**Empty Test File:** Create an empty test_flights.py file.
Iterative Development

**Pick a Feature/Function:** Select a feature to implement.

**Write Failing Test(s):**  In test_flights.py, write test case(s) based on the expected input, output, and behaviour of the function you're about to implement.  Example:

`def test_generate_request_id_uniqueness(self):`
    `id1 = generate_request_id()`
    `id2 = generate_request_id()`
    `self.assertNotEqual(id1, id2)`
