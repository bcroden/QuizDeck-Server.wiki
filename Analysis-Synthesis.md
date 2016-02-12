## Contents
* Quiz Algorithms
  * [Preparing the Data](#preparing-the-data-for-quiz-based-algorithms)
  * [Creation and Execution](#creating-and-executing-a-quiz-based-algorithm)

### Quiz Algorithms
#### Preparing the Data for Quiz Based Algorithms
The following pieces of information are needed before a quiz based analysis algorithm can be created.
* A `Member` object describing the user who owns the quiz and is entitled to the results of the analysis.
* The name/ID of the deck to which the quiz belongs.
* The name/ID of the quiz which will be analyzed.
* A list of `Question`s  representing all of the questions in the quiz.
* A list of `Response`s submitted by those participating in the quiz.

#### Creating and Executing a Quiz Based Algorithm
1. Create an instance of `QuizAnalysisFactory`, and supply it with the necessary data from the previous section with the appropriate setter methods.
2. Call the factory's `getAnalysisUsing` method using the `QuizAlgorithm` enumeration to indicate which algorithm should be used.
3. Cast the `Object` returned to one of the analysis interfaces such as `StaticAnalysis`.
4. Call the `performAnalysis` method to cause the analysis to begin.
5. Call the appropriate method for the desired output format, i.e. `getResults`  

Below is an example of implementing these steps.
```java
QuizAnalysisFactory factory = new QuizAnalysisFactory();  
StaticAnalysis analysis = (StaticAnalysis) factory.getAnalysisUsing(QuizAlgorithm.ACCURACY);
analysis.performAnalysis();
AnalysisResults results = analysis.getResults();
```