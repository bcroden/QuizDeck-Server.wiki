#Getting the Data to Fit Together
* [Analysis Data Model](#analysis_data_model)

###Analysis Data Model
The results of the analysis are returned through a series of hash-tables. Due to this organization, `Member`, `Question`, and `Selection` objects must override their `hashCode` and `equals` methods.
#####Responses
A `Response` object contains the `Guess`es which a `Member` has submitted to a particular `Question`.
#####Member
Represents a QuizDeck user.
#####Question
Represents the question to which the member submitted their response and the correct `Selection` for the question.
#####Guess
Represents the time, question number, and selection of the `Member`'s guess.