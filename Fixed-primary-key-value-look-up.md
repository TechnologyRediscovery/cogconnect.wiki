One way the database and java code are connected involves assigning status values to various Objects that correspond with primary keys in utility tables.

### Skills required
This is a high-level example that requires understanding basics of inheriting methods from superclasses, the interaction between our application code and the JSF system, and nested method calls.

# Code enforcement action request example:

Code enforcement action requests are required to have a status. The reference build contains 5 of these statuses:
* Submitted; awaiting review
* Investigated; Attached to a new code enforcement case
* Investigated; Attached to an existing code enforcement case
* Investigated; no violation found
* Invalid request

It just so happens that these were the first five status values inputted into the table named `ceactionrequeststatus` so their primary key values ranged from 1 to 5.

![PGAdminIII screen shot](https://github.com/TechnologyRediscovery/codeconnect/blob/occ1/codeconnect/documentation/img/actionRequestStatusPK.png)

Your version of the database data may not have these same ID values, especially if you decide to add a new status in addition to these five after the initial brain dump.

### Hunting for fixed values in Java is no fun
We might be tempted to hard code a database utility table entry's primary key directly into the Java code, since it's super fast and works for testing. The following example shows controlling an if-block by checking the status of the selected request.

```
    public boolean isActionsAllowedOnSelectedRequest() {
        actionsAllowedOnSelectedRequest = true;
        if(selectedRequest.getRequestStatus().getStatusID() == 1){ // <---- MAGIC HARD-CODED NUMBER :(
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

Take a [look at the text file in the repo](../blob/occ1/src/main/webapp/WEB-INF/classes/dbFixedValueLookup.properties) which contains key-value pairs. This is where the magic 1 gets stored, but it's less magic since it has a label and it's doing a known job:

```
actionRequestInitialStatusCode=1
```

We can grab this value in Java with this code, which looks a little hairy, it's true--but represents a much higher level of durability than the hard coding of the database values in the example above:

```
Integer.parseInt(getResourceBundle(Constants.DB_FIXED_VALUE_BUNDLE)
    .getString("actionRequestInitialStatusCode"))){
```

### Three method calls dissected:
Working from the inner method calls outward, we first have:
```
getResourceBundle(Constants.DB_FIXED_VALUE_BUNDLE)
```
Is calling a utility method on our BackingBeanUtils class which knows how to ask the JSF system for an object containing the key-value pairs of our text file in Object form. We are asking for a bundle by name, which is also not hard-coded in this backing bean, but rather in a Constants class. The single entry we care about is this:
```
public final static String DB_FIXED_VALUE_BUNDLE = "dbFixedValueLookup";
```
This is the String we pass into the BackingBeanUtils utility method, listed here:
```
    public ResourceBundle getResourceBundle(String bundleName){
        FacesContext context = getFacesContext();
        Application app = getApplication();
        ResourceBundle bundle = app.getResourceBundle(context, bundleName );
        return bundle;
    }
```
With our resource bundle object available, we can grab the VALUE listed in the text file by passing to the `getString(...)` the KEY, which is what we do hard code into the backing bean:
```
.getString("actionRequestInitialStatusCode")
```
Since text files don't have data typing associated with them, we'll get back the 1 as a String, which we parse into an integer primitive for use in the comparison which controls the if block.
```
Integer.parseInt(...all that other code...) // not compilable java!
```
### Was it worth the work?
Remember, writing code that is less brittle is an honorable goal. By learning the pattern of where to store fixed values and how to access them in Java, we have a tool for creating a system that's able to cope with changes in the database with minimal need to recompile our entire Java code base.

### Reduce technical skills required for changes
This approach also allows folks without any Java knowledge to make a whole set of changes to the system configuration. Learning to edit a text file is a trivial task for the moderately computer fluent. Developing confidence and ability to not wreck java code even during a little value update is a much larger task which should be done in a learning rather than production environment.
