One way the database and java code are connected involves assigning status values to various Objects that correspond with primary keys in utility tables.

# Code enforcement action request example:

Code enforcement action requests are required to have a status. The reference build contains 5 of these statuses:
* Submitted; awaiting review
* Investigated; Attached to a new code enforcement case
* Investigated; Attached to an existing code enforcement case
* Investigated; no violation found
* Invalid request

It just so happens that these were the first five status values inputted into the table named `ceactionrequeststatus` so their primary key values ranged from 1 to 5. Your version of the database data may not have these same ID values, especially if you decide to add a new status in addition to these five after the initial brain dump.

### Hunting for fixed values in Java is no fun
We might be tempted to hard code a database utility table entry's primary key directly into the Java code, since it's super fast and works for testing. The following example shows controlling an if-block by checking the status of the selected request.

```
    public boolean isActionsAllowedOnSelectedRequest() {
        actionsAllowedOnSelectedRequest = true;
        if(selectedRequest.getRequestStatus().getStatusID() == 1){
            actionsAllowedOnSelectedRequest = false;
        }
        return actionsAllowedOnSelectedRequest;
    }
```

The request status check is performed by comparing the status ID with what the database is using as the primary key for the record containing the request status called `Submitted; awaiting review`, which happens to be 1. Review that single line again:

```
        if(selectedRequest.getRequestStatus().getStatusID() == 1){
```

### Behold the magic number
Hard coding this value of 1 like this constitutes so-called magic number coding. First, and less important: The reader does not know what on earth the significance of this 1 is. This could be fixed with comments. 

Second, if the primary key of the record representing the "unprocessed" status of an action request were to change, the Java would have to change too. This is a pain since Java is compiled, and the application must be restarted for these changes to take effect.

## A better way: link Java to the DB with text files
To avoid changing Java when a database ID changes (incident to changing how various database table values are used), database primary keys are stored in a text file that Java knows how to read and we can access programatically as needed.

Take a [look at the text file in the repo](../blob/occ1/src/main/webapp/WEB-INF/classes/dbFixedValueLookup.properties) which contains key-value pairs.


 coding the primary key values of any database table into java code, since java is compiled and loaded all at once by the JVM. This means if any of the database table values change, a change in the Java is also required. 

