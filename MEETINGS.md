# Welcome to the SOEN341_Website wiki!

Online discussions (SCRUM meetings) are held daily on a Facebook group chat. Each member is given the opportunity to express their thoughts and contribute to the development of the project.

### Meeting 1:
_January 19th 2018, 30min_ All members present

- Website functionality that should be implemented was decided on the get-go. 
- Overview of project was defined, began general discussion of adding core features and other supplementary ideas. 
- Reached a consensus on the number of pages the website should have; roughly designed composition and contents for each page.
- Web server/host was determined, and the programming languages for frontend and backend (JS, CSS) were chosen, with team members' preference taken into account.


### Online discussion:

Name of the website was decided.


### Meeting 2: Meeting with TA
_January 22nd 2018, 45min_ All members present 

- Tasks for sprint 1 has been clearly defined, including separation of tasks within the team based on members' choice.
- Tasks prepared in Back-log.
- Environment and setup were discussed. 


### Meeting 3: Team meeting
_January 26th 2018, 45min_ All members present

- Tasks separated for every member of the team.


### Online discussion: Team meeting

- Possible design of website logo was discussed and a member was assigned to create a draft.


### Meeting 4: Meeting with TA
_February 2nd 2018, 45min_ Members present: Yanis, Skander, Karl, Wu, Michael, Kasthurie, Tristan

Yanis helped the team set up our database
Feedback from TA:
- Meeting info should be more specific, including which members are present at the meetings;
- Discussions should be logged on Github;
- TA wants to be notified via email if a team member will not be able to attend the meeting;
- If any information is needed, check Github repo (posted on Moodle) for examples.

### Online discussion: Team meeting
_February 2nd, 2018_ All members present

Discussed methods to split the tasks in order to efficiently implement features for Sprint 2
- Could split team in 2 teams of 4, one for front end and one for backend. → problem: people are not working on everything
- Each member work on 1 feature, front end in 1 week, backend for end of sprint 2. → problem:  too complex when merging since lots of features on main page. Can cause conflicts easily with variables.
- PREFERRED METHOD: Split team in pairs of 2 to work. Each pair work on a page (total 4 pages), use pointers to connect the pages at the end.
This method was chosen because it lets the pair work on front end as well as back end. The pair will be chosen randomly and the page they will be working on will also be assigned randomly, so each pair will learn about and understand other people's code.

### Meeting 5: Team meeting Members present: Yanis, Skander, Karl, Berfin, Wu, Michael, Tristan

- Discussed method to split the task, and why it was the most efficient way.
- Split the teams and pages to be worked on, based on results of drawing
- Discussed page functionalities and features in pairs
1. Main page: login register // search bar will not be done for this sprint. <br> Results sent to database, table User.
2. Add page: model to add the question, <br> check if field are all complete, <br> send the question to the database, <br> table question 
3. List page: search the query from the search box, <br> input box (to test), <br> search a certain word, <br> select the questions with the proper word and read from the question database and select the ones with java, <br> transfer it to your own table // not sure on how it goes between selecting the question and displaying it. Might have to drop table if you create a fake table to store temporary information.
4. Fourth page: view question, replies, upvotes, <br> read the questions/replies from database.
- For next Sprint: reply
Need to discuss in next meeting:
- Format of the question that will be stored in the database
- Model for question, username/password logged in to be stored in the database

Teams: <br>
Yanis – Alice → page 4 <br>
Michael – Tristan → page 1. Main page <br>
Kasthurie – Berfin → page 3. List page <br>
Skander – Karl → page 2. Add page <br>
