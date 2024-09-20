### Project
<p>
This mobile app was made as an assignment from Mobile Application course on NTNU.
<p>

**App Architecture**
<p>
This Flutter quiz application follows a classic stateful architecture with separate screens for starting the quiz, displaying questions, and showing results. The app uses the StatefulWidget and StatelessWidget components to manage the user interface, user interactions, and state management across different screens. The application starts with the StartScreen, where users can initiate the quiz, followed by a transition to the QuestionsScreen, which displays multiple questions. Finally, the ResultsScreen presents the user’s performance, showing correct answers versus their chosen responses.
<p>

**Code Structure**
<p>
The app is modular, with the primary components structured as separate classes for the quiz logic and UI elements. The following class structure represents the app’s flow:

* StartScreen: Displays a starting button to begin the quiz.
* QuestionsScreen: Manages the current question and possible answers, along with user interactions.
* ResultsScreen: Displays the user's quiz results and a summary of answers.
* Quiz: Acts as the root state management class that handles switching between the screens and maintaining the quiz state (such as selected answers).
<p>

**User Stories**
<p>

* As a user, I want to start the quiz from the home screen by clicking a button.
* As a user, I want to answer a series of questions by selecting from multiple choices, so I can complete the quiz.
* As a user, I want to see my results at the end of the quiz, including which questions I got right and wrong, so I can assess my performance.
* As a user, I want the ability to restart the quiz after viewing the results, so I can take it again.
* As a user, I want the ability to navigate to the previous question if i felt i picked the wrong answer.
<p>

### Work Process
<p>
Under this project Mats and Henrik worked on their separate project while following the Udemy course. After this we then worked on the same project to add the additional features and styling to the project. During this we discusses what kind of features we felt the were missing from the app, and we came up to having a better navigation in the app was a good choice. We added a way to go back to previous questions when already started the quiz, aswell as an button to exit the quiz once started instead of being forced to finish. 
Difficult parts of the assignment includes state management, UI customization to design a responsive and user-friendly interface, and creating reusable components like AnswerButton and SummaryItem to ensure data flow seamlessly through widget hierarchies.
<p>