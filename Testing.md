# Unit Testing for StreamR Movie Recommendation System

Unit testing plays a critical role in verifying the accuracy and stability of each component within the StreamR movie recommendation system. By isolating individual functions, the unit tests ensure each piece of the system behaves as expected, helping to catch issues early in development.

## Unit Test Suite Overview

The unit tests in StreamR cover a wide range of functionalities, focusing on the following areas:

- **Recommendation Logic**: Validates that recommendations are correctly generated based on various user preferences.
- **Data Processing**: Ensures data normalization, standardization, and cleaning functions operate correctly, handling diverse cases, including missing data and special characters.
- **Error Handling**: Tests that functions handle errors gracefully, providing informative messages and avoiding unexpected crashes.
- **User Interaction Functions**: Verifies that functions handling user inputs and account preferences work reliably and return expected results.

Each unit test targets specific functionality in isolation, ensuring that each part of the system performs its intended task accurately and consistently.

## Unit Test Implementation

The unit tests are implemented using Python's `unittest` framework, providing a structured environment to define and execute individual test cases. Each test function verifies that a specific method or component behaves correctly under both normal and edge-case conditions.

### Example Unit Test Cases

The following examples illustrate unit tests for key functionalities in the recommendation system.

#### 1. Testing the Recommendation Function

The core `recommend_movies` function generates movie recommendations based on user preferences. The following test cases ensure that this function returns the correct output under various scenarios:

```python
import unittest
from recommendation_module import recommend_movies

class RecommendationTests(unittest.TestCase):
    
    def test_recommendation_with_valid_input(self):
        """Test that valid user preferences yield a list of recommendations."""
        user_preferences = {"genre": "Action", "rating": 4}
        recommendations = recommend_movies(user_preferences)
        self.assertIsInstance(recommendations, list, "Expected a list of recommendations")
        self.assertGreater(len(recommendations), 0, "Expected non-empty recommendations")

    def test_recommendation_with_empty_input(self):
        """Test that an empty user preferences dictionary returns an empty list."""
        user_preferences = {}
        recommendations = recommend_movies(user_preferences)
        self.assertEqual(recommendations, [], "Expected no recommendations for empty input")

    def test_recommendation_with_invalid_genre(self):
        """Test that an invalid genre returns no recommendations."""
        user_preferences = {"genre": "UnknownGenre", "rating": 4}
        recommendations = recommend_movies(user_preferences)
        self.assertEqual(recommendations, [], "Expected no recommendations for invalid genre")

if __name__ == "__main__":
    unittest.main()
```

#### 2. Testing Data Standardization

The `standardize_title` function processes movie titles to ensure consistency by removing special characters, accents, and normalizing spaces. These tests ensure the function correctly handles various edge cases:

```python
import unittest
from data_processing_module import standardize_title

class DataStandardizationTests(unittest.TestCase):
    
    def test_standardize_title_basic(self):
        """Test standardization with a regular title."""
        title = "Harry Potter and the Sorcerer's Stone (2001)"
        expected = "harry potter and the sorcerers stone (2001)"
        self.assertEqual(standardize_title(title), expected)

    def test_standardize_title_with_special_chars(self):
        """Test that special characters are removed during standardization."""
        title = "Inception! @2010!!"
        expected = "inception (2010)"
        self.assertEqual(standardize_title(title), expected)

    def test_standardize_title_with_accented_chars(self):
        """Test that accented characters are converted correctly."""
        title = "Amélie (2001)"
        expected = "amelie (2001)"
        self.assertEqual(standardize_title(title), expected)

if __name__ == "__main__":
    unittest.main()
```

#### 3. Testing Error Handling in Recommendation

This test verifies that the system handles invalid input gracefully, providing meaningful messages without crashing:

```python
import unittest
from recommendation_module import recommend_movies

class ErrorHandlingTests(unittest.TestCase):
    
    def test_recommendation_with_non_numeric_rating(self):
        """Test that non-numeric ratings are handled with an appropriate error."""
        user_preferences = {"genre": "Action", "rating": "high"}
        with self.assertRaises(ValueError, msg="Expected ValueError for non-numeric rating"):
            recommend_movies(user_preferences)

if __name__ == "__main__":
    unittest.main()
```

## Running Unit Tests

To execute the unit test suite, navigate to the project's root directory and run the following command:

```bash
python -m unittest discover -s test -p "*.py"
```

This command discovers and executes all test cases within the `test` directory, allowing for automated and efficient testing of each system component.

## Contributions to Unit Testing

Expanding the unit test suite is encouraged. When adding new features or refactoring existing ones, ensure that unit tests are updated or added to verify functionality. Detailed test cases enhance reliability and ease future maintenance.

For more information on contributing to the test suite, refer to the project's [testing code](https://github.com/Shravsssss/MovieRecommender/tree/tests/test).

