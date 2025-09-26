Translating .csv to lists (pseudo-code)
uses python 3
 
1. Import .csv file to program
 
--Letters are options, not parts of a task--
2. Scan csv and save to a list
    a. Create index loop to create lists for each row of data
   
    b. use csv module to sort .csv file
    -This is built into python
    -good for making lists of rows
    c. use pandas
    -This is a library that needs to be installed to be used
    -good for making lists of columns
 
3. Send list for one row (important to get rid of the list from the memory)
   to the dedicated file for data
   Consider using a header file (.h) as a dictionary for all the lists created. This can then be used in multiple c++ files that are tailored to each specific data/stat needed.
   I can only find sources that point towards saving to a .txt file
   .txt files can be loaded to a c++ file but I'm not sure how this works
 
This is intended to be a tool that scans a csv file full of data and organizes it into something more readable for programs which use the data for some sort of calculation
 
 
web sources:
creating lists of data from .csv files
https://www.geeksforgeeks.org/python/read-a-csv-into-list-of-lists-in-python/
https://www.geeksforgeeks.org/python/python-read-csv-columns-into-list/
 
saving data to another file (.txt)
https://stackoverflow.com/questions/69605981/how-can-i-save-data-entered-in-my-python-program-in-an…
https://stackoverflow.com/questions/69605981/how-can-i-save-data-entered-in-my-python-program-in-an…
 
opening .txt with c++
https://cplusplus.com/doc/tutorial/files/

 