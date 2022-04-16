Kahoot-like Web App (Team based time sensitive Quiz App)
--------------------------------------------------------

1. List of API
--------------

GAME SETUP
- create a game session - user, name, url, picture (optional) 
- create question - user, game_session_id, question, 4 answers, 1 right answer, 1 pictures
- update a game session - game_session_id, user,name, pin (optional), delete (optional), status (optional), game_url(optional), game_pin (url), picture (optional)

USER & TEAM
- register user - name, team_id, game_session_id
- create team - name, creator(user), game_session_id, picture
- update team - team_id, name, picture (optional), status (optional)
- change user team - user_id, team_id, game_session_id 

PLAY THE GAME
- answer question - user, question, answer, time
- update the question once the question is finished

OTHERS
- get points leaderboard 
- get list of game sounds
- update list of game sounds


2. Database structure
---------------------

GAME_SESSION 
- game_session_id
- creator_id
- name 
- game_sound
- game_pin 
- game_url 
- picture
- status
- created
- updated 

SCORE
- score_id
- game_session_id
- team_id
- score
- updated

USER
- user_id
- name
- team_id
- game_session_id
- pin 
- created
- updated
- status 

TEAM
- team_id
- name
- game_session_id
- creator
- picture
- created
- updated
- status 

USER_TEAM
- id
- team_id 
- game_session_id
- user_id

QUESTION
- question_id
- user_id 
- game_session_id
- question
- answer-a
- answer-b
- answer-c
- answer-d
- correct_answer
- picture
- status 
- revealed_time
- finished_time 




