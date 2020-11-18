List of current application endpoints:

GetAllAnswers
```
/answer

Returns all answers available in the database.
Returns a page
```

GetAnswersByQuestionId
```
/answer/{questionId}

For this endpoint the Answer Repository will retrieve the Answer associated 
with a particular Question ID. Returns a page
```

SaveAnswer
```
/answer

This method is able to create new answer posts. Requires an http POST method.
It can also update an existing answer post when a user is attempting to update it.
Spring automatically searches for a matching existing ID first to determine which method to use.
The ID does not need to be explicitly provided in the url, only in the JSON.
```

GetAllAnswersByUserId
```
/answer/user/{userId}

For this endpoint the Answer Repository will retrieve the Answers associated 
with a particular User ID. Returns a page
```

GetAnswerByAnswerId
```
/answer/id/{id}

For this particular endpoint the Answer Repository will find the Answer by it's 
Answer ID. If the Answer exists it will return the answer. If the answer
does not exist, a 404 NOT_FOUND HTTP Status will be returned. 
```
