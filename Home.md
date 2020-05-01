## Links
We're using the [Gluon Scenebuilder program](https://gluonhq.com/products/scene-builder/) to design the UI (fxml files).

Here's the [Google Doc for the SRD (Software Requirements Document)](https://docs.google.com/document/d/1pl3nU8S6r2SZKk3PKd1Rgn2KnUBcRXLvNyOif2U1RzQ/edit?usp=sharing).

[wireframe](https://www.lucidchart.com/invitations/accept/074b350b-48fb-42b6-940e-7f14244219cc)(finished)

~This looks like it'll make calendar integration a lot easier. [CalendarFX framework](https://github.com/dlsc-software-consulting-gmbh/CalendarFX).~ We're rolling our own calendar.

[Architecture Diagram](https://www.lucidchart.com/invitations/accept/36838c50-c42e-414a-90e6-da964b0e75be)

[Use Case Diagram](https://www.lucidchart.com/invitations/accept/4f9e38ce-e98a-49d9-882e-9eb5b17c664b) and
[Use Case Diagram scenarios](https://docs.google.com/document/d/1xtxbO4KQzizczFGh24KzzU8nmA7U9t0bmvxGRTTG73c/edit?usp=sharing)

[Fully free Alternative to LucidCharts if needed](https://www.diagrams.net/)

## Project Todo List:
- UML (we can make this at the end with the [easyUML](http://plugins.netbeans.org/plugin/55435/easyuml) NetBeans plugin)
- Use Case Diagram's
- ~Wireframe~ (Finished and added to project files)
- SRD
- Read rubric or whatever Quigley's notes are on the project to make sure this list is complete
- add SRD, etc. to repository
- Architecture diagram

## Software Todo List:
- Divide CoursesController Class into separate Controller and View Classes
- Most likely too difficult ~Fix issue where courses with different meeting times on different days will only display one of the meeting times (e.g. CSC 130 and ENS 382)~
- finish with the style guide (comment all methods, check for correct parameter _names, double check access modifiers)
- check for unused methods
## Done
- ~Add back arrow/button in schedule generator view~
- ~allow user to add multiple sections to the schedule~
- ~integrate an external API for the project requirements~ 
- ~add Adapter and update calls to Translator in CoursesController to call the Adapter instead~
- ~update Translator to create course/section/semester objects~
- ~update Registration view (also consider changing the initial view to show the scheduling window)~
- ~make up and down arrow keys scroll the course results while typing in the search bar~ too hard
- ~improve aesthetics of select_course.fxml~
- ~improve user experience (intuitiveness) of select_course.fxml~
- ~check Spring 2020 semester and make sure we have the full courselist (no Spanish courses?)~
