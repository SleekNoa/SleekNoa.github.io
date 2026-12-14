# CS 499 Milestone Four

## Enhancement Three: Databases

Noah Medulan  
Southern New Hampshire University  
CS 499: Computer Science Capstone  
Dr. Jeff Sanford  
November 29, 2026  

## Artifact Description

The artifact selected for this enhancement is the HotSpot Android mobile application originally developed in CS 360: Mobile Architecture and Programming. The application was designed to help users discover local events, manage event attendance, receive notifications, and interact with community activities. The project was originally created during the mobile application development course and demonstrates the development of a complete Android application using Java, SQLite, RecyclerViews, Activities, and Android navigation components.

For this enhancement, the application was modified to improve database design, security, data integrity, and long-term maintainability. The original implementation relied on plaintext password storage, destructive database upgrades, and limited support for relational database design. The enhancements introduced stronger security practices, improved schema management, and optimized database performance.

## Justification for Inclusion in the ePortfolio

I selected this artifact because it provided an opportunity to demonstrate practical database design and management skills within an existing software application. While the original application successfully stored user, event, and alert data, several aspects of the database implementation did not align with modern database standards and security practices. Passwords were stored in plaintext, database upgrades recreated tables and destroyed existing data, and opportunities existed to improve performance and data integrity.

To improve the application, I implemented several database-focused enhancements that strengthened security, improved query performance, and increased the reliability of the application's data model.

### Specific Enhancements Included:

- Replacing plaintext password storage with BCrypt salted password hashes
- Implementing secure password verification using BCrypt authentication checks
- Creating indexes on frequently queried database columns
- Adding username indexing to improve authentication lookups
- Adding event ownership indexing to improve user-specific event retrieval
- Adding alert ownership indexing to improve user-specific alert retrieval
- Enforcing relational integrity through foreign key constraints
- Establishing ownership relationships between users, events, and alerts
- Replacing destructive database upgrades with non-destructive migration logic
- Implementing version-based schema upgrades using ALTER TABLE and CREATE INDEX operations
- Removing hardcoded demo credentials from the database initialization process

The password security enhancement significantly improved the application's handling of sensitive user information. Rather than storing raw passwords in the database, passwords are now stored as BCrypt hashes using a configurable work factor. During authentication, entered passwords are verified against stored hashes instead of comparing plaintext values. This reduces the risk of credential exposure and follows industry-standard security practices.

The database schema was also enhanced using foreign key relationships and enforced referential integrity. Events and alerts are now explicitly associated with user accounts through user ownership identifiers, ensuring that data remains properly linked and reducing the likelihood of orphaned records.

Database indexes were added to frequently queried fields such as username and user identifiers. These indexes improve lookup performance by reducing the amount of data SQLite must scan when retrieving records during authentication, event retrieval, and alert retrieval operations.

Additionally, the application's database upgrade process was redesigned to support non-destructive schema evolution. Rather than deleting and recreating tables when the schema changes, version-specific migrations now apply incremental changes (using ALTER) while preserving existing user data. This approach more closely reflects professional database management practices used in production environments.

These enhancements significantly improved the security, reliability, and scalability of the application's database layer while preserving existing functionality.

## Course Outcomes Addressed

This enhancement primarily supports Outcome 5:

### Outcome 5:

Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources.

The implementation of BCrypt password hashing directly supports secure credential management and protects sensitive user information from exposure within the database. Replacing plaintext password storage demonstrates the application of industry-standard security practices while improving the overall protection of user data. Removing hardcoded credentials and enforcing ownership relationships further strengthened the security posture of the application.

This enhancement also supports Outcome 4:

### Outcome 4:

Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals.

The enhancement required the use of SQLite database design principles, schema migration techniques, indexing strategies, foreign key relationships, authentication mechanisms, and database performance optimization. These improvements demonstrate professional database development practices that improve both functionality and maintainability.

Additionally, this enhancement supports Outcome 3:

### Outcome 3:

Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution.

The redesign of the database schema required evaluating weaknesses in the original implementation and selecting appropriate solutions to improve data integrity, security, and performance. Decisions involving indexing, schema migrations, foreign-key relationships, and credential storage required balancing usability, maintainability, and security concerns while preserving application functionality.

The enhancement successfully addressed the outcomes identified during Module One, and no significant revisions to the original outcome coverage plan are required.

## Reflection on the Enhancement Process

This enhancement provided valuable experience working with database design and security concepts within an existing software application. Rather than simply storing and retrieving information, I learned how database architecture decisions can significantly affect application security, performance, and maintainability.

One of the most important lessons involved secure credential management. The original application stored passwords as plaintext values, which exposed significant security risks if the database were accessed by unauthorized users. Implementing BCrypt password hashing demonstrated the importance of protecting sensitive data at rest and reinforced the value of incorporating security considerations during software development rather than treating security as an afterthought.

Another important lesson involved database performance optimization. Adding indexes to commonly queried fields highlighted how database structure can influence retrieval efficiency. While the dataset within the application is relatively small, implementing indexes demonstrated techniques commonly used in larger production systems to improve scalability and query performance.

The enhancement process also reinforced the importance of data integrity. Implementing and enforcing foreign key relationships ensured that events and alerts remained associated with valid user records. This improved the overall reliability of the application while providing practical experience with relational database design concepts.

A significant challenge involved redesigning the database upgrade process. The original implementation relied on dropping and recreating tables whenever the schema changed, which resulted in data loss during upgrades. Converting the upgrade process to a non-destructive migration strategy required careful planning to ensure that schema changes could be applied incrementally while preserving existing user information. This experience provided valuable insight into challenges commonly encountered when maintaining software systems over time.

Another challenge involved integrating BCrypt authentication while maintaining compatibility with the existing registration and login workflow. Updating credential storage and verification required modifications across multiple components of the application while ensuring that the user experience remained unchanged. Testing and validating these changes strengthened my understanding of secure authentication design and database-backed user management.

Overall, this enhancement improved both the quality of the application and my understanding of database design and security practices. The experience reinforced the importance of secure data storage, efficient data retrieval, relational integrity, and maintainable schema management. Through this process, I gained practical experience applying professional database techniques to an existing software project while strengthening my ability to design and improve secure, reliable data-driven systems.
