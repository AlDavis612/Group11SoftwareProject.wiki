# Sprint 2
## Deployment Environment
http://ec2-3-91-221-41.compute-1.amazonaws.com

## Backlog Code

* [Upload.php](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/upload.php)

## Brief Status Update
Most of the functionality to our web application is complete, we need just need to add a login page and fix the bug that retrieves our ranks from the system. Once that's fixed we need to add the option for deletion for the user and updated the CSS/HTML for the page.


## User interface
### Main page
![Main page](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/Screen%20Shot%202019-04-22%20at%204.14.48%20PM.png)

### Upload page
![Upload](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/Screen%20Shot%202019-04-22%20at%204.15.51%20PM.png)

### About Us
![About us](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/Screen%20Shot%202019-04-22%20at%204.15.11%20PM.png)

## Use Cases
### User upload（Inprogress）
Everything is done we just need to add the login function.
![](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/MarkdownUCD/LogIn_UploadUCDUpdate.png)
### Image assessment（Done）
![](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/MarkdownUCD/UCDimageQ.png)
### Image Browser(Inprogress(see "Development Issues User Case Image Browser" below for more explanation)
The user can view the images and there associated rank but can not delete them yet will add functionality later.
![](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/MarkdownUCD/EditorUseCaseUpdate.png)
## ERD-(Updated table Images)
![](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/ERDiagram/ERD-update.PNG)
## DDL
* [Database Schema](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/DatabaseSchema/DatabaseCode.sql)

## Design Document

* [Design Document](https://github.com/AlDavis612/Group11SoftwareProject/blob/master/DesignDocumnetSp1.md)

## Development Issues User Case Image Browser
Our team is having trouble getting the ranks back from the Idealo Image Quality Assessment Algorithm, we all attended office hours on Friday, April 19, 2019. It seems to send back bogus data for the rankings, everything else works perfect, the images get uploaded and stored, the user is allowed to see the image name with the ranking associated with it. The User is also allowed to upload a file as well as individual photos. The only problem is the ranking that is returned.

## Unit Testing (future)

* We need to create a test for user login
* We need to create a test for user deletion for certain images  

## Unit Testing (completed)

* We tested the upload function with multiple pictures, it takes longer to process the more pictures you have but they are stored into the server. 
* We tested the file types accepted, we sent the algorithm files outside of the files allowed and created an error to send to the user.

