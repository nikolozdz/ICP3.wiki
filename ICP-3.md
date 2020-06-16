# ICP 3 Analysis

***

## Task 1 - Employee

### In this task we had to create an employee class, count the instances, calculate their average salary and create a child class full-time employee, and use inheritance. Code Below.
![Employee](https://github.com/nikolozdz/ICP3/blob/master/pictures/Employee.png?raw=true)
### To solve the counting and average salary, I created 2 static variables, one stores the number of employees and one stores the salaries. Whenever the instance is created it will automatically increment the number of employees and append its salary to the class. There were different solutions for average salaries but to keep it simple, I just used list of floats. In the Constructor, it also assigns the values to name, family, salary, and department. Fulltimemployee just inherits everything from Employee I added one more attribute and getter. Below is the results after running this program.
![](https://github.com/nikolozdz/ICP3/blob/master/pictures/Employee%20Calling%20Funcs.png?raw=true)
![](https://github.com/nikolozdz/ICP3/blob/master/pictures/employeeResult.png?raw=true)


***

## Task 2 - Web Scraper

### In this task we had to parse Wikipedia - deep learning web page, print the title and get all the links that were included on that website and write into the file. Code Below.
![](https://github.com/nikolozdz/ICP3/blob/master/pictures/Web%20Scraper.png?raw=true)

### For this problem we need 2 libraries, requests, and beautifulsoap from bs4. First, we send an HTTP request to get the information. Then we parse the HTML. We print the title and then open the writing file and find all the instances of <a ref> which is a link and we format them. Then in the file, we write only those types of strings that contain '/' and if it contains /wiki/ we add the full address in the beginning. Results below.

![](https://github.com/nikolozdz/ICP3/blob/master/pictures/Web%20Scraper%20Result.png?raw=true)


***

## Task 3 - NumPy

### In this assignment we had to create a NumPy array of size 20, initialized with random numbers from 0-20. then we had to reshape 1D to 2D matrix (4x5) and then replace all the maximum values from each row by 0. Code below.
![](https://github.com/nikolozdz/ICP3/blob/master/pictures/numpy.png?raw=true)

### To Solve the problem we need to import NumPy, then initialize with random numbers from 0-1, and then multiply the whole vector by 20 and first goal achieved. Then with the simple command, we reshape the vector and we can use np.where() function to replace maximum values. Results below.
![](https://github.com/nikolozdz/ICP3/blob/master/pictures/numpy%20result.png?raw=true)


***

# Summary 
## In this ICP I revised classes and inheritance, learned about static variables in python, learned a little bit about web scraping and NumPy library.