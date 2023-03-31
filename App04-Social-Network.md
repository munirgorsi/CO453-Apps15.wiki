# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Basic Features
The application must be re-factored to use inheritance in order to avoid unecessary code duplication as shown in the class diagram.

The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Use inheritance for all posts
## Advanced Features
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Outstanding Features
9. Web Version or Web Front End
10. Save posts in a database
## Design
### UML: Use Case Diagram 
![Case Diagram](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/Case%20Diagram%20App04.png)
### UML: Class Diagram

![Class Diagram](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/Class%20Diagram%20App04.png)
## Testing
### 1: Posting a message post:
![test1](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/app04.test1.png)
![test2](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/app04.test2.png)

### 2: Posting a photo post:
![test3](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/app04.test3.png)

### 3:Removing Post:
![test4](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/app04.test4.png)
### 4: Add comments: 
![test5](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/app04.test5.png)
### 5: Display All Posts:
![test6] (https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/app04.test6.png)
### 6:Like Posts:
![test7](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/app04.test7.png)
### 7: Display By Author:
![test8](https://github.com/munirgorsi/CO453-Apps15/blob/master/ConsoleAppProject/Images/app04.test8.png)

## Evaluation

1. Option to follow specific users.
2. new user set up account.
3. Share post option.
4. option to cancel a choice
5. web version in the future.

