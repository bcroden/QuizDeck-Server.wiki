#Getting Intellij to Run QuizDeck-Server with Jython

1. When importing the project:
  1. Select `Create project from existing sources` then click `Next`.
  2. Use the default project name and click `Next`.
  3. Use the default sources root and click `Next`.
  4. No libraries exist in the project at this time so click `Next`.
  5. Deselect all of the suggested modules and click `Next`.
  6. Leave the JDK as it is and click `Next`.
  7. No frameworks can be detected so click `Finish`.
2. Setting up the Module
  1. With the QuizDeck-Server project open in Intellij press `Ctrl+ALt+Shift+S` to open the project structure settings.
  2. Under `Project Settings` select `Modules`.
  3. Add a new module using the green addition symbol.
  4. Ensure that the correct JDK is selected and do not select any frameworks then click `Next`.
  5. Title the module `QuizDeck-Server`; ensure that the `Content Root` and `Module File Location` are both set to `{IDEA_PROJECTS_HOME}/QuizDeck-Server`.
  6. Click `Finish`
3. Telling Intellij about Jython
  1. With the QuizDeck-Server project open in Intellij press `Ctrl+ALt+Shift+S` to open the project structure settings.
  2. Under `Platform Settings` select `Global Libraries`.
  3. Add a library using the green addition symbol.
  4. Add enter the path to `jython.jar` such as `{JYTHON_HOME}/jython.jar` where 'JYTHON_HOME` is the directory where you installed Jython on your local machine.
  5. Click `OK`.
4. Adding the Dependencies
  1. With the QuizDeck-Server project open in Intellij press `Ctrl+ALt+Shift+S` to open the project structure settings.
  2. Under `Project Settings` select `Modules` and then select the `Dependencies` tab on the right.
  3. On the far right select the green addition symbol and select `Library...` from the menu.
  4. Under `Global Libraries` select `jython` and click `Add Selected`.
  5. Ensure that the `Scope` of the `jython` dependency is `Compile`.
  6. Change from the `Dependencies` tab to the `Sources` tab.
  7. If the `src` folder is blue, selected and toggle the `Mark As: Sources` button.
  8. Click the arrow next to 'src' to see its contents.
  9. Select `src/java` and mark it as the sources folder using the `Mark As: Sources` button.
  10. Select `src/python` and mark it as a resource folder using the `Mark As: Resources` button.
  11. Click `Apply` and then `OK`.
5. Setting up Run Configuration
  1. Press `Alt+Shift+F10` to run the application then select `Edit Configurations...`.
  2. Add a Run Configuration using the green addition symbol in the top left-hand corner; choose `Application` from the menu.
  3. In the `Main class` field, enter `com.example.Main` or whatever the name of the class is at which the JVM can find your `main` method.
  4. Click `Apply` and `Close`.
  5. This configuration is now the default run configuration and be executed using the green play button in the top right-hand corner.