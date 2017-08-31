# Overview
SQL values can clutter up the codebase if it's contained in DAOs. Additionally, if the statement is defined as a Java string, changing its value would require a recompilation. In order efficiently organize the SQL statements, they should be abstracted out to separate property files.

# Implementation
Guice's property mapping is leveraged to wire individual SQL statements to the DAO methods that need them. Each DAO has it's own property file in ```src/main/resources/dao```. Prefixing each property with the file name ensures property uniqueness. A full implementation for a DAO may look like:

src/main/resources/dao/user-dao-db.properties:
```properties
user.dao.db.create = \
INSERT INTO wayf.user (first_name, last_name, email, phone_number) \
    VALUES (:firstName, :lastName, :email, :phoneNumber);

user.dao.db.read = \
SELECT id,\
        first_name AS 'firstName', \
        last_name AS 'lastName', \
        email AS email, \
        phone_number AS 'phoneNumber', \
        created_date AS 'createdDate', \
        modified_date AS 'modifiedDate' \
    FROM wayf.user \
        WHERE id = :id;
```

WayfGuiceModule:
```java
public class WayfGuiceModule extends AbstractModule {
    @Override
    protected void configure() {
        try {
            ClassLoader classLoader = Thread.currentThread().getContextClassLoader();

            Properties properties = new Properties();
            properties.load(classLoader.getResourceAsStream("dao/user-dao-db.properties"));
        }
    }
}
```

UserDaoDbImpl.java:
```java
public class UserDaoDbImpl implements UserDao {
    private static final Logger LOG = LoggerFactory.getLogger(UserDaoDbImpl.class);

    @Inject
    @Named("user.dao.db.create")
    private String createSql;

    @Inject
    @Named("user.dao.db.read")
    private String readSql;

}
```

Here you can see that the standard Guice ```@Named``` annotation can be used to reference a property. Since each property name is unique, the system does need to be told what file to look for the property in.