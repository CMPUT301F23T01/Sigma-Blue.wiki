# Meeting minutes (10/20/2023)

## How work splitting will work
 - One person per user story? Based on story points?
 - Some user stories take more work than others
 - Assign more people to some
 - Some could be one person do multiple at once

## How specific should tasks be?
 - Easier to split jobs with little interface between tasks
 - Interface is required and makes combining parts easier
 - Database is very separable component (at least for the start)

## Make interfaces before starting class
 - Should be constantly monitored by everyone
 - Biggest discussion point
 - Don’t want interaction between classes to be disorganized/unstandardized

## UML
 - First task to do as this is essentially required for everything after
 - Using Figma/Figjam to create it as this helps with multiple people working at once
 - First meeting about it will be next lab session where we will all work together on it

## Branching
 - Main branch will be final, working branch
 - Interface/Experimental branch for initial merging to see merge conflicts and fix them
 - CDCI?

## Tasks
 - Pick story point, or subtask of a larger story point and assign one to yourself
 - Choose ones that have Part 3/half-way checkpoint milestone (not final checkpoint)
 - Think about how to implement class(es)
 - Use inheritance! Very important
 - If class gets too big create another class and nest it

## Main user stories to choose from (personal order of importance)
 - Items (US 01.XX.XX)
 - Item List (US 02.XX.XX)
 - Login page (only US 06.01.XX)
 - Tags (some of the US 03.XX.XX)





# Meeting Minutes (10/27/2023)

## Weekend work sessions?
 - Availability
 - Won’t be working on shared classes so some people don't need work sessions together 
 - Good for adjacent classes and activities so good for communication 
 - Schedule with people that you need to 
 - Could be drop in-drop out, don’t need to force people to work in them 

## Each person has vertical slice of work 
 - Should apply to testing and documentation as well 
 - Test your own work, work with appropriate groups if it needs it 
 - Could split work into multiple tasks 

## Main sections 
 - Item 
 - ItemList 
 - Tags 
 - Extra stuff 
 - BaseActivity 
 - LoginPage 
 - UI stuff 

## When working on activities and fragments and can see a point of generalization make an interface and tell people about it GitHub Technique Dont push to main or experimental Just tell other people when finished and we will figure out best way to implement it





# Meeting Minutes (10/29/2023)

## Yunyang
### What he did
 - Item class.
 - First version is done. constructor is built on the entire required attributes.
 - No images yet
### What he will be doing
 - Implement the comparable interface for Item class.
 - Delete function for item.
### What he is blocked on
 - Nothing

## Eric
### What he did
 - Not much done yet
 - Adding and Edit tag fragment.
 - Not sure about custom xml.
### What he will be doing
 - More add/edit tag fragment.
### What he is blocked on
 - Nothing

## Ben
### What he did
 - Haven't been able to work on anything yet
 - Will design the initial item class
### What he will be doing
 - Add/edit fragment
### What he is blocked on
 - Midterms

## Nikolai
### What he did
 - Made tag class, along with associated classes
### What he will be doing
 - No plans for now.
 - Looking for other tickets.
### What he is blocked on
 - Blocked on pull request.

## Josh
### What he did
 - Created layout directory for xml files
 - Created view_list and item_add xml files
### What he will be doing
 - Continue working on xml files in order of importance
 - Will do java classes for login page after finishing
### What he is blocked on
 - Nothing. But time is tight as I am moving out/have been moving out this week

## Bach
### What I did
 - Worked on the ItemList user stories
 - Got the ItemList, ItemListActivity, BaseActivity, ActivityLauncher, and the 
 - ItemListAdapter up to a running state (untested)
### What I will be doing
 - Make the unit tests and UI testing for the classes working.
 - Write up the sprint plan, and put it into the wiki.
### What am I blocked on?
 - My midterm on Wednesday.
 - How to store tag

## Nikolai thought
 - TagList object class has one instance, the master list.
 - Tags will have to be attached to items a different way.
 - If we have example tag, should it clone, or the same around.





# Meeting Minutes (11/03/2023)
## General
### Should we merge to main every few days
 - Just merge when things are done, or have enough to help other people

### Discussed database for login page
 - Do the best one
 - Look at how other apps do it?
 - Return to this at later date

### General database logic
 - Easiest one? Most efficient one?
 - Don’t focus on making it the best if it eats too much into time and effort
 - Don't rush, bad
 - Easy to make is more important to team at this point (but don’t go too easy)
 - Base working example first, then go for improving efficiency and quality

### Fragment launcher
 - Want fragment launcher to be a component of activity
 - In assignment 1, used nav controller to navigate between fragments, could use this to reduce code in project
 - Let’s use nav controller

### How to pass information between activities?
 - Parcelable through bundles
 - Don’t want serializable for performance reasons

### Talked about recyclerview a little (how to works and how to use it, we have interface to help with recycler view adapting)

### Should we use plantuml?
 - Figma has some problems with formatting and missing symbols (empty diamond, etc.)
 - Solution: create a separate symbol object and group it with the class
 - But figma is good for collaboration and is what we are already using, so keep using it

## Standup

## Eric
### Did
 - Nothing since Wednesday
### Planning
 - Finish functionality of add/edit tag fragment from tag manager
### Blocks
 - May need help testing (UI testing) haven’t tested java yet

## Nikolai
### Did
 - Nothing since Wednesday
### Planning
 - Testing
### Blocks
 - Nothing

## Yunyang
### Did
 - Nothing since Wednesday
### Planning
 - Looking for things to work on as is already finished initial assigned tasks
### Blocks
 - Tons of labs and work

## Bach
### Did
 - Worked on view list activity (main work)
 - Changed item list adapter to work with recycler view
 - Worked on item list
 - Created item factory (way to add example items for testing)
 - Made interfaces for database and for adapting things for recycler view
 - Testing
 - Modified view list xml, changed to constraint layout
### Planning
 - Make more unit tests and some UI tests
### Blocks
 - Fragments not being done, so can’t be hooked up to itemlist view (some of these are implemented in part 4)

## Joshua
### Did
 - Made login page activity and login fragment xml files
### Planning
 - Work on java classes of login page
 - Testing
### Blocks
 - Questions about how logins work (solved in meeting)

## Ben
### Did
 - Haven’t done much
### Planning
 - Structure of how add/edit item activity should look
 - Create example for nav controller
### Blocks
 - Just other classes, but should be free to work





# Meeting Minutes (11/05/2023)

## Bach
### What I did
 - Finished value summary
 - Updated the UML class diagram with my classes
### What I am planning to work on
 - Binding fragment to list view activity.
### What I am blocked on
 - Need to have other fragments working before I can actually do a real system test.
### What I want to bring up
 - The database interface should use java async to do transaction. From talking to some people, it looks like android will freeze if it blocks while waiting for the database to send it data.
 - A dummy fragment needs to be made. If no one else wants to do it, I'll try to get it done before wednesday.

## Nikolai
### What done
 - Did not do anything since last meeting
### Plan to do
 - Test writings.
### Blocks
 - Nothing

## Josh
### What done
 - Finished login fragment
 - Account object done
 - Java class is done for activity and fragment for logic
### Doing
 - Just documentation, then good
### Plan
 - Might want to get working on the database as well.
### Blocks
 - Nothing

## Yunyang
### Bad news
 - Database interface was wrong.
 - Some method has to be in the main activity.
 - There will have to be changes made to itemlist and database.
### Done
 - Architected the database.
 - Has a burner email attached to the database
 - Issues
 - Finishing ItemDB, then handing off.

## Eric
### What was done
 - Finished good bit of add/edit fragment for tag
 - Used interface implementation for fragment communications.
 - Adding one or more tags to items.
### Blocked?
 - Not blocked on anything right now

## Ben
### What was done
 - More on add/edit fragment
 - Basic structure for fragment navigation is done
### Need to
 - Backend for list population
 - Datapipeline
 - How to modularize fragment?
### Blocked
 - No blockage.

# Standup (2023-11-17)

## Josh

### Plan
- Sort filter ui
- Scanning research

### Block
- Moving

## Eric

### Done
- Not done much

### Plan
- Fix tags list selection

### Block
- Not blocked on anything

## Yunyang

### Plan
- Overwhelmed by course load

### Block
The course load

## Bach

### What I did
- Sort/filter infrastructure
- Fixed adding tag to the database

### Plan
- Finish sorting and filtering
- Help out with camera when done

### Block
- blocked on other courses

## Nikolai

### What he did
- Rearchitected the application. Made information sharing easier
- Bug fixes to all portion of the application
- Integrated the application

### Plan
- Research on camera stuff

### Block