# Overview
Once a SQL statement has been executed on the database server, it is likely to return results to the application server. In order to map the result set to a usable Java object, a mapping layer is required.

# Implementation
The motivation behind the mapping logic was to have it match the syntax of the custom WAYF prepared statement logic. This means that a SELECT statement would look like:

```sql
SELECT id,
        first_name AS 'firstName', 
        last_name AS 'lastName', 
        email AS 'email'
    FROM wayf.user 
        WHERE id = :id;
```

To accomplish this, the custom functionality was introduced with two classes: ```com.atypon.wayf.database.NestedFieldRowMapper``` and ```com.atypon.wayf.database.NestedFieldBeanMapper```. 

## NestedFieldRowMapper
The responsibility of the NestedFieldRowMapper is to process the database ResultSet into a map of key-value pairs. The keys would be the column label as defined in the query and the values are the deserialized Java types that correlate to the column type. For example, a TIMESTAMP column would be mapped to a ```java.sql.Timestamp``` object. Once the row was transformed to a map, it could then be sent to the NestedFieldBeanMapper to have these values translated to a Java POJO.

## NestedFieldBeanMapper
In the same way that the PreparedStamenet allows for Java fields to reflectively match SQL columns on the way in, NestedFieldBeanMapper allows for the mapping to work on the way out. In order to get a POJO from a database query, simply label the database query return columns to the same as the field names. Additionally, nesting attributes with a dot notation will also create nested POJOs. For example, if the User and Contact objects looked like:

```java
public class User {
    public String getFirstName(){ ... };
    public String getLastName(){ ... };
    public Contact getConact(){ ... };
}

public class Contact {
    public String getEmail(){ ... };
}
```

We could map the email field with the following query:
```sql
SELECT id,
        first_name AS 'firstName', 
        last_name AS 'lastName', 
        email AS 'contact.email'
    FROM wayf.user 
        WHERE id = :id;
```

If the type of a property is an interface or an abstract class, you must create an implementation of ```com.atypon.wayf.database.BeanFactory``` and configure the new implementation in Guice. For an example of how this is done, see ```com.atypon.wayf.database.AuthenticatableBeanFactory```.