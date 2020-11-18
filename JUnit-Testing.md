# Tests
Runs Junit 5 Jupiter

## AllTests
The test suite is run from here

Tests are kept in 2 separate test classes:

### AnswerControllerTest
- #### testGetAnswers
tests to see if all answers are returned

- #### testGetAnswerByQuestionId
tests to see if all answers are returned based on a question id

- #### testGetAnswerByUserId
tests to see if all answers are returned based on a user id

- #### testGetAnswerById
tests to see if an answer is returned given an answer id


### AnswerServiceTest
- #### getAllAnswersTest
tests the method to see if all answers are returned

- #### getAnswerByQuestionIdTest
tests the method to see if all answers are returned given a question id

- #### updateAnswer
tests the ability to update an answer in the database

- #### getAllAnswersByUserIDTest
tests the method to see if all answers are returned given a user id

- #### getAnswerById
tests the method to see if an answer is returned given an answer id

### Notes
- Tests for endpoints that use messaging have been disable, due to 
the tests requiring a messaging broker to be active while the tests 
are running, defeating the purpose of a unit test.  We looked into
internal test broker servers, but never set one up.  If at any point
one is needed I suggest looking into Curator for Zookeeper.