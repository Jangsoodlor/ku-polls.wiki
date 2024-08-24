# Goals
The goal of this iteration is to have a very basic poll web application that's capable of creating and displaying polls, as well as letting users vote and view the results of those polls.

# Milestones
1. Questions can be added and deleted either via the admin site or from the manage.py shell
1. Users can vote on polls via a basic user interface

# Features
1. An index page with a list of the most recent 5 polls
1. Users can vote on polls visible on the index page
1. Users can view the results of the polls they voted on
1. Polls will remain hidden from the users until the publication time.

# Acceptance Criteria
1. Users must encounter no errors while voting on a valid poll
1. Questions can be added and deleted either via the admin site or from the manage.py shell
1. Users must not be able to view polls before its publication date
1. Poll results are properly stored in the database. The poll result must not reset when users reload the page.