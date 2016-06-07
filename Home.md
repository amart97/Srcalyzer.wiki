Welcome to the Srcalyzer wiki!

#Notes
Srcalyzer is a grading server. It is designed to allow educators to upload unit tests to the server an automatically test and generate a report detailing the results after a user has submitted their code to the server. 

##Design
One type of account. Each account can possibly have boolean flags set to allow administrator or educator privileges.
It should be possible to to have an assignment that is strictly used as a submission tool.  It should also be possible to have a single user with multiple flags set to 'true', ie. one user who is both an administrator and an educator.  A single user should be able to have all three flags on their account.

###User Permissions
Administrators will have the ability create users and also to turn users into administrators or educators.
Educators will be able to create courses and modify what users are assigned/enrolled/subscribed to courses that they have created.
Users will be able to subscribe to courses with a course ID generated for and provided by the educator of the course.
Educators will be able to assign Teaching Assistant or Assistant Educator permissions to other users.

###Suggestions
Teachers should be able to control user enrollment in their courses.
 
###Features and Functionality
Should work with multiple languages. - Support for Java and Ruby is expected in the first iteration.
Ability for educators to weight the value of different groups of tests.  The testing procedure should be streamlined and user-friendly.  Automatic grading should be able to accept any number of files/folders for grading for any assignment.


###Bonus Features
Functionality for pulling code from repositories for testing.
Annotations in the educator submitted unit tests can determine grading weights for different tests.
Plugins written for popular IDEs (Intellij, Eclipse, etc.) that will automatically submit to a Srcalyzer server.

###Ideas
Provide a .txt file of console output and test feedback and make it available for download for each user.