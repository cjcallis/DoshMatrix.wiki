# Initial Project Vision

I.	Revision History
A.	Version 1.0

II.	Introduction
A.	Our goal as developers is to create a cross-platform game which is both entertaining and educational to incoming University of Delaware students.  This game will be tied into the online class registry system, and students will be required to demonstrate their competency before registering for classes.  The Center for Teaching and Assessment for Learning will also receive information based on the performances of the student users.

III.	Positioning
A.	Problem Statement:
1.	There is currently no way of conveying the knowledge students need to know in a memorable and entertaining way.
B.	Opportunity Statement:
1.	We believe there is a way to teach incoming freshmen at the University of Delaware about advisement services on campus using a fun and engaging educational game. 
C.	Key  stakeholders
1.	Center for Teaching and Assessment for Learning
2.	First year undergraduate students
D.	Key user goals
1.	Learn advisement opportunities:
a)	Roles and responsibilities of the advisee
b)	Important Dates (add/drop and withdraw)
c)	How to change major in UDSIS
d)	How to use the degree audit in UDSIS 
e)	Optional: Academic resources on campus
(1)	Academic Advisor*
(2)	Career Services Center
(3)	Counseling Center
(4)	Library*
(5)	Math Tutoring Center*
(6)	Office of Academic Enrichment*
(7)	Online Academic Workshops*
(8)	Student Health Center
(9)	Student Wellness and Health Promotion
(10)	Study Abroad Program
(11)	Undergrad Research Office
(12)	Writing Center*

IV.	Product Overview
A.	Solution envisioned: 
1.	Isometric 2D adventure/exploration/puzzle game.  Students will meet “quest-givers” who will prompt them to explore certain parts of our map.  The map will be a simplified scale-model of the central green.  These quests will passively teach the players the information about the university that they might need to know.  Once the player has completed all the relevant quests, the game will enter a “success” screen, and will unlock class registration for the user.
B.	User Stories
1.	Client
a)	As an Analyst I want a login system so that I can track data unique to student ID.
(1)	Login should be associated with university
(2)	Forces hold on class registration until completion of game
(3)	Provides a collection of data on student performance
b)	As the representative of the assessment office, I want an organized and reliable  way to keep track of the learning evolution of our freshman 
(1)	Student progress will be recorded in a database or text file for easy access
2.	Student
a)	As a Student, I want to play this game so that I can learn about advisement opportunities at UD and register for classes.
(1)	Student is able to register for classes following game completion
b)	As a Student, I want a leaderboard so that I can be competitive with my friends and be motivated to complete the game.
(1)	Student’s score will be recorded in a leaderboard that also contains stock players and scores
3.	Registration System
a)	As the UDSIS System, I want to place holds on new student registration so that I can ensure that students complete the advisement assessment game.
(1)	Upon game completion, the hold on the student account will be lifted.
C.	Epic Storyboard
1.	Attached as a separate document
		
V.	Summary of key features 
A.	Login to University
1.	Cannot sign up for classes until game is complete
2.	Accounts track performance of individual users
B.	Traversable Overmap
1.	User guides character through a map of the campus
C.	Quest
1.	Quest completion, consisting of riddles and puzzles, will be used as the framework to teach students the necessary information
D.	Data Collection
1.	Backend will gather metrics on user progress and knowledge attainment during quests
2.	Front end will graphically display user progress
E.	(Optional) Leaderboard
1.	Student will compete against other “players” (stock scores) to see how he/she ranks
F.	End Screen
1.	Alert dialog with link to UDSIS letting user know that they can now sign up for classes
