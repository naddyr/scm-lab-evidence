\# Reflection



\## Q1. How do Issues and pull requests together support change control?



An Issue records why a change is needed and what needs to be done. A pull request links the proposed change to the Issue and shows the files and commits involved. It also allows team members to review and discuss the changes before merging. This makes the change easier to track from request to completion.



\## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The conflict happened because branch-a and branch-b changed the same line in `conflict-demo.md` differently. One branch changed the deployment target to staging, while the other changed it to production. Git could not automatically decide which version to keep. A team can reduce conflicts by communicating, dividing work clearly, and regularly merging or pulling the latest changes.



\## Q3. What would be lost if people merged straight into main without a pull request?



The team would lose the opportunity to review changes before they are added to the main branch. Mistakes or problems might go unnoticed without feedback from other team members. There would also be less discussion and documentation about why a change was made. This makes it harder to maintain quality and track changes.

