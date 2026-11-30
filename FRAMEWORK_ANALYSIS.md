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

**Risk 2: Safety and regulatory compliance.** As the software controls a medical ventilator, a single defect could put patients' lives at risk, which places the project at the highest level of criticality, Loss of Life. Scrum provides a framework for managing development but does not prescribe specific technical practices such as TDD, acceptance testing or pair programming. It also does not define the level of documentation and requirements traceability needed to demonstrate compliance with medical device regulations. Without additional engineering practices and proper documentation, the team could deliver software with undetected defects or fail to provide enough evidence of its safety when seeking regulatory approval.

Sources: Week 8 lecture slides; Schwaber and Sutherland (2020).
