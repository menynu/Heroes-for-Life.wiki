![Project](https://user-images.githubusercontent.com/52243163/82811643-e9ec8c00-9e99-11ea-8210-6f5c52f8ce67.jpeg)
***
#### Main actors:
* Manager (Director of association)
* Volunteers
* Candidates
***
|*Name|Registration*|
|--|--|
|Brief Description|The candidate registers in the DB system, choosing a destination and date for a trip|
|Actors|Candidates|
|Pre-conditions|The actor must have an email and a valid phone number|
|Basic Flow|1. Enter full name <br> 2. Enter an email address <br> 3. Choose gender <br> 4. Enter age <br> 5. Enter home address <br> 6. Enter cellphone number <br> 7 Choose date and destination for the desired trip <br> 8. Fill extra information about previous military or national services <br> 9. List the languages the candidate is fluent in <br> 10. Press on the Submit Button <br> 11. If all the appropriate fields have been filled, the candidate will  be registered successfully, and his details will be saved in the database|
|Post-condition|The candidate will receive an SMS verification message saying the registration was successful|
|Exception Flow|11. If there were any empty fields when the Submit Button was pressed, an error message will pop that tells him to Please fill in all required fields|

**
|**Name**|**Login**|
|--|--|
|Brief Description|The actor login into the DB system|
|Actors|1.Volunteers<br>2. Manager (Director of association)|
|Pre-conditions|The actor must to have a user name and password|
|Basic Flow|1.Enter a username<br> 2. Enter password <br> 3. Press on the button login <br> 4. If the login has been successfully performed, the user will be allowed to log in accordingly|
|Post-condition|Authorized user permission to log in|
|Exception Flow|4.if the access is not approved, an error message will be displayed accordingly.|

**

|**Name**|**Update Interview Meeting**|
|--|--|
|Brief Description| Volunteers can update the interview meeting's date and time for each individual candidate . (Part of "Tracking the Candidate use-case")|
|Actors| 1. Volunteer| 2. Candidate | 3. DB.|
|Pre-conditions|  1. The volunteer must be logged in. | 2. The candidate must exist in the DB.|
|Basic Flow|1. The volunteer enters the system <br> 2. The volunteer chooses the candidate by ID field <br> 3. The volunteer sets a valid meeting date for the interview <br> 4. The volunteer sets a valid meeting time (hour) for the interview <br> 5. The volunteer presses the "Update information" button|
|Post-condition| The interview date and time are now now set and saved in the database|
|Exception Flow| 5. If the volunteer fails to fill in a valid date or time for the interview, an error message will pop up and he cannot update the information |


**


|**Name**|**Update Candidate Status**|
|--|--|
|Brief Description| Volunteers can update the candidate's status regarding his attendance to the interview . (Part of "Tracking the Candidate use-case"|
|Actors| 1. Volunteer| 2. Candidate | 3. DB.|
|Pre-conditions|  1. The volunteer must be logged in. | 2. The candidate must exist in the DB.|
|Basic Flow|1. The volunteer enters the system <br> 2. The volunteer chooses the candidate by ID field <br> 3. The volunteer assigns a valid status update for the candidate (Coming/not coming to the interview, attended the interview, or if any contact has been made with the candidate, etc.) <br> 4. The volunteer presses the "Update information" button|
|Post-condition| The candidate's status will be updated and his status will be saved in the database|
|Exception Flow|4. If the volunteer fails to fill in a valid status for the candidate, an error message will pop up and he cannot update the information | 


**

|**Name**|**Generating Reports**|
|--|--|
|Brief Description| User may edit or generate statistic reports |
|Actors|1.Manager <br>2. Volunteers|
|Pre-conditions|The actor already logged in to gain permission |
|Basic Flow|1.Select one of the desired tabs for statistic <br> 2. Press generate report <br> 3. Get statistic (SQL queries) <br> 4. (Optional) Send report to mail <br> 5. **(Volunteer):** <br>   a. Select expedition <br>   b. Edit if contact has made\changed <br>   c. Press save <br> 6. **(Manager):** <br>  a. Select by volunteer <br>   b. display last changes|
|Post-condition| The volunteer/manager will now have a statistical report to display regarding any query he chooses |
|Exception Flow|3.If the query is empty (might be because of new expedition) message will appear |

**

|**Name**|**Add Delegation**|
|--|--|
|Brief Description|The Manager can add a delegation to the list of delegations |
|Actors|1.Manager (Director of the Association)| 2. DB
|Pre-conditions|The actor already logged in to gain permission |
|Basic Flow|1. Give a name to the new delegation <br> 2. Appoint a registration-deadline date for the new delegation <br> 3. Click on the "Add Delegation" button|
|Post-condition| The delegation will now be part of the options to which a candidate can sign up for, and will be in the Database |
|Exception Flow|1. If the manager does not give the delegation a name, he cannot add it <br> 2. If the manager does not assign the delegation a valid deadline date for registration, he cannot add it |

**

|**Name**|**Add User**|
|--|--|
|Brief Description|The Manager can add a user to the application, whether it is a Volunteer or a Manager |
|Actors|1. Manager (Director of the Association)|2. Volunteer
|Pre-conditions|The actor must be already logged in to gain permission |
|Basic Flow|1. Write the email address of the new username <br> 2. Give the new username a temporary first password <br>3. Assign the new user a delegation to be in charge of <br> 4. Choose what type of admin the user will be (what permissions he will have access to), a (1)Volunteer or a (2)Manager | 4. Click on the "Add User" button|
|Post-condition| The new user will now have access to the application and will have the same permissions as any other Volunteer or Manager; he will also be added to the Database as an admin |
|Exception Flow|1. If the manager does not give a valid email, he cannot add it <br> 2. If the manager does not assign a valid password, he cannot add it | 3. If the manager does not assign a valid Delegation to the user, he cannot add it

