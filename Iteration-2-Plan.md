# Goals
The goal of this iteration is to add the poll's option to have an end date. As well as having a default value for publication date and some user interface and security improvements.

# Milestones
1. The question's end date can be set
2. Have a default value for the poll's publication date
3. Improved the site navigation so that the users would not have to rely on the web browser's back and forward buttons
4. Configuration data is externalised

# Features
1. The poll creator can set the question's end date.
2. Have a default value for the poll's publication date, which is the date and time when the question is created.
3. Visitors will be redirected to the poll's index page when accessing the base URL
4. Visitors can go back to the index page from the detail and the result page by clicking “Back to List of Polls” link
5. Visitors who try to access closed polls or polls that aren't published yet will be redirected back to the index page
6. Users can navigate between pages without relying on the browser's back and forward buttons

# Acceptance Criteria
1. Users must not be able to vote after the question's end date
2. Users must be able to navigate around the site without having to rely on the browser's back and forward buttons
3. Users must be redirected to the poll's index page when accessing closed or not published polls
4. Users must be redirected to the poll's index page when accessing the base URL
5. The configuration data is externalised