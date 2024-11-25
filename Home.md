# Welcome to the f24-project-chartreuse wiki!
This is the [CMPUT 404 Project Description](https://uofa-cmput404.github.io/general/project.html)

This is a link to our [citations main page](https://github.com/uofa-cmput404/f24-project-chartreuse/wiki/Citations-Main-Page)

## Project Part -- Deadline
### Project Part 0 -- Sept. 20, 2024 @ 4PM
- [x] Create the GitHub repository with a CSS colour name
- [x] Submit the link on eClass.

### Project Part 1: Halfway Prototype -- Oct. 21, 2024 @ 4PM
- [x] 1/2 of user stories are complete (not including the ones marked for *Part 3-5*)
- [x] Everything implemented is also documented
- [x] Code followed the [code requirements](https://uofa-cmput404.github.io/general/project.html#code-requirements)
- [x] UI is good-looking, easy to read, easy to navigate, easy to understand
- [x] Teammates are using Git + GitHub often and effecting according to the [tool requirements](https://uofa-cmput404.github.io/general/project.html#tool-use-requirements)

**[Planning Diagrams for Part 1](https://github.com/uofa-cmput404/f24-project-chartreuse/wiki/Project-Part-1-Diagrams)**

### Project Part 2: Centralized Prototype -- Nov. 4, 2024 @ 4PM
> All user stories" does not include those marked for ⧟ later project parts.
- [ ] Almost all ~ 95% of the user stories not marked for ⧟ later project parts.
- [ ] Create a git tag "part2" in your production branch before 4PM and submit only the link to your tag. <br>
**Every team member must submit the link to eclass.** <br>

NOTE: the following points come from the *Excellent* mark scheme on [the project description](https://uofa-cmput404.github.io/general/project.html#project-part-2-centralized-prototype) 
- [ ] Addressing Feedback: TAs suggestions were implemented, TA approves of implementation set.
- [ ] User Stories UI: All the user stories are usable using the UI.
- [ ] User Stories API: All the user stories with a relevant API are usable using the API. Adheres to the specification.
- [ ] Test Cases: All the of the user stories have tests written and pass those tests.
- [ ] UI Design: Looks impressive! It's obvious how to do any of the user stories.
- [ ] Tool use: Use of Git, GitHub issues, etc. is Evidence and Obvious. Commits/merges/PRs are small and frequent. Commit messages are helpful information for teammates. All the teammates are working at the same time, and using GitHub and git to help communicate and improve teamwork. You laugh in the face of merge conflicts! Well organized repository and branches.
- [ ] Web Service API Documentation: Well documented. Highly detailed. Clear descriptions, has useful example requests and responses from your API for every use of the API for every user story. If using automated documentation generation, there is extra documentation added on top of that.
- [ ] Standards & Code Style: Adheres to standards, code is well organized and clean. Code is easy to read. Comments add to code readablility when necessary. Code meets Python, JS, HTML and CS style guides. Excellent indentation, naming. Code units only do one thing. It's easy to find the code responsible for handling any of the user stories.

TA Walkthrough: Able to walk through every user story with UI and API. No snags, bugs, last second workarounds, or missing pieces. Code is easily located. Documentation is easily located.

### Project Part 3: Centralized -- Nov. 18, 2024 @ 4PM
- [ ] Everyone on the team must be able to deploy their own *node* (using the same project code) to their Heroku "app" with their own Heroku Postgres database. 
    - 1 codebase, 1 repo deployed to 6 nodes each on 6 different Heroku servers using 6 different databases, 6 different web servers, at 6 different addresses for 6 different team members.
- [ ] All nodes must be able coordinating. All user storeis involving mutliple authors must work in both situations: 
    - All authors on the same node
    - Authors on different nodes
- For example: if the user story is "As an author, I want to be able to approve or deny other authors following me, so that I don't get followed by people I don't like." 
    - This needs to work when the author following is on a different node from the author they are following 
    - It also needs to work if they're on the same node

#### Nodes:
- Bennet: https://chartreuse-node-05d7908f7536.herokuapp.com/
- Theresa: https://chartreuse-resa06-0c76a2225d5b.herokuapp.com/
- Shaan: https://chartreuse-shaan-1f40404e43ba.herokuapp.com/
- Julia: https://node-2-2d327619faf5.herokuapp.com/
- Ethan: https://chartreuse-ethan-beb683777562.herokuapp.com/
- Casper: https://f24-casper-chartreuse-843a8ebe4169.herokuapp.com/

**[Icons on Project](https://github.com/uofa-cmput404/f24-project-chartreuse/wiki/Icons-on-Project)**

### Project Part 4: Federation - Nov. 23, 2024 @ 4PM
- [ ] Node is at least partially working with nodes from 4 other teams. 
- [ ] Node must be fully communicating + working with nodes from 2 other teams. 
---> These count towards the 4
- [ ] All nodes must be coordinating. All user stories involving multiple authors must work in both situations: 
- All authors on the same node 
- Authors on different nodes 

- For example: if the user story is "As an author, I want to be able to approve or deny other authors following me, so that I don't get followed by people I don't like." 
-- This needs to work when the author following is on a different node from the author they are following 
-- It also needs to work if they're on the same node. 

- [ ] Create a git tag "part4" before 4PM and submit only the link to your tag on eClass 

### Project Part 5: Polish -- Dec. 2, 2024 @ 4PM
- [ ] Create a git tag "part5" before 4PM and submit only the link  to your tag on eClass 
- [ ] Your presentation will be max. 5 minutes.
- [ ] THEN, you'll have 1-2 minutes for questions 

#### Your presentation should focus on
- Important functions 
--> You won't have time for every function in 5mins, so make sure to cover the most important features 
- Your UI
--> This is what makes your project different from the other teams, so be sure to show it off
--> We don't really need to see the Django admin panel
- Federation 
--> Walk through your working connection with other team(s)
