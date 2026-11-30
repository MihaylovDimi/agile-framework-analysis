# Framework Analysis: Scrum, DSDM, FDD and Crystal

## Task 1: Capability Matrix

| Dimension | Scrum | DSDM | FDD | Crystal |
|-----------|-------|------|-----|---------|
| Primary Focus | Management: roles, events and project tracking | Business value delivered on time and within budget; fixed deadlines and governance | Delivering working features; result-oriented and structured | People, team dynamics and communication |
| Planning Resolution | Sprints of 1 to 4 weeks; scope is fixed once the Sprint starts | Timeboxes of fixed length; scope is flexible and set by MoSCoW priority | Plan by feature; each feature takes no more than two weeks | Frequent delivery; the level of process depends on the chosen Crystal colour |
| Suitability for Team Size | Small teams of about 3 to 10 people | Corporate and government projects with fixed deadlines | Large teams (50+) organised into feature teams led by Chief Programmers | Any size: Crystal Clear for small teams, Crystal Orange for larger teams |

Source: Week 8 lecture slides; Martin (2013).

## Task 2: Timeboxing vs Sprints

1. **Scope and flexibility.** In Scrum, the team selects work from the Product Backlog during Sprint Planning. The scope can be adjusted during the Sprint as long as the Sprint Goal is not affected, so in Scrum the Sprint Goal is the fixed commitment. In DSDM, the duration of the Timebox is fixed, but the scope is flexible, and quality is never compromised to meet the deadline.

2. **Unfinished work.** In Scrum, if a requirement is not completed during the Sprint, it returns to the Product Backlog and may be selected for a future Sprint. In DSDM, lower-priority requirements can be dropped during the Timebox to allow the team to concentrate on delivering essential requirements on time.

3. **Prioritisation.** In Scrum, the Product Owner orders the Product Backlog based on factors such as business value, without mandatory priority categories. DSDM uses the MoSCoW technique, which divides requirements into Must have, Should have, Could have and Won't have for now. For example, adding tasks to a list could be a Must have requirement, while a search feature could be a Could have requirement that can be dropped if time is limited.

Sources: Week 8 lecture slides; Schwaber and Sutherland (2020).


## Task 3: Scenario Evaluation

**Risk 1: Fixed deadline and changing requirements.** One of the main risks in this scenario is meeting the government deadline while requirements continue to change during testing. Although Scrum allows changes to the Product Backlog and adjustments to the Sprint scope, it does not provide a specific prioritisation technique to protect the overall project deadline. As new requirements are added, the amount of work may grow beyond what the 20 developers can complete in the available time. This could result in missing the regulatory deadline or putting pressure on developers to work faster, potentially affecting the quality and safety of the software.

## Task 4: Strategy Pitch

For this project, I would choose DSDM because the government deadline is fixed and the requirements are expected to change during development. DSDM is designed for projects where time and cost are fixed, but the scope can be adjusted. Through Timeboxing, the team can deliver essential functionality within the available time. This is particularly important for medical ventilator software, where missing the regulatory deadline could have serious consequences for the organisation.

MoSCoW prioritisation allows the team to manage changing requirements throughout development. For example, pressure and oxygen control and emergency alarms would be classified as Must have requirements, while visual interface improvements or report exports could be classified as Could have. Priorities are reviewed at the beginning of each Timebox. A medical specialist acting as the Business Ambassador would work closely with the developers to help identify essential requirements.

Two important DSDM principles are "Never compromise quality" and "Demonstrate control". The first protects software safety, while the second supports the documentation needed for regulatory compliance. However, I would also introduce technical practices from Extreme Programming (XP), including TDD, acceptance tests written with the Business Ambassador, pair programming and refactoring. TDD would act as a backstop against regression errors. This approach supports Agile Principle 9: "Continuous attention to technical excellence and good design enhances agility." These practices would help the team manage changes without compromising patient safety.

Although FDD provides a useful structure for large teams such as this team of 20 developers, it does not offer the same built-in approach to protecting fixed deadlines through flexible scope. In this scenario, meeting the regulatory deadline and maintaining software safety are more important than the size of the development team. Therefore, I believe DSDM combined with XP practices is the most suitable approach. It provides flexibility to manage changing requirements while maintaining quality, protecting the deadline and supporting the production of evidence required for regulatory approval.

Sources: Week 8 lecture slides; Beck et al. (2001); Agile Business Consortium (2014).

**Risk 2: Safety and regulatory compliance.** As the software controls a medical ventilator, a single defect could put patients' lives at risk, which places the project at the highest level of criticality, Loss of Life. Scrum provides a framework for managing development but does not prescribe specific technical practices such as TDD, acceptance testing or pair programming. It also does not define the level of documentation and requirements traceability needed to demonstrate compliance with medical device regulations. Without additional engineering practices and proper documentation, the team could deliver software with undetected defects or fail to provide enough evidence of its safety when seeking regulatory approval.

Sources: Week 8 lecture slides; Schwaber and Sutherland (2020).

## Task 5: People over Process

Martin (2013) states that people, not process or technology, are the first-order effect on a project's outcome. I believe DSDM supports people rather than simply imposing a process. Its principles "Collaborate" and "Communicate continuously and clearly" encourage regular communication between developers and the Business Ambassador. In the ventilator project, developers and medical specialists would work together to agree on MoSCoW priorities. Within each Timebox, the team decides how to complete the work rather than being told how to do it. Pair programming would also help developers share their knowledge and reduce dependency on individual team members. This encourages the development of a gelled team based on trust and cooperation.

## Reflection Questions

### 1. Framework Flexibility

Knowing only one Agile framework can lead to applying the same approach to every project, regardless of its requirements. From today's analysis, I understood that standard Scrum might not be sufficient for a safety-critical project with a fixed regulatory deadline. A framework with too many processes can waste time on a small project, while an approach with insufficient controls can increase the risk of defects in a high-risk project. I believe a software engineer should understand different frameworks and select an approach based on team size, project complexity, risk and deadlines.

### 2. Safety Criticality

DSDM provides additional protection for quality through its principle "Never compromise quality". If time becomes limited, lower-priority requirements can be removed instead of reducing testing. MoSCoW helps protect essential safety requirements, while the principle "Demonstrate control" supports progress monitoring and regulatory evidence. FDD also supports quality through design and code inspections during its Design by Feature and Build by Feature stages. Although Scrum has a Definition of Done, it does not prescribe specific engineering practices. For high-risk projects, I would combine DSDM with technical practices such as TDD and pair programming.

### 3. Sustainable Pace

Choosing the wrong framework can negatively affect the team's working pace. Too many meetings and unnecessary documentation can slow down development, while poor scope management can lead to overtime before a deadline. Without good technical practices, the code can become rigid and fragile, making developers afraid to introduce changes. Agile Principle 8 states: "Agile processes promote sustainable development. The sponsors, developers, and users should be able to maintain a constant pace indefinitely." I believe that selecting a suitable framework and using realistic estimates based on team velocity can help prevent excessive commitments and burnout.

Sources: Week 8 lecture slides; Martin (2013); Beck et al. (2001); Agile Business Consortium (2014); Schwaber and Sutherland (2020).
