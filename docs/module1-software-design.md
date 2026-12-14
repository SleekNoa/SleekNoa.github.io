# CS 499 Milestone One


## Enhancement Two: Algorithms and Data Structure

Noah Medulan  
Southern New Hampshire University  
CS 499: Computer Science Capstone  
Dr. Jeff Sanford  
November 22, 2026  

## Artifact Description

The artifact selected for this enhancement is the HotSpot Android mobile application originally developed in CS 360: Mobile Architecture and Programming. The application was designed to help users discover local events, manage event attendance, receive notifications, and interact with community activities. The project was originally created during the mobile application development course and demonstrates the development of a complete Android application using Java, SQLite, RecyclerViews, Activities, and Android navigation components.

For this enhancement, the application was modified to improve its software architecture, maintainability, and scalability while preserving existing functionality.

## Justification for Inclusion in the ePortfolio

I selected this artifact because it demonstrates several software engineering concepts that are important in professional application development. Unlike smaller programming assignments, the HotSpot application contains multiple interacting components including user authentication, session management, event management, database persistence, and notification functionality.

The original implementation relied heavily on direct database access through a single database helper class. While functional, this approach created tight coupling between the user interface and data access layers. As the application grows, this design becomes difficult to maintain and extend.

To improve the design, I implemented a layered architecture using repository and service patterns. New repository classes were created to manage user, event, and alert data operations, while service classes were introduced to handle higher-level business logic. A SessionManager component was added to manage login persistence and user session information. Event ownership relationships were also added to improve data organization and support future expansion of the application.

### Specific enhancements included:

- Creating UserRepository, EventRepository, and AlertRepository classes
- Creating AuthService, EventService, and AlertService classes
- Implementing SessionManager for user session persistence
- Refactoring LoginActivity to remove direct database interaction
- Refactoring MainActivity and CalendarActivity to utilize service layers
- Refactoring AlertsActivity to eliminate hardcoded user references
- Refactoring EventsAdapter to use callback interfaces instead of database access
- Adding event ownership through user identifiers
- Improving separation of concerns throughout the application

These enhancements demonstrate software engineering practices commonly used in professional application development and significantly improve the maintainability and scalability of the codebase.

## Course Outcomes Addressed

This enhancement primarily supports Outcome 4:

### Outcome 4:

Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals.

The introduction of repository and service layers reflects industry-standard software engineering patterns used to improve maintainability and support future application growth.

This enhancement also supports Outcome 3:

### Outcome 3:

Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution.

During the enhancement process, I evaluated weaknesses in the original architecture and redesigned important portions of the application using software engineering best practices. The addition of repository and service layers improved the application's organization and reduced dependencies between system components, making the solution easier to modify and extend.

The enhancement additionally contributes to Outcome 5:

### Outcome 5:

Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources.

The implementation of session management and improved authentication organization contributes to a more secure design and establishes a stronger foundation for future security improvements. Separating authentication logic from the user interface also improves maintainability and reduces the likelihood of introducing security-related issues when extending the application.

The enhancement successfully addressed the outcomes identified during Module One, and no significant revisions to the original outcome coverage plan are required.

## Reflection on the Enhancement Process

The enhancement process provided valuable experience in improving an existing software application rather than creating a new project from scratch. I learned that software engineering involves more than building features; it also requires designing systems that are maintainable, scalable, and easier to understand for future developers.

One of the most valuable lessons I learned was the importance of separation of concerns. In the original implementation, many activities directly managed database operations. While this approach works in smaller projects, it becomes increasingly difficult to maintain as applications grow. Implementing repository and service layers demonstrated how responsibilities can be divided into smaller, more focused components. This design improves readability, maintainability, and testability while making future enhancements easier to implement.

Another important lesson involved system architecture. Refactoring existing code required understanding how different components interacted with one another before making changes. Small modifications often impacted multiple areas of the application, reinforcing the importance of thoughtful design, dependency management, and testing throughout the development process.

A significant challenge was ensuring that architectural improvements did not break existing functionality. As classes were refactored and dependencies were moved into repositories and services, I needed to verify that authentication, event management, alerts, session persistence, and navigation workflows continued functioning correctly. Troubleshooting compilation issues and dependency changes strengthened my debugging and problem-solving skills while improving my understanding of Android application architecture.

Overall, this enhancement improved both the quality of the application and my understanding of professional software engineering practices. The experience provided insight into architectural design decisions commonly used in industry environments and demonstrated the value of designing software systems that can evolve as requirements change. Through this process, I gained practical experience applying software engineering principles to an existing codebase and strengthened my ability to evaluate, refactor, and improve complex applications.
