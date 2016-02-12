#Getting the Data to Fit Together
* [Analysis Data Model](#analysis_data_model)


###Analysis Data Model
#####Responses
Analysis is performed on a list of `Response` objects which contain a `Member`, `Question`, and `Guess` objects. Each `Guess` contains a `Selection` and a time stamp.
```
Response
 |-Member
 |-Question
 |-Guess
    |-Selection
    |-long timeStamp
```
The results of the analysis are returned through a series of hash-tables. Due to this organization, `Member`, `Question`, and `Selection` objects must override their `hashCode` and `equals` methods.
#####Member
Represents a QuizDeck user.
#####Question
Represents the question to which the member submitted their response. The selection returned by the question is assumed to be correct selection for this question.
#####Guess
Represents the time at which a member guessed that the given selection was the correct answer.