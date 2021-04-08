# User Story 1
log in Page
## Acceptance Criteria:
-The Login page contains the following input data fields

->email address
->password

-After the user has entered those details, the user(Patient/Doctor) will be logged into the Mobile Patient Tracker App

### User Story 2
Standard Patient's Registration Page
#### Acceptance Criteria:
-The registration page for the Patient contains the following input data fields to enter.

-> first name
-> last name
-> Location(can use Geo-location API)
-> Phone number
-> email address
-> Preferred Password, which will be stored hashed

-  after filling in all that information the system will create a new account for the Patient user in the Mobile Patient Tracker System

##### User Story 3
 Doctor's Registration Page
###### Acceptance Criteria
- The registration page for the Doctors contains the following input data fields to enter.
--> first name
-> last name
-> Qualification(Specification of where they obtained the qualification)
-> Specialization
-> Phone number
-> email address
-> Preferred Password, which will be stored hashed

-  after filling in all that information the system will create a new account for the Doctor user in the Mobile Patient Tracker System

####### User Story 4
Patient's Homepage
######## Acceptance Criteria
- Here in the patient's homepage there should be a details form which will display various information about that patient like:

-> Patient's first and last name 
-> Patient's Location 
-> Patient's previous visits record 
-> Patient's appointments/bookings with doctors

######### User Story 5
Doctor's Homepage
########## Acceptance Criteria
- Here in this homepage there should be a display/view of details about the doctor user of information such as:

-> Doctor's first and last name 
-> Doctor's qualification( with specification on where the qualification was obtained) 
-> Doctor's Specialization 
-> Doctor's contact details

- Also in this homepage there should be a display/view of the lists of patients which are clickable.

########### User Story 6
Details page of patients from within the doctor's homepage
############ Acceptance Criteria
- There should be able to display the details about the patient's visits, such as:

-> Name on the patient 
-> Date of patient's visit 
-> Reason of the visit( Which will directly correlate to the doctor's specialization)
-> Disease history
-> Treatment Costs
