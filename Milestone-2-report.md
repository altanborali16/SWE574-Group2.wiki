# SWE574 Customer Milestone 2 Deliverables

## Date
- **Pre-release of the software:** 24.11.2024, 22:00
- **Report date:** 28.12.2024, 23:59

## Report Name
- customer_m2_group2.md

## Submission
- Report is committed to the group’s repository under the `reports` folder.
- A cover letter on Moodle is submitted (summary and link to the report on the repository).

---

## Deliverables
- **Milestone Review**
- **Individual Contributions**
- **Pre-release of software**:
  - Presentation of the app demo in its `0.2.0-alpha` version.
  - The demo includes functional frontend and mobile apps.

---

## Milestone Review

### Report Outline
1. **Requirements Addressed**:
   - Search, advanced search, post upvote/downvote, commenting on posts and commenting on comments, files upload, community and posts tags, recommendation mechanism, badge mechanism.
   - **Actions taken based on feedback:**  
the team re-organized to work faster and with more coordination; numerical values were introduced in field values to allow within-range search;  uploading pictures for the community logo is now possible; recommendation mechanism implemented using system internal information only.
   - Specific task details are provided in the individual contributions section.

2. **List and status of deliverables (not started, in progress, or completed):** 
   - **Requirements addressed:** 
   - Search, advanced search: completed
   - Post upvote/downvote: completed
   - Commenting on posts: completed
   - Commenting on comments: completed
   - Files upload: completed
   - Community and post tags: completed
   - Recommendation mechanism: completed
   - Badge mechanism: completed

    Note: "Completed" means implemented, tested, documented, and deployed.

3. **Testing**:
   - **General test plan:**  
the team did not have a dedicated QA role, but QA was the responsibility of each developer. Due to constrained timing, developers mostly performed exploratory testing and manual tests. Functional manual testing was performed after all features planned for the stage were implemented and integrated, before and after the deployment.  
All APIs were tested by developers and documented in a Postman collection.
   - **Generated unit test reports (for backend, frontend, and mobile):**  
none for this stage. 

4. **Planning and Team Process**:
   - **Changes made since Milestone 1 or planned for the future to improve the development process:**  
Since Milestone 1, every team member including the team lead assumed a development role; the team lead (Efe) was assigning tasks, doing code reviews, tracking progress, and merging pull requests. For the remaining time, the team will revert to having a full-time team lead who will be in charge of project management but will not participate in the development. Since the team will mostly be doing fixes and scaling of features in the remaining time, coordination will be of higher priority to deliver the project by the deadline.
   - **Explain the impact of these changes:**  
Having a team lead who assigned tasks and tracked progress worked better compared with the previous approach where the team discussions often left it unclear who was responsible for what. 
   - **Project completion plan:** 

| **Date**                 | **Tasks**                                                                 |
|--------------------------|---------------------------------------------------------------------------|
| November 26 - December 1 | Refinements of features, follow up on customer feedback |
| December 3 - December 8  | Follow up on customer feedback, testing, bug fixes  |
| December 10 - December 15| Deployment, acceptance testing, product release, report preparation          |


5. **Evaluation**:
   - Summary of customer feedback and reflections related to the second customer presentation: to be filled after November 25
   - Evaluate the status of deliverables and their impact on your project plan:  
Requirements planned for Milestone 2 are implemented in essence, although further refinement of advanced search, recommendation mechanism, and badges is possible and will be attempted based on the customer's feedback. 
   - Evaluate tools and processes used to manage the team project.

---

## Individual Contributions

### Section Requirements
- **Include personal contributions** between Customer Milestone 1 and Customer Milestone 2.
- **Itemize relevant references** (links to pull requests, issues, etc.) on your git repository.
- Each team member should create a subsection using the following format:

#### Member: (name)
- **Responsibilities**: Overall description of responsibilities assigned to you.
- **Main Contributions**: Overview of contributions to the project until Customer Milestone 2.
- **Code-related Significant Issues**: Issues resolved or reviewed significantly contributing to the codebase.
- **Management-related Significant Issues**: Issues resolved or reviewed significantly contributing to project management.
- **Pull Requests**: Created, merged, and reviewed. Include a brief summary of conflicts and resolutions.
- **Additional Information**: Mention any tasks not covered above.

#### Member: (name)
- **Responsibilities**: Overall description of responsibilities assigned to you.
- **Main Contributions**: Overview of contributions to the project until Customer Milestone 2.
- **Code-related Significant Issues**: Issues resolved or reviewed significantly contributing to the codebase.
- **Management-related Significant Issues**: Issues resolved or reviewed significantly contributing to project management.
- **Pull Requests**: Created, merged, and reviewed. Include a brief summary of conflicts and resolutions.
- **Additional Information**: Mention any tasks not covered above.

#### Member: (name)
- **Responsibilities**: Overall description of responsibilities assigned to you.
- **Main Contributions**: Overview of contributions to the project until Customer Milestone 2.
- **Code-related Significant Issues**: Issues resolved or reviewed significantly contributing to the codebase.
- **Management-related Significant Issues**: Issues resolved or reviewed significantly contributing to project management.
- **Pull Requests**: Created, merged, and reviewed. Include a brief summary of conflicts and resolutions.
- **Additional Information**: Mention any tasks not covered above.

#### Member: (name)
- **Responsibilities**: Overall description of responsibilities assigned to you.
- **Main Contributions**: Overview of contributions to the project until Customer Milestone 2.
- **Code-related Significant Issues**: Issues resolved or reviewed significantly contributing to the codebase.
- **Management-related Significant Issues**: Issues resolved or reviewed significantly contributing to project management.
- **Pull Requests**: Created, merged, and reviewed. Include a brief summary of conflicts and resolutions.
- **Additional Information**: Mention any tasks not covered above.

#### Member: Feridun Berk Akyol
- **Responsibilities**: DevOps, Dockerizing, and deployment operations, Backend Development.
- **Main Contributions**: Developed a voting system with toggle functionality, and comment system with reply to comment function. Badge system with counters.
- **Code-related Significant Issues**:Refined the backend to handle user interaction with posts and comments, including filtering posts by community and author. Resolved issues with handling self-referencing comments and ensuring that replies could be nested correctly without causing infinite recursion or database errors. Toggle function on voting, Fixing the refreshing problem with the nginx server on deployment. Created the requests for badge system to work properly. 
- **Management-related Significant Issues**: Worked on refining the communication between the backend team and others, helping resolve issues related to incomplete or incorrect API requests (e.g., handling missing community field in comment queries).
- **Pull Requests**: [Comment, Voting and Badge feature, no merge conflicts](https://github.com/altanborali16/SWE574-Group2/pull/143)
- **Additional Information**: Not needed. 

#### Member: Yana
- **Responsibilities**: Backend development, documentation (meeting notes, requirements, reports).
- **Main Contributions**: see below
- **Code-related Significant Issues**: In the run-up to Milestone 2, I implemented the [recommendations, ](https://github.com/altanborali16/SWE574-Group2/issues/133) and [started implementing advanced search before it was decided to handle it on the frontend.](https://github.com/altanborali16/SWE574-Group2/issues/116).
- **Management-related Significant Issues**: Coordinated with frontend development on the implementation of the recommendations.
- **Pull Requests**: [recommendation feature, no merge conflicts](https://github.com/altanborali16/SWE574-Group2/pull/142)
- **Additional Information**: -
---

## The Software

### Requirements
1. **Good Practices**:
   - Proper documentation and tests.
   - Appropriate commits (merged with pull requests, reviewed, and containing good commit messages).

2. **Core Community Features**:
   - Sample API calls and responses.

3. **Dockerization and Deployment**:
   - The software must be dockerized and deployed.
   - Provide detailed instructions for building and running the software (including Docker build instructions and environment variables, if any).
   - Ensure deployment can be achieved by someone fluent with tools but unfamiliar with Docker or your project.

4. **Pre-release Version**:
   - **Release Name**: `0.2.0-alpha` (pre-release option)
   - **Release Description**: Brief description of requirements covered.
   - **Tag Name**: `customer-milestone-2`
   - **Mobile App**:
     - Provide Android installation instructions.

---
