# Software Requirement Specification
https://github.com/HORACEYOUNG/8Pax_CZ3003GroupProject/blob/master/SRS%20Final%20(With%20IEEE%20template)/SRS.docx
# Use Case Diagram
![](https://github.com/HORACEYOUNG/8Pax_CZ3003GroupProject/blob/master/Images/Use%20Case%20Diagram.jpg)
# Use Case Description
https://github.com/HORACEYOUNG/8Pax_CZ3003GroupProject/blob/master/Use%20Case%20Diagram%20and%20Description/Use%20Case%20Description%200.0.3.docx
# ER Diagram
![](https://github.com/HORACEYOUNG/8Pax_CZ3003GroupProject/blob/master/Data%20Flow%20Diagram%20%26%20ER%20Diagram/3003%20ER%20diagram.png)
# Data Flow Diagram
![](https://github.com/HORACEYOUNG/8Pax_CZ3003GroupProject/blob/master/Data%20Flow%20Diagram%20%26%20ER%20Diagram/Data%20flow%20diagram.png)
# Rationale for Candidate Architecture Selection
The candidate architecture was selected by quickly narrowing down the number of candidates to two by discussion of which could potentially be a good fit for the CMS, the two styles remaining after this procedure was Data Flow and Implicit Invocation. These two candidates was evaluated in greater detail by creating a table of the quality attributes deemed most important to the CMS and grading them with either a + or - sign. The resulting table can be seen below.

![](https://github.com/HORACEYOUNG/8Pax_CZ3003GroupProject/blob/master/Images/Screen%20Shot%202018-09-23%20at%201.57.52%20PM.png)

### Reasoning Behind the Table
Reliability:
Reliability has been selected as the main quality attribute of the system meaning it is of utmost importance when selecting the architecture. If an error occurs in a processing element of a data flow system this will affect all the following ones in the flow, meaning that the entire system might malfunction. In contrast, if a component (other than the message manager) fails in an implicit invocation system, it will most likely not affect other components since they function independently making it favourable from a reliability perspective.

Reusability:
Since many similar services must be supported by the system (multiple hazards, social medias) having reusable components will drastically lower the cost of development. Both data flow and implicit invocation supports this since they provide loosely coupled components which are not tied to a specific input source or output destination.

Flexibility:
Flexibility is an important quality attribute since new crises might become relevant or new social medias the norm, and the CMS must be able to easily adapt to these new conditions and stay relevant. Fortunately both data flow and implicit invocation allows for easy integration of new components or replacement of existing ones. In the case of implicit invocation, new subscribers of events could even be added during runtime meaning lesser downtime of the system.

Interactivity:
Since the CMS will contain a GUI, it is important that the selected architecture is suitable to handle user interactivity. Use of the GUI can easily be modeled as events being triggered, while a data flow architecture is more suitable for simple data processing applications. This means that implicit invocation is again favourable.

### Selected Candidate
From the above reasoning, it is clear that the implicit invocation architecture style is better suited for the CMS than a data flow one. Implicit invocation does still come with disadvantages though which the project team is aware of. These include code that is not easily maintainable since it can be difficult to track asynchronous chains of events and dependencies that are not explicit. Correctness and confidence that a component receives a published message are also potential issues of the architecture style.