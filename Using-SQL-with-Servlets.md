# Using SQL with Servlets

I have made an easy way to execute SQL commands from servlets without having to set up each servlet to connect to the database. This should make things easier in the long run.

## How to

The SQL methods that you use have been written in a config class. This class runs when the Servlet first runs. To instantiate the class, simply use the following code towards the beginning of your servlet.

`Config config = (Config) getServletContext().getAttribute("config");`

## Methods

### executeQuery(String SQL)
This method is used to execute an SQL query. Just type in the SQL query you want to execute and it will return it as an array list. 

The array list is actually an array list of array lists! Each element in the first list is a row, whereas each element of the list inside is a column. 

These results are stored as strings.

Example:

```Java
//First row and column of TABLE_NAME is 'Peanuts'
results=config.executeQuery("SELECT * FROM TABLE_NAME)"  
out.println(results.get(0).get(0))

```
`Output: "Peanuts"`

When iterating through tables using loops, just remember that the first get is the row and the second get is the column

### getID(String SQL)
This method is similar to executeQuery, but it only returns the first result and it returns it as an integer - it is helpful for getting the ID of a single query. 

### executeUpdate(String SQL)
This method is used to execute SQL updates. There shouldn't be too many problems - just type in the SQL.

## How it works
As mentioned, I have made a config class which runs before the servlet runs. This sets up a connection between the database and also allows the servlet to reference the class. This means that we can run any methods from the servlet that the class has.

It works by doing what you would have to do if this functionality wasn't there - taking the input (the SQL) and then doing all of the busy work of making a statement and getting the results (or just executing the statement in executeUpdate's case)

# 

Remember that this is a recently made feature so there may be problems. If there are, let Harry know. 




