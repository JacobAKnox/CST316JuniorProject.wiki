**Team Members:** Jacob Knox, James Lawrance, Joseph Ten Eyck, (rest of names ...)

Our website prototype project for Junior Project Fall Term.

A game where you guess the country containing a city name that exists in both the USA and the unknown country. Wordle-like, a single problem per day.

Implements one use case of the overall website concept.

# Use Case

**Main Flow:**
1. Player navigates to the page and clicks play
2. System prompts with a tutorial
3. User acknowledges tutorial
4. System shows game
5. user inputs correct country or territory name
6. system shows country and city and score
7. user confirms
8. system shows statistics

**Alternate flows:**

**1a:** user has previously dismissed tutorial
1. User hits play
2. Go to 4

**1b:**  User has finished game for today
1. User hits play
2. Go to 6

**1c:** User is continuing a game
1. User hits play
2. System shows game with previous guesses and hints on the side
3. Go to 5

**5a:** User inputs incorrect guess
1. User inputs an incorrect guess
2. System shows a hint and guess with cardinal direction to correct answer on the side
3. Go to 5

# Meeting Notes

All meeting notes are listed below. Newest meeting notes at the top, oldest at the bottom.

## 051223

**Work Done:**

- Database bug fixing
- Went over user stories

**Before Next Meeting:**

- Aim to have all user stories implemented
- If you're done with/at a stopping point of your current user story, pick up a new one and work on it

**Next Meeting Agenda:**

- Check on user stories
- Resolve any problems with current work

## 021223

**Work Done:**

- Went over user story progress
- Went over updated UI Figma
- Went over infopanel data modification

**Before Next Meeting:**

- James add ability to modify infopanel via webpage
- Install MongoDB
- Try to have about half of a 2nd user story completed
- When you complete a user story, make a post on discord letting everybody know
- If you have problems, let everybody know ASAP so we can get them fixed

**Next Meeting Agenda:**

- Check on user stories
- Resolve any problems with current work

## 281123

**Work Done:**

- Looked over Figma of app UI
(https://www.figma.com/file/rmOqAJqnxKIS2PgqbMbyzt/Junior-Project-1?type=design&node-id=0%3A1&mode=design&t=Ylz2Lt8ynOTQ0oeS-1)
- UI notes & changes in #mock-ups as mockup_notes_1.txt
- Switched database to MongoDB

**Before Next Meeting:**

- Have your user story done or almost done by next meeting

**Next Meeting Agenda:**

- Go over everyone's work
- Make sure we merge work into Github repo properly
- Assign remaining user stories
- Go over revised Figma presentation

## 251123

**Work Done:**

- Jacob added rest of user stories
- Assigned Joseph to "Game Main Page" user story
- Assigned Freddy to "Show Statistics and Score" user story
- Assigned James to "Display Previous Guesses and Hints" user story
- Assigned Jacob to "Submitted Guess" user story

**Before Next Meeting:**

- Get started working on your assigned user stories
- Come prepared with questions/problems for next meeting

**Next Meeting Agenda:**

- Go over the work we've done so far
- Go over problems we've encountered so far & any questions

## 211123

**Work Done:**

- detailed use case, alternate flows
- created github project board
- created github wiki, james maintains wiki
- created user story template on project board
- created user stories in "to-do" state of project board
- assigned team members to items on project board

**Before Next Meeting:**

- Think of additional user stores we might need
- Jacob figures out how to import dataset to database
- Joseph works on high-level sketch
- Learn React, NextJS
- If you want to get started on a story, assign yourself on the project board, feel free to begin building stuff

**Next Meeting Agenda:**

- Update from Jacob on getting data (might just put it in discord)
- Finish up any additional user stories
- Assign team members to user stories