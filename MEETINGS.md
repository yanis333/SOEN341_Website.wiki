# Welcome to the SOEN341_Website wiki!

_Online discussions (SCRUM meetings) are held daily on a Facebook group chat and Slack. Each member is given the opportunity to express their thoughts and contribute to the development of the project._

## Meeting 1: Team meeting
_January 19th 2018, 30min <br> All members present_

Introduction to team members 
Discussion on what we expect from this project:
- Website functionality that should be implemented was decided 
- Overview of project was defined, began general discussion of adding core features and other supplementary ideas. 
- Reached a consensus on the number of pages the website should have; roughly designed composition and contents for each page.
- Web server/host was determined, and the programming languages for frontend and backend (JS, CSS) were chosen, with team members' preference of language taken into account.


## Meeting 2: Meeting with TA
_January 22nd 2018, 45min <br> All members present_

Tasks for starting sprint 1 defined:
- Separation of tasks (pages to do) within the team based on members' preference.
- Tasks prepared in Back-log.
- Environment and setup discussed. 
- Familiarization with Github and working environment (includes testing commits, *NB: testing unrelated to project commits)


## Meeting 3: Team meeting
_January 26th 2018, 45min <br> All members present_

Tasks separated for members of the team.
- Preparing for next spring, discuss ideas for features, functionality.
- Decided on name of the website (Open Minded Questions)
- Karl will design the logo 


## Meeting 4: Meeting with TA
_February 2nd 2018, 45min <br> Members present: Yanis, Skander, Karl, Alice, Michael, Kasthurie, Tristan_

Yanis helped the team set up our database
Feedback from TA:
- Meeting info should be more specific, including which members are present at the meetings;
- Discussions should be logged on Github;
- TA wants to be notified via email if a team member will not be able to attend the meeting;
- If any information is needed, check Github repo (posted on Moodle) for examples.


## Online discussion: Team meeting
_February 2nd, 2018 <br> All members present_

Discussed methods to split the tasks in order to efficiently implement features for Sprint 2
- Could split team in 2 teams of 4, one for front end and one for backend. → problem: people are not working on everything
- Each member work on 1 feature, front end in 1 week, backend for end of sprint 2. → problem:  too complex when merging since lots of features on main page. Can cause conflicts easily with variables.
- PREFERRED METHOD: Split team in pairs of 2 to work. Each pair work on a page (total 4 pages), use pointers to connect the pages at the end.
This method was chosen because it lets the pair work on front end as well as back end. The pair will be chosen randomly and the page they will be working on will also be assigned randomly, so each pair will learn about and understand other people's code.

## Meeting 5: Team meeting 
_February 5th, 2018, 45mins<br> Members present: Yanis, Skander, Karl, Berfin, Alice, Michael, Tristan_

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


## Meeting 6: Meeting with TA 
_February 9th, 2018, 45mins <br> All members present_

Discussed what to do for the following week:
- Search box and search tag
- Each pair should have split the tasks, and be finished working on their part by Tuesday, Feb. 13, so that Yanis can have time to check and merge all pages before the deadline on Wednesday.
- All pages should be connected at this point.
- Discussed model for the question (title, description), username/password, and how it should be inserted in the database. (see previous meeting)

IMPORTANT: Each member should be finished their part by Sunday night. If some parts cannot be worked on in parallel, the person working on the first part should be done by Saturday to leave sufficient time for the other member.

Following the grading for Sprint 1, points to improve include the following:
- More clear documentation for meetings
- More detailed referenced commits on Github
- Include discussions on Github, as well as reviews.


## Meeting 7: Team meeting
_February 12th, 2018, 45mins <br> All members present_

Finalize sprint 2
- Check with sub-teams to see where they are in the project, whether they need help with implementing functionalities or features <br>
- - Yanis/Alice: Alice is done her part, waiting for teams to finalize connecting pages. Code extracted from Michael's part and added to a new file Header.php. Yanis is working on his part.
- - Skander/Karl: Everything is going well, index page is done.
- - Michael/Tristan: Michael is done his part. Tristan is waiting for Github master to be updated to include Header.php file to add his part.
- - Berfin/Kasthurie: Kasthurie is done her part. Berfin was waiting for Skander/Karl's team.
- Begin merging branches from each sub-team after testing and checking

Discussion - Features for Sprint 3
- Display questions on homepage 
- Forget password option for entering passwords
- Search questions based on tags (?)
- Profile page for user, page may contain list of questions asked and replies (by user). Potentially include extra things like trophies or achievements of some sort (e.g. "100 thumbs-up for response").
- Add div for Related questions in Question page - placeholder div is currently set up
- Footer for webpage
- Option to filter for search results (e.g. based on date added, number of thumbs-up) and replies. 

## Meeting 8: Meeting with TA 
_February 16th, 2018, 60mins <br> All members present_

Bugs <br>
_Known bugs discovered during testing, they should be fixed before Sprint 3 features are implemented_
- [Search] case insensitive, space issue when searching - Berfin
- [Question] User can vote for a reply more than once => should only be once – Yanis

Additional Features <br>
_To be implemented for sprint 3_
- [Question] Add date for replies - Yanis
- [Registration] Confirm password is not encrypted at the moment - Tristan/Karl
- [Registration] Should check if email entered by user is a valid email address - Tristan/Karl
- [Question] Recommended questions based on tags
- [Profile] Should display questions asked, replies provided, and "profile rep" (e.g. an accumulation of points based on answers and/or questions) 


New teams formed for the next sprint: 
- Tristan – Karl → login, register, forget password features 
- Michael – Kasthurie → related questions, filter questions and replies by date or relevance 
- Alice – Berfin → search page, footer 
- Skander – Yanis → profile page, vote for best reply 


## Meeting 9: Team meeting
_February 21st, 2018, 45mins <br> All members present_

Result of discussion on splitting the tasks per each individual:
- Tristan: Create a forget password
- Karl: Register popup fix
- Michael: Choose best reply and make it at the top
- Kasthurie: Related questions feature for the user
- Alice: Additional search feature using tags (checkbox) 
- Berfin: Filter options for the search results
- Skander: Profile page
- Yanis: Profile page

There are other miscellaneous tasks for (e.g. footer), but they are not a priority for this sprint, and will be done if a member has free time after completing their task and testing.

Database <br>
_Database tables will be updated: current database has 3 tables (questionlog, reply_list, user)_
- New columns will be added to each table based on sprint needs and tasks

## Meeting 10: Team meeting
_February 26th, 2018, 30mins <br> All members present_

Brief update on how each member is doing regarding their tasks. <br>
_Note: Yanis wants everyone to be finished by this Sunday so he will have time to review and merge the codes._
* Michael has completed his previously assigned tasks. He is subsequently assigned to do the Homepage. Michael will also be assisting other members with their issues and doing testing. More may be assigned to him later depending on how the sprint goes.
* Karl is almost done with his part. 
* Berfin started her task but needs more details information regarding Qwidgets. 
* The rest of the team is either waiting on another member or still doing research for their part.
* Yanis and Skander will be collaborating to finish their part on Friday. 

## Meeting 11: Meeting with TA 
_March 2nd, 2018, 60mins <br> All members present_

- Show “choose best reply” for last sprint > misunderstanding from last time
- Karl: OMQ Register popup (?) 
- - Prototype 
- CSS style sheet for sprint 3 > make it prettier, more put together	

Sprint 4 
– have a meeting and discuss features, come up with issues by end of sprint 3
- edit question
- edit reply
- achievement system, rep in community


## Meeting 12: Team meeting 
_March 5th, 2018, 45mins <br> Skander absent, the rest was present_

Topic of the meeting:

Where are we in the project?
- Discussed where each member is at for their part, how the merging went
- Plan to change CSS of the files, for nav bar, and each page (Alice and Tristan)
- Connect profile (Yanis and Skander)
- Talk about the login part: login/register popup opacity (Karl)

For the remainder of this sprint, we will work on the previously mentioned parts, and focus on basic CSS.
<br>There is consensus of having a theme for our website, but it is currently undecided. 

Plans for Sprint 4
- CSS theme style for the website (certain theme depending on what you pick)
- Achievements  (array – json with multiple tags and the points): will be based on website theme (TBD)
- Edit Question/Answer provided if you are logged in – update db
- Add date column for replies
- Modify approve-Decline feature (automatic approve): currently answer needs to be approved to be shown
- Forget password: send email to user ?

Quality of code
- MVC style, backend and front end

## Meeting 13: Meeting with TA 
_March 9th, 2018, 60mins <br> All members present_

Presented Sprint 3 product to TA <br>
Received feedback to modify our website for the following topics:
- Grid – No id should be shown in the grid for questions and answers > should only be in the database
- Display top 100 tags for Advanced search tag box > instead of showing ALL of them, because there could be too many
- Change password for profile > confirm change password/type old password
- Spoiler > based on the idea that we are doing an anime themed website. Users should be able to tag/mark a question or reply as "spoilers", and have the option to make it hidden

## Meeting 14: Team meeting for Achievements
_March 12, 2018, 45mins <br> Members present: Yanis, Michael, Alice, Tristan, Kasthurie, Skander_

Discussed how to do the achievements
- Current ideas: achievement based on number of questions posted, number of replies; and number of replies based on certain tags (e.g. Naruto themed achievements).
- Probably will have to change database
- The achievements tag-based achievement is attainable by incrementing a separate counter for each iteration of the individual tag.

## Meeting 15: Meeting with TA
_March 12, 2018, 45mins <br> All members present_

Showed TA idea for website, bug fixes.

## Meeting 14: Team meeting
_March 12, 2018, 45mins <br> All members present

Discussed where each member is at for their part:
- Tristan, Kasthurie, Alice, Michael are done their parts
- Karl still working on forget password feature (may require further assistance), Skander and Yanis are also in progess
- Alice and Tristan will be finishing CSS once the everything else is merged 