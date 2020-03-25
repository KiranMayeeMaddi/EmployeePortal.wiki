Welcome to the **EmployeePortal** wiki!

**Project Setup** 

1. Open terminal 
2. Setting up node development environment
   * Download the required installer: https://nodejs.org/en/
   * Select "_Recommended for most users_"
   * Install node by double-clicking on the download file and following the steps in the prompt
   If you face any issues, check download instructions here - _https://nodejs.org/en/download/package-manager/_
3. Install necessary packages <br/>
   Use command: _npm install <package_name>_ <br/>
   Required packages for this project:  _express, cors_ <br/>
4. Download or clone Employee Portal repository from here: _https://github.com/KiranMayeeMaddi/EmployeePortal/_
5. Navigate to the project location from the terminal (../boilerplate)
6. Run the server using command: _node app.js_

**Employee Portal** <br/>

_**User Interface**_ <br/>
Open browser and type url _http://localhost:3000/_ <br/>

**Home Page** <br/>

![](https://raw.githubusercontent.com/wiki/KiranMayeeMaddi/EmployeePortal/1.png)

**Add Employee Page** <br/>
Click on New Employee to navigate to this page.<br/>
You can add an employee by clicking the add employee button: <br/>

![](https://user-images.githubusercontent.com/11155409/77501098-53fe9b80-6e2d-11ea-9fce-91201c22e4a9.png)

**Employee List** <br/>
Click on Employee List to navigate to this page.<br/>
You can view all the employees: <br/>

![](https://raw.githubusercontent.com/wiki/KiranMayeeMaddi/EmployeePortal/8.png)

Check for required fields: <br/>

![](https://raw.githubusercontent.com/wiki/KiranMayeeMaddi/EmployeePortal/6.png)

Incorrect format of fields (according to the requirements in README.md):

![](https://user-images.githubusercontent.com/11155409/77501031-1f8adf80-6e2d-11ea-9511-04657bb9ca57.png)

Successful Submission: <br/>

![](https://raw.githubusercontent.com/wiki/KiranMayeeMaddi/EmployeePortal/4.png)

Updation of the Employee List: <br/>

![](https://raw.githubusercontent.com/wiki/KiranMayeeMaddi/EmployeePortal/7.png)


_**Endpoints**_ <br/>
REST API endpoints which provides CRUD functionality for an employee record. <br/> 
We can use postman to check this functionality <br/>
Download postman from here: _https://www.postman.com/downloads/_

POST: _http://localhost:3000/api/employees_ <br/>
PUT: _http://localhost:3000/api/employees/:id_ <br/>
GET (Employee List): _http://localhost:3000/api/employees_ <br/>
GET (One Employee): _http://localhost:3000/api/employees/:id_ <br/>
DELETE: _http://localhost:3000/api/employees/:id_ <br/>




