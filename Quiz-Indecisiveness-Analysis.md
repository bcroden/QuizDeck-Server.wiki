#Contents
* [Definitions](#definitions)
* [Quiz Level Analysis](#quiz-level-analysis)
  * [Quiz Level Stats](#quiz-level-stats)
  * [Quiz Level Data](#quiz-level-data)
* [Participant Level Analysis](#participant-level-analysis)
  * [Participant Stats](#participant-stats)
  * [Participant Data](#participant-data)

##Definitions
* `Indecisiveness Score` An indecisiveness score is an statistic which attempts to estimate the amount of indecisiveness surrounding a particular portion of a quiz. An indecisiveness score of 0 indicates that no indecision could be detected with the algorithm's estimation technique. Negative values indicate that insufficient responses may have been submitted to this portion of the quiz. Positive values indicate that too many responses may have been submitted to this portion of the quiz.

##Quiz Level Analysis
###Quiz Stats
* `Indecisiveness Score` The indecisiveness score for the entire quiz. This can easily lie as an excess of responses for one question can cancel out the lack of responses in a second causing the overall indecisiveness score to be too general.
* `Indecisiveness Score for Q#` (Where # is any of the question numbers) The indecisiveness score for a given question. This can easily lie as an excess of responses by one participant can cancel out the lack of responses by a second causing the overall indecisiveness score to be too general.

###Quiz Data
None

##Participant Level Analysis
###Participant Stats
* `Indecisiveness Score` The indecisiveness score for a given participant. This can easily lie as an excess of responses to one question can cancel out the lack of responses to a second causing the overall indecisiveness score to be too general.
* `Indecisiveness Score for Q#`  (Where # is any of the question numbers) The indecisiveness score for a given question.
* `Total Num Guesses` The total number of guesses the participant submitted during the duration of the quiz.

###Participant Data
* `data` A list of all guesses submitted by the participant