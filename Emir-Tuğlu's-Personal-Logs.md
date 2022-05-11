Feb 14-20: 
- We discussed project requirements. 
- We determined which libraries to use in our project.


Feb 21-27: 
- I worked on preparing the first draft of requirements report.


Feb 28 - Mar 6: 
- I worked on preparing the second draft of requirements report.


Mar 7-13: 
- I am assigned to prepare the database and connect it to our program. 
-We decided to use SQLite in our project. 
- I started to learn SQL.


Mar 14-20: 
- I studied relational databases and normal forms.


Mar 21-27: 
- I studied the serialization of objects to database. 
- I designed and created the database with SQLite. 
- I implemented some methods which enable our program to interact with the database. 
- I made my first commit to our GitHub repository.


Mar 28 - Apr 3: 
- I implemented some more methods to the Database class. 
- I did some revisions in Database class as well as other classes.


Apr 4-10: 
- I learned that classes which have non-serializable data fields cannot be serialized directly. Since we were planning to serialize our EditableImage class (has non-serializable data fields)  objects into the database, I started to research how to solve this problem.


Apr 11-17: 
- This week I was too busy with other courses' assignments. I didn't work on the project.


Apr 18-24: 
- While looking for solutions to serialization problem, I learnt that classes which extends a non-serializable class (like our EditableImage class) also cannot be serialized. Nevertheless, I kept researching and found this solution. https://www.javacodegeeks.com/2014/02/serializing-java-objects-with-non-serializable-attributes.html
- I applied this technique to serialize but when I tried to test it, I faced an error while instantiating an EditableImage object (which is a JavaFX class) and couldn't run the code. (Error: JavaFX runtime components are missing, and are required to run this application)


Apr 25 - May 1:
- I spent long hours to solve the problem (installing NetBeans setting up the project there, modifying system environmental variables, downgrading JDK to the versions which include JavaFX and many more things...) but I couldn't come up with a solution.
- After wasting long hours, I realized that the problem was our repository doesn't include files other than java classes (such as XML, fxml, pom files which are created automatically in a JavaFX project) I asked Yiğit who wrote JavaFX codes to upload these files to our repository. We worked together to upload them to GitHub but this time we had problems committing and merging these files. For now, we still haven't solved the problem.

May 2 - 8:
- I managed to run JavaFX classes after trying a combination of things listed above.
- I transformed our repository to a JavaFX project to avoid my teammates to face the same problem.
- I tried custom serialization to serialize EditableImage class. Fail. 
- I tried Gson and FxGson libraries to serialize. Fail.
- I tried Jackson library to serialize. Fail. I noticed that the problem is EditableImage class extends ImageView which is a GUI component. That's why it cannot be serialized. I decided to change our database to store data fields of EditableImage class rather than serializing it.
- I added several methods which pull data from database to the Database class.
- I added serialization/deserialization methods of Polyline objects using the Gson library. 

May 9-11:
- Last revisions on Database and Database class
- Working on integration of our classes
