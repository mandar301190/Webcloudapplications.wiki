# Task-1

**Student Portal(Accessed by both Admin and student)Create an application which will display the list of students and their details. Only admin can create /edit/delete their grades, first name, last name and emails. Remaining details can be created /edited /deleted by both admin and student**

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(401).png)
* This code shows implementation of **Student details** page where admin and student both can add data but only admin can be able to do some editing part than student. Fig. above shows homepage of student details page where each field is designed to enter required information. After entering details, you can click on add then data will get added into database. Here for initial use, i have accessed `mlab` database of limited use(MB). Data on local machine will get cloned with mlab database.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(402).png)
* Above fig. shows student details page where you can see list of students which has been added in to mlab database. Right now no student is added hence it shows empty. If you want to add new student details then just click on `Add a new student`. Four sections has been added such as **Name, Grades, Email ID, Edit/delete** option.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(408).png)
* Here you can see new student information is getting add. Admin or student have to enter the specific sections and finally click on **Add**. The data will get added into user database.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(409).png)

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(410).png)

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(411).png)

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(412).png)
* This is the list of students which has been added in to database.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(414).png)
* Above fig. shows that only edit option where user can edit one of the 4 options. Only admin can edit options of name, email id, grades.
* You can see third tab which says Albert Novick, which previously was Albert. This edit operation has been done by admin and user is restricted to edit any of the four section when admin is editing. 
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(416).png)
* This is the implementation of delete operation where admin can delete single entry of student at a time. Here you can see first entry of Thomas Jame has been deleted by clicking on delete option.
![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(417).png)

![](https://github.com/mandar301190/Webcloudapplications/blob/master/Lab%20assignment%206/Documentation/Screenshot%20(418).png)
* This fig. shows name of database as **demo** which contains total entries of 3 student details. Admin can delete single entry directly from database. 