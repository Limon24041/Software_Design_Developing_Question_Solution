# Software Engineering Assignment
## Short Questions and Answers

**Course:** Software Engineering  
**Total Marks:** 40  
**Duration:** 1 Hour  
**Total Questions:** 10  
**Marks per Question:** 4  

---



# Q1. Software Processes

### (a) What is a software process? Name the four fundamental process activities and three generic software process models. (2 Marks)

**Answer:**

A software process is a set of related activities used to develop and deliver a software system.

The four fundamental activities are:

1. **Software Specification:** Defining system requirements.
2. **Software Development:** Designing and implementing the system.
3. **Software Validation:** Checking whether the system meets requirements.
4. **Software Evolution:** Modifying the system according to changing needs.

Three generic software process models are:

- Waterfall Model
- Incremental Development
- Integration and Configuration

### (b) Explain the waterfall model, incremental development, and integration and configuration. Compare their strengths and weaknesses. (2 Marks)

**Answer:**

**1. Waterfall Model:** It is a sequential development model where requirements, design, implementation, testing and maintenance are completed in separate phases.

- **Strength:** Easy to manage and suitable for projects with stable requirements.
- **Weakness:** Difficult to accommodate changing requirements.

**2. Incremental Development:** Software is developed and delivered in small increments. Each version is improved using customer feedback.

- **Strength:** Early delivery and easy requirement changes.
- **Weakness:** System structure may become poor over time.

**3. Integration and Configuration:** Software is developed by reusing and integrating existing components or systems.

- **Strength:** Reduces development cost and time.
- **Weakness:** The final system may not fully satisfy customer requirements.

---

# Q2. Agile Software Development

### (a) Why did agile methods emerge? State the characteristics and principles of agile development. (2 Marks)

**Answer:**

Agile methods emerged because business requirements change frequently. Traditional development methods are often too slow to handle these changes.

**Characteristics of Agile:**

1. Development activities are interleaved.
2. Software is delivered in small increments.
3. Customers participate throughout development.
4. Frequent testing and feedback are used.

**Principles of Agile:**

- Customer Involvement
- Embrace Change
- Incremental Delivery
- Maintain Simplicity
- People over Processes

### (b) Explain how Scrum organizes an agile project, including its roles, sprint cycle and benefits. (2 Marks)

**Answer:**

Scrum is an agile framework used to manage software development through short iterations called sprints.

**Main Roles and Terms:**

1. **Product Owner:** Prioritizes project requirements.
2. **ScrumMaster:** Ensures the Scrum process is followed.
3. **Development Team:** Develops the software.
4. **Product Backlog:** List of all required tasks.
5. **Sprint:** A development cycle, usually 2–4 weeks.

**Sprint Cycle:**

1. Product backlog is prioritized.
2. Team selects tasks for the sprint.
3. Development work begins.
4. Daily Scrum meetings track progress.
5. Sprint review evaluates the completed work.

**Benefits:**

- Faster software delivery.
- Better communication.
- Easy handling of changing requirements.
- Continuous customer feedback.

---

# Q3. Requirements Engineering

### (a) Define requirements and requirements engineering. Distinguish between user and system requirements, and functional and non-functional requirements. (2 Marks)

**Answer:**

A requirement describes a service that a system should provide or a constraint on its operation.

Requirements Engineering (RE) is the process of discovering, analyzing, documenting and validating system requirements.

**User vs. System Requirements:**

| User Requirements | System Requirements |
|---|---|
| High-level description | Detailed description |
| Written for customers and users | Written for developers |
| Easy to understand | More technical and specific |

**Functional Requirements:** Describe what the system should do.

Example: A student can log in using an ID and password.

**Non-functional Requirements:** Describe constraints on system operation, such as performance, security and reliability.

Example: The system should respond within two seconds.

### (b) Explain the main activities of the requirements engineering process and why requirements change. (2 Marks)

**Answer:**

The main activities of Requirements Engineering are:

1. **Requirements Elicitation and Analysis:** Collecting and analyzing requirements from stakeholders.
2. **Requirements Specification:** Documenting requirements in a structured form.
3. **Requirements Validation:** Checking whether requirements are correct, complete, consistent and realistic.

**Why Requirements Change:**

- Customer needs may change.
- Business environments may change.
- New technologies may become available.
- Different stakeholders may have conflicting requirements.
- New laws and regulations may introduce new requirements.

---

# Q4. System Modeling with UML

### (a) What is a system model? State the four modeling perspectives and name five UML diagram types. (2 Marks)

**Answer:**

A system model is an abstract representation of a software system that describes different aspects of the system.

**Four Modeling Perspectives:**

1. **External:** Shows the system's environment.
2. **Interaction:** Shows interactions between system components and users.
3. **Structural:** Shows the organization of the system.
4. **Behavioral:** Shows the dynamic behavior of the system.

**Five UML Diagram Types:**

1. Activity Diagram
2. Use Case Diagram
3. Sequence Diagram
4. Class Diagram
5. State Diagram

### (b) Explain use case, sequence, class and state diagrams using the Mentcare and microwave oven examples. Draw each diagram. (2 Marks)

**Answer:**

1. **Use Case Diagram:** Shows interactions between users (actors) and the system. In Mentcare, a medical receptionist can view patient information.

2. **Sequence Diagram:** Shows the sequence of interactions between objects over time. In Mentcare, it shows how a receptionist requests patient information from the database.

3. **Class Diagram:** Represents classes, attributes, methods and relationships between classes. In Mentcare, Patient, Doctor and Consultation can be represented as classes.

4. **State Diagram:** Shows different states of a system and transitions caused by events. A microwave oven may have Waiting, Cooking and Finished states.

**1. Use Case Diagram**

```text
   Receptionist
        |
        |
  (View Patient Info)
        |
     Mentcare
```

**2. Sequence Diagram**

```text
Receptionist   Form      Database
     |           |           |
     |---------->|           |
     |           |---------->|
     |           |<----------|
     |<----------|           |
```

**3. Class Diagram**

```text
+----------------+
|    Patient     |
+----------------+
| patientID      |
| name           |
+----------------+
| viewInfo()     |
+----------------+
        |
        |
+----------------+
| Consultation   |
+----------------+
| date           |
| notes          |
+----------------+
```

**4. State Diagram**

```text
 [Waiting]
     |
   Start
     |
  [Cooking]
     |
    Time Up
     |
  [Finished]
```

---

# Q5. Architectural Design

### (a) What is software architecture and why is it important? List the architectural views used to describe a system. (2 Marks)

**Answer:**

Software architecture describes the overall structure and organization of a software system, including its components and their relationships.

**Importance:**

1. Improves communication among stakeholders.
2. Helps analyze system requirements.
3. Supports software reuse.
4. Influences performance, security and maintainability.

**Architectural Views (4+1 Model):**

1. Logical View
2. Process View
3. Development View
4. Physical View
5. Use Case View

### (b) Explain how non-functional requirements influence architectural design. Describe MVC, Layered, Repository and Client-Server patterns with diagrams. (2 Marks)

**Answer:**

Non-functional requirements influence architectural design in different ways:

- **Performance:** Reduces communication between components.
- **Security:** Uses layered protection.
- **Availability:** Uses redundant components.
- **Maintainability:** Uses independent components.
- **Safety:** Separates safety-critical operations.

**Four Architectural Patterns:**

**1. MVC (Model-View-Controller):** Separates data, user interface and user interaction.

```text
Controller
    |
    v
  Model
    |
    v
   View
```

**2. Layered Architecture:** Organizes the system into different layers, where each layer provides services to the layer above.

```text
+----------------+
| Presentation
