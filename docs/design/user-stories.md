# User Stories
Overview of user stories in this project, labelled according to the MoSCoW framework:
- M: Must have for the MVP. 
- S: Should have if capacity permits. 
- C: Could have. 
- W: Will not have in this MVP.

| ID       | As a…                | I want…                                                                            | So that…                                                               | Priority |
| -------- | -------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | -------- |
| [US-01](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-01%20%C2%B7%20Course%20setup.png)    | Professor            | To create a named module from an obvious “Add module” action                       | I can set up my course structure without searching through menus       | M        |
| [US–02](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-02%20%C2%B7%20Content%20management.png)    | Professor            | To add documents, videos, links, quizzes, and assignments directly within a module | Related learning materials stay together                               | M        |
| [US-03](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-03%20%C2%B7%20Access%20%26%20availability.png)    | Professor            | To set content availability and preview the course as a student                    | I can identify access problems before class                            | M        |
| [US-04](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-04%20%C2%B7%20Student%20course%20navigation.png)    | Student              | To find related materials and activities together in a consistent module layout    | I can find resources without guessing where each professor placed them | M        |
| [US-05](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-05%20%C2%B7%20Platform%20navigation%20%26%20course%20switching.png)    | Student or professor | To move clearly between the dashboard and my courses                               | I can switch courses without losing my way                             | M        |
| [US-06](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-06%20%C2%B7%20Deadlines%20%26%20planning.png)    | Student              | To see upcoming activities and deadlines in date order                             | I can plan my work and avoid missing submissions                       | M        |
| [US-07](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-07%20%C2%B7%20Grades%20%26%20progress.png)    | Student              | To see my current grade and each released assessment’s contribution                | I can understand my academic progress                                  | S        |
| [US-08](https://github.com/donnalay/digt1161_teamproject-felinefine/blob/main/docs/design/Wireframes/US-08%20%C2%B7%20Reorder%20module%20content.png)    | Professor            | To reorganize content within a module                                              | I can adjust the learning sequence as the course develops              | S        |

### Acceptance Criteria: Given/When/Then
These criteria describe the intended experience. In the Figma prototype, predefined screens and sample data demonstrate outcomes; they do not establish that backend operations work.

| ID      | Story | Acceptance criterion                                                                                                                                                                            |
| ------- | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-01.1 | US-01 | Given I am on a professor course page, when I select “Add module” in the sidebar, then a clearly labelled module-name field and create/cancel actions appear.                                   |
| AC-01.2 | US-01 | Given I have entered a valid module name, when I select “Create module,” then the new module appears in the sidebar and course page, and its page offers “Add content.”                         |
| AC-01.3 | US-01 | Given the module name is blank, when I attempt to create it, then I see “Enter a module name” and remain in the creation flow.                                                                  |
| AC-02.1 | US-02 | Given I am on a module page, when I select “Add content,” then I can choose a document, video, link, quiz, or assignment.                                                                       |
| AC-02.2 | US-02 | Given I have selected a content type and supplied its required details, when I save, then the item appears within that module using the shared content layout.                                  |
| AC-02.3 | US-02 | Given required details are missing or invalid, when I attempt to save, then the relevant fields show specific guidance and retain the information already entered.                              |
| AC-03.1 | US-03 | Given I am configuring content, when I choose its availability, then I can distinguish available, hidden, and scheduled content through text labels and supporting visual cues.                 |
| AC-03.2 | US-03 | Given I select “Preview as student,” when the preview opens, then I see the student layout and can check which items are accessible; any shown unavailable item includes its reason.            |
| AC-03.3 | US-03 | Given I am in preview mode, when I select “Exit preview,” then I return to the professor view of the same course.                                                                               |
| AC-04.1 | US-04 | Given I open a course, when I select a module, then its related resources and activities appear together with clear type labels and prominent lecture links.                                    |
| AC-04.2 | US-04 | Given a resource is available, when I select its link, then its corresponding prototype resource screen or clearly identified sample destination opens.                                         |
| AC-05.1 | US-05 | Given I am on a dashboard or course screen, when I use the platform navigation, then I can reach the dashboard and choose another course.                                                       |
| AC-05.2 | US-05 | Given I switch courses, when the destination opens, then the course name and active navigation state clearly identify my location.                                                              |
| AC-06.1 | US-06 | Given I open my dashboard, when I view upcoming work, then activities are listed in due-date order with each activity’s course name and due date.                                               |
| AC-06.2 | US-06 | Given I select an upcoming activity, when its details open, then I can see the due date and access its related course item.                                                                     |
| AC-07.1 | US-07 | Given I open a course’s Grades section, when released grades are present, then I see a sample current grade based on graded work released so far and each assessment’s contribution.            |
| AC-07.2 | US-07 | Given the prototype demonstrates a newly released grade, when I open the corresponding updated grade screen, then the assessment and overall grade are consistent with the sample grading data. |
| AC-08.1 | US-08 | Given a module contains multiple items, when I use a reorder control, then I can change their sequence.                                                                                         |
| AC-08.2 | US-08 | Given I save a revised sequence, when I preview the module as a student, then the same sequence appears.                                                                                        |
