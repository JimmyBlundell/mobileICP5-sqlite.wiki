Welcome to the mobileICP5-sqlite wiki!

This ICP was yet another great introduction into how to implement another database, SQLite, into one's application. One might choose this route if they want user's data stored locally on their phones rather than a server, thus also giving users more control over the data on their phone itself!<br><br>
We will start off with some screenshots:<br>
Here is some relevant code. Most important changes took place within the Employer and Employee class, aside from making some basic buttons in the layout files.<br><br>
![](https://github.com/JimmyBlundell/mobileICP5-sqlite/blob/master/app/screenshots/employer-activity.png)<br>
![](https://github.com/JimmyBlundell/mobileICP5-sqlite/blob/master/app/screenshots/employee-activity.png)<br>
Here, you see the employer activity followed by the employee activity with the relevant code I wrote to achieve both the delete and update functionalities for the employees and employers. Now, moving onto screenshots of the page:<br><br>
![](https://github.com/JimmyBlundell/mobileICP5-sqlite/blob/master/app/screenshots/home-screen.png)<br>
Here is the home screen where users select either "Employer" or "Employee" to perform their operations.<br><br>
![](https://github.com/JimmyBlundell/mobileICP5-sqlite/blob/master/app/screenshots/employers-screen.png)<br>
Here is the Employer activity, where users can both create a new Employer as well as update information or even delete the employer from the database (all of which is shown in my video demonstration at the bottom).<br>
![](https://github.com/JimmyBlundell/mobileICP5-sqlite/blob/master/app/screenshots/employer-update.png)<br>
For reference, here is what happens when I update an existing employer, with text at the bottom showing that the respective employer has been updated.<br><br>
![](https://github.com/JimmyBlundell/mobileICP5-sqlite/blob/master/app/screenshots/employee-save.png)<br>
This shows the employee screen, with an example of me adding a new employee into the database. Notice how "JimmyJam Co" is listed as an employer option, which is one of the employers I had previously saved (and can also delete if I choose so).<br><br>
![](https://github.com/JimmyBlundell/mobileICP5-sqlite/blob/master/app/screenshots/employee-save-search.png)<br>
Here is what happens when I search the employee I just created: I am displayed text at the bottom that lists all employee details as well as their respective employer.<br><br>
![](https://github.com/JimmyBlundell/mobileICP5-sqlite/blob/master/app/screenshots/employee-delete-search.png)<br>
Lastly, with this image, I deleted the previous employee then tried to search for them. As you can see, nothing came up; thus, they were officially deleted from the database.<br><br>
For an actual demonstration of my application working, please refer to the following video I have uploaded:<br>
[SQLite demonstration](https://youtu.be/kLLHrsnPmUo)
