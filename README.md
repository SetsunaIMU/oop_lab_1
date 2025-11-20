*** lab overview *** oop lab 1 commit 1 - The code implemented the functionality to open the file (Cities.csv), process the data, and then generate and print the required question based on the problem that provide.

commit 2 - The code in Commit 1 was using a functional style, by using lambda.

oop lab 2 commit 3 - The existing code was adapt from function to oop style.

oop lab 3 commit 4 - add DB class to use the data from multiple files

---
*** Project Structure *** oop_lab_1

README.md # this file (overview of this lab)
Cities.csv # contains all of our data
data_processing.py # the analysis code (in a oop style)
Counties.csv # dataset containeach counties information such as EU member or other detail

---
*** Design Overview ***

Class 1: 
-Introduction to GitHub and Git Bash
-Created first repository
-Learned basic version control concepts
class 2 : Start OOP lab 1 by finding answers in Google Sheets. Use a for loop to complete the task (commit 1). Then refactor the code into a function and learn about lambda (commit 2).
class 3 : Continue with commit 2 and prepare for commit 3, which aims to convert our code to OOP style using the skeleton from the OOP lab 2 Google Doc. Add code to the DataLoader and Table classes.
sturcture from each class

DataLoader Class # reading csv file valuable base_path ; path of data file
method init(self) : loader if no path provide load_csv(self,filename) : csv reader return list of dict

Table Class 
# code for a data table; name: table; list of dicts
methods:
- filter(self, condition): return new table based on condition
- aggregate(self, aggregation_function, aggregation_key): aggregate values by key
- join(self, table2, key): join two tables and return new table
- str(self): return string representation

---

### Requirements
- Python 3.x

---

##  How to Use
you need to dowload Cities.csv, Cuntries.csv in the same floder for run
To run the demonstration script, execute `data_processing.py` from your terminal:
```bash