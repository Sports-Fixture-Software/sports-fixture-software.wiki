_A note on users:_
Support may be added later for messages being sent straight to the software regarding fixture requests from external sources, or for multiple users with multiple roles using the system. However, for now, we're only making this software to be used by one person for generating the fixtures. This user may be generically known as the 'fixture manager' until further notice.

_A note on features:_
There are other features I have decided to avoid for now, such as time scheduling and venue booking across leagues. These can be expanded further down the track. For now, focus should be on generating fixtures for the SANFL primarily, leaving the design extensible enough for other leagues to interact.

**Key:** _(We can use a different system if preferable. This is just what I've put in as interim.)_
Complexity is 1, 2, or 3, where 3 is highest and may need to be broken down.
Priority is Low, Medium, or High.
Both Priority and Complexity are subject to change. What I provided is just my vote for these things and can be averaged with other people's vote.

## User Stories
_Please expand on this list with your own stories_

### User Interface

As a fixture manager  
I want to be able to correct/revert my mistakes  
Because I make mistakes.  
C: 1  
P: Medium  

As a fixture manager    
I want to able to use the keyboard exclusively, if I want  
Because using the keyboard exclusively can be faster, and it annoyed me the old application didn't support this.  
C: 1  
P: Low  

As a fixture manager  
I want to save a 'template' of fixture constraints in a league  
So I can create new fixtures for a league without needing to re-enter as much information  
C: 1  
P: Medium  

### Data Entry
A  
As a fixture manager
I want to Create a league in the program  
So I can make fixtures for that league  
C: 13 13 13  
P: High  

A  
App skeleton - Michael
A  
DB design - Craig

A  
As a fixture manager  
I want to View a list of leagues  
So I can review my work  
C: 5 5 5   
P: High 

A  
As a fixture manager  
I want to Edit a league in the program  
So I can fix mistakes and update data  
C: 8 8 5  
P: High

A  
As a fixture manager  
I want to Delete a league in the program  
So I can get rid of old leagues  
C: 2 2 2  
P: High  

A  
As a fixture manager  
I want to view the details of a league  
So I can create fixtures inside it  
C: 8 8 8  
P: High  

As a fixture manager  
I want to Create a team inside a league  
So I can have teams to make fixtures from  
C: 1 - 5  
P: High  

As a fixture manager  
I want to List teams in a league  
So I can have teams to make fixtures from  
C: 1 - 3  
P: High  

As a fixture manager  
I want to edit teams in a league  
So I can have teams to make fixtures from  
C: 1 - 2  
P: High  

As a fixture manager  
I want to remove teams from a league  
So I can have teams to make fixtures from  
C: 1 - 1  
P: High    

As a fixture manager  
I want to Create/Remove/Update/Delete venues in a league  
So I can use those venues to make fixtures  
C: 1  
P: Low

As a fixture manager  
I want to view venues in a league  
So I can review my data entry to ensure it is correct  
C: 1  
P: Low

As a fixture manager  
I want to assign venues as home grounds for teams  
So I avoid having two games at the same ground at the same time, and to meet ground constraints 
C: 1  
P: Low  

As a fixture manager  
I want to assign teams as not having a home ground  
So I avoid having two games at the same ground at the same time, and to meet ground constraints  
C: 1  
P: Low

As a fixture manager  
I want to set a season start/end date  
So I can start/end the fixture according to other leagues and external events  
C: 2 - 8  
P: High

As a fixture manager  
I want to enter dates with help from a calendar  
So I can enter dates using what is familiar and I can easily see the weekends.  
C: 1  
P: Low

As a fixture manager  
I want to bias matchups to have a higher likelihood of occuring before generating a fixture  
So I can strive to accommodate fixture requests from stakeholders that are in conflict via a fair and random selection process (if it is not decided by management)  
C: 3  
P: Low  

As a fixture manager  
I want to customise the number of byes  
So I can ensure teams get a break and so I can support uneven number of teams.  
C: 1  
P: Medium  

As a fixture manager  
I want to customise the spread of byes  
So I can ensure a fair spread of byes in the resulting fixture  
C: 2  
P: Medium  

As a fixture manager  
I want a fixture with split rounds  
So teams get a rest and the season can start/end on the correct dates  
C: 2  
P: Low

As a fixture manager  
I want help organising number of rounds required according to number of teams, season end date, byes, and number of times that teams must play one another  
So I can create a fixture without needing to work out the numbers by myself  
C: 1  
P: Low  

### Constraints

As a fixture manager  
I want to enter constraints on a fixture  
Because the fixture is constrained by external factors  
C: 2  
P: High  

As a fixture manager  
I want to enter a priority on constraints on a fixture  
Because sometimes not all constraints can be met, and I want higher priority constraints met first  
C: 2  
P: High  

As a fixture manager  
I want to make sure that matchups are not repeated within X number of rounds  
So I can ensure a fair and even spread of matchups for a fixture  
C: 2  
P: High  

As a fixture manager  
I want to enter constraints on a fixture and track who requested that constraint  
So I know constraints requested by clubs, and I know if a club's constraint isn't met.  
C: 2  
P: High  

As a fixture manager  
I want to constrain the minimum and maximum games teams verse each other. 
So I can create a fixture if circumstances change in the future (currently SANFL min is 2, max is 2)  
C: 2  
P: Low

As a fixture manager  
I want to constrain a match for team vs team on particular fixture weekend  
So I can manage blockbuster games for the success of SANFL & fans.  
C: 2  
P: High  

As a fixture manager  
I want to constrain a fixture according to an entered number of rounds  
So I can create a fixture with any number of rounds as are necessary  
C: 1  
P: Medium  

As a fixture manager  
I want the program to warn me if a fixture is impossible with the entered constraints  
So I can adjust my fixture constraints accordingly to make a feasible fixture  
C: 1  
P: High  

As a fixture manager  
I want to constrain a fixture to the number of repeat matchups for each team before generating a fixture  
So I can enforce a fair spread of matchups in a fixture  
C: 2  
P: High  

### Solver

As a fixture manager  
I want to exit the application whilst solving a fixture and not lose progress.   
So I can shutdown the computer.  
C: 3 - 40  
P: Low

As a fixture manager  
I want to stop the fixture solving.   
So I can correct a mistake or do something else with the computer.  
C: 1 - 1  
P: High

As a fixture manager  
I want to know how long the fixture solving will take.   
So I can plan to do other tasks in my day.  
C: 3  
P: Low

### Post Solving

As a fixture manager  
I want to manually adjust a generated fixture's matchups  
So I can tweak a favourable fixture slightly without generating an entirely new one  
C: 1  
P: Medium  

As a fixture manager  
I want to manually adjust a generated fixture's matchups from a fixture I generated days ago  
So I can tweak a favourable fixture slightly without generating an entirely new one  
C: 1  
P: Low  

As a fixture manager  
I want to be warned when tweaking a generated fixture if I will break its constraints with such an action *without* being prevented from doing it  
So I can retain adherence to the rules of the fixture when adjusting it and control for any tweaks required  
C: 2  
P: Medium  

As a fixture manager  
I want to export generated full fixtures to PDF and/or spreadsheet forms  
So I can distribute generated fixture information to stakeholders for review  
C: 2  
P: Medium  

As a fixture manager  
I want a template for the generated PDFs  
So I can make the generated fixtures look how I want  
C: 2  
P: Medium  

As a fixture manager  
I want to export generated team-specific fixtures to PDF and/or spreadsheet forms  
So I can distribute generated fixture information to clubs for review  
C: 2  
P: Medium  

## Application Support

As a fixture manager  
I want to have a user manual for the program  
So I can refer to it when needing to perform particular tasks in the program  
C: 2  
P: Low  

As an IT professional 
I want to have a installation manual for the program  
So I can install the program  
C: 2  
P: Low  

As an IT professional  
I want to have a installation process that is similar to other Windows applications  
So I find the install an easy process  
C: 2  
P: Low  

As an IT professional 
I want to have a installation process that can be automated without user input  
So I deploy the application to multiple computers quickly  
C: 2  
P: Low  

### Discarded Stories

As a fixture manager  
I want the application to save as a I work  
Because it annoyed me hitting 'Save' all the time on the old application.  
C: 1  
P: Medium  

As a fixture manager  
I want the application to remember the information I enter  
So I don't have to re-enter the information again if I exit the application.  
C: 1  
P: High

As a fixture manager  
I want to able to enter information in any order  
Because my train-of-thought may not be the same order as the information presented, and it annoyed me the old  
application didn't support this.  
C: 1  
P: Low  
