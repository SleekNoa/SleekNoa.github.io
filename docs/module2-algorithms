# CS 499 Milestone Three

## Enhancement Two: Algorithms and Data Structure

Noah Medulan  
Southern New Hampshire University  
CS 499: Computer Science Capstone  
Dr. Jeff Sanford  
November 27, 2026  

## Artifact Description

The artifact selected for this enhancement is the HotSpot Android mobile application originally developed in CS 360: Mobile Architecture and Programming. The application was designed to help users discover local events, manage event attendance, receive notifications, and interact with community activities. The project was originally created during the mobile application development course and demonstrates the development of a complete Android application using Java, SQLite, RecyclerViews, Activities, and Android navigation components.

For this enhancement, the application was modified to improve its use of algorithms and data structures by introducing user-scoped data retrieval, event searching, event sorting, and alert prioritization capabilities. These additions expanded the application's processing logic while improving the user experience and organization of stored data.

## Justification for Inclusion in the ePortfolio

I selected this artifact because it provided an excellent opportunity to demonstrate practical applications of algorithms and data structures within an existing mobile application. While the original application successfully stored and displayed event information, it lacked meaningful processing of the data once it had been retrieved. Events were loaded without user-specific filtering, no search functionality existed, and alerts were displayed without prioritization.

To improve the application, I implemented several enhancements focused on searching, sorting, filtering, and data organization.

### Specific Enhancements Included:

- Implementing user-scoped event retrieval based on the authenticated user session
- Creating a keyword search algorithm for event titles and descriptions
- Adding real-time event filtering using Android TextWatcher functionality
- Sorting search results by event date
- Implementing a prioritized alert retrieval algorithm
- Displaying unread and high-priority alerts before lower-priority alerts
- Adding dynamic user feedback when no search results are found
- Enhancing the user interface to support search visibility and filtering functionality
- Resolving custom header interaction issues caused by system-bar overlap through Android window inset handling

The event search enhancement retrieves only the current user's events, performs keyword matching across multiple data fields, stores matching results in a filtered collection, and sorts the results before displaying them in a RecyclerView. This process demonstrates the use of collections, iteration, filtering algorithms, sorting logic, and efficient data presentation.

Additionally, alert retrieval was enhanced through prioritization logic that considers both alert status and urgency. Rather than displaying alerts in an arbitrary order, the application now presents the most relevant alerts first, improving usability and demonstrating algorithmic data processing.

These enhancements significantly increased the complexity of the application's data handling capabilities while maintaining efficient performance for mobile devices.

## Course Outcomes Addressed

This enhancement primarily supports Outcome 3:

### Outcome 3:
Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution.

The search and alert prioritization enhancements demonstrate several algorithmic concepts including linear searching, collection filtering, sorting operations, user-based data scoping, and prioritized data presentation. Designing these enhancements required evaluating the existing application, identifying limitations, and implementing solutions that improved both functionality and data organization.

The event search implementation demonstrates the practical application of algorithmic principles by iterating through collections, selecting matching records, organizing results, and updating the user interface dynamically as input changes.

This enhancement also supports Outcome 4:

### Outcome 4:
Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals.

The enhancement required the use of Android development tools, RecyclerViews, SQLite data management, TextWatchers, service-layer architecture, and collection processing techniques. User-specific event retrieval and alert prioritization provide direct value by ensuring users receive personalized and relevant information.

The implementation of dynamic search functionality and prioritized alert presentation demonstrates how software engineering tools and practices can be used to improve application usability and overall user experience.

The enhancement successfully addressed the outcomes identified during Module One, and no significant revisions to the original outcome coverage plan are required.

## Reflection on the Enhancement Process

This enhancement provided valuable experience applying algorithmic concepts within a real-world software application. Rather than implementing algorithms in isolation, I was able to integrate searching, filtering, sorting, and prioritization functionality into an existing mobile application where the results directly improved the user experience.

One of the most valuable lessons I learned involved balancing functionality and performance. The event search feature required retrieving user-specific records, filtering those records using keyword matching, and sorting results before displaying them. Implementing these features reinforced the importance of selecting appropriate data structures and organizing algorithms in a way that remains responsive on a mobile device.

Another important lesson involved the relationship between software functionality and user interface design. During implementation, a significant challenge emerged after migrating the application to a custom NoActionBar theme. Interactive controls within the application's custom header became difficult to access because parts of the interface were being rendered beneath the Android system bar area. Diagnosing this issue required debugging touch interactions, analyzing layout positioning, and implementing window inset handling to correctly position interface elements. This experience demonstrated that algorithmic enhancements often require consideration of the surrounding software environment to function correctly.

Implementing real-time search functionality also highlighted the importance of user feedback. Adding dynamic filtering and no-results notifications improved usability while reinforcing the connection between backend processing logic and frontend presentation.

A further challenge involved extending the alert system to support prioritization while maintaining compatibility with the existing architecture. This required modifying data retrieval logic and introducing additional sorting behavior without negatively impacting existing functionality. Working through these challenges strengthened my problem-solving skills and improved my understanding of how algorithms can be integrated into larger software systems.

Overall, this enhancement improved both the quality of the application and my understanding of practical algorithm implementation. The experience reinforced the importance of efficient data processing, thoughtful application design, and user-centered development. Through this process, I gained valuable experience applying searching, sorting, filtering, and prioritization techniques within an existing software project while strengthening my ability to evaluate and improve complex computing solutions.
