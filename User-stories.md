**1. Users can create their own to-do**

As a User.

I want to create my own to-do list.

So that I can keep track of my tasks.

Acceptance Criteria:<br>
    Given that I'm an authenticated user.<br> 
    When I enter the web and create a to-do list.<br>
    Then the web shows the page to add the to-do list and after that the created to-do appears on            the web page.


**2. Users can edit their own to-do**

As a User.

I want to edit my own to-do.

So that I can update or change the tasks.
Acceptance Criteria:<br>
    Given that I’m an authenticated user.<br>
    When I enter the web and edit a to-do list.<br>
    Then the web show the page to edit the to-do list<br>
    Click Save then the edited to-do list appears on the web page.<br>

**3. Users can delete their own to-do**

As a User.

I want to delete my own to-do.

So that I can discard the tasks.
Acceptance Criteria:<br>
    Given that I’m an authenticated user.<br>
    When I enter the web and select a to-do list.<br>
    Then I delete an existing to-do list.<br>
    The web shows the page without the deleted to-do list.<br>

**4. Missing task will be in a Missing tab.**

As a User.
I want to see the task that is missing.
So that I know which task I forgot to do.

Acceptance Critiria:
	Given that I am an authenticated user and there is a task that passed the deadline.
	When I enter my own to-do list.
	Then the to-do list should display the task that went missing in the missing tab.

**5. Finished work will be shown in History tab**

As an authenticated user.
I want to see my work history.
So that history tab will remind me of what I have done.

Acceptance Criteria:
	Given I am an authenticated user 
When I had finish the tasks 
Then I should be able to see the past tasks that I finished in the history tab

