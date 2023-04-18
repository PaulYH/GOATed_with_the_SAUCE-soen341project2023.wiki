# Acceptance Tests for User Stories


## UAT-01 (Admin Account)

### Description
Test results for User Story 1 will be documented here.

### Test Steps
_Login Into Admin Account_

    1. I click on the "Log In" button on the main page.
    2. I am directed to the account login page.
    3. I enter my admin credentials.
    4. I click on "Enter" button.
    5. I am logged in my account.

### Expected Result
You should be able to log in as an admin.

### Actual result
Everything worked as expected. I was able to log in as an admin by using admin credentials. 

### Status
- _Login Into Admin Account_- pass

### Additional Comments
The admin login credentials are:
- Username: admin@localhost
- Password: admin

## UAT-02 (Job Applications)

### Description
Test results for User Story 2 will be documented here.

### Test Steps
_Checking the Job Application_

    1. I log in into my employer account. 
    2. I click on job applications button.
    3. I am directed to the application page with the list of applications.
    4. I see the list of applications along with names and date of application.
    5. I click on interested application and I see the short description of it.
    6. I want to see the full information about the person who applied ,therefore I click on it in order to get more details.
    7. I am directed to the application page and I see more details about the person who applied, his/her resume and other relevant information.  

### Expected Result
You should be able to log in as employer and see the list of applications along with short description of each application.

### Actual result
Everything worked as expected. I was able to log in as employer, access the job application, and view the applicant's information. 

### Status
- _Checking the Job Application_ - pass


## UAT-03 (User Profile and Resume)

### Description
Test results for User Story 3 will be documented here.

### Test Steps
_Account Creation_

    1. I click on the "Sign Up" button on the main page.
    2. I am directed to the account creation screen.
    3. I enter my new account credentials.
    4. I click on "Confirm" button.
    5. My account has been created.
 
_Account already exist_

    1. I click on the "Sign Up" button on the main page.
    2. I am directed to the account creation screen.
    3. I enter my new account credentials.
    4. I click on "Confirm" button.
    5. I am redirected to the same account creation page because my Username already exists on the database.
    6. I enter my new account with different credentials.
    7. My account has been created.
   
_Resume_

    1. On my personal profile page, I click on the upload box under my resume.
    2. The site prompts me to select a file to upload.
    3. I upload the PDF file of my Resume.
    4. My resume is uploaded to my profile.

_Resume already exists_

    1. On my personal profile page, the box to upload my resume doesn't exist, as a previous resume is already there.
    2. I click on the "Delete" button to delete the previous resume.
    3. I now click on the upload box under the resume
    4. The site prompts me to select a file to upload.
    5. I upload the PDF file of my Resume.
    6. My resume is uploaded to my profile.
    
_PDF File size too big_

    1. On my personal profile page, I click on the upload box under my resume.
    2. The site prompts me to select a file to upload.
    3. I upload the PDF file of my Resume.
    4. The upload fails due to the file size being too big
    5. I upload the PDF file of my Resume which has a smaller size.
    6. My resume is uploaded to my profile.

### Expected Result
You have created an account as a student. You have uploaded your resume and checked if it already exists. Also, you can see if your PDF size is too big. 

### Actual result
Everything worked as expected.  I was able to create an account (as a student or an employer). I was able to determine whether the account already exists, proving that the email is already in the database. I was able to upload the PDF file of my Resume. I was able to see of the PDF is too large. 


### Status
- _Account Creation_ - pass
- _Account already exist_ - pass
- _Resume_ - pass
- _Resume already exists_ - pass
- _PDF File size too big_ - pass


## UAT-04 (Job Posts)

### Description
Test results for User Story 4 will be documented here.

### Test Steps
_Post New Job Offer_

    1. I click on "Log in" button
    2. I enter my account credentials
    3. Having logged in successfully, I click on "New Job Offer" button
    4. I properly fill out requested information in the job offer form
    5. I click "Submit"
    6. The job offer is now posted on the job board

### Expected Result
You should be able to log in as employer and post a job offer without any issue. 

### Actual Result
Everything worked as expected. I was able to log in as an employer. Then, I was able to post a "New Job Offer" and I saw it on job board.

### Status
- _Post New Job Offer_ - pass


## UAT-06 (Search Bar)

### Description
Test results for User Story 6 will be documented here.

### Test Steps
_Search by using the search bar_

    1. I log in as student. 
    2. On the side bar, I click on "Jobs". 
    3. I see the "Job Posting" page with multiple job postings. 
    4. I click on search bar and then I am able to type the position title in the search bar. 
    5. I am able to find the position I am interested in. 

### Expected Result
As a student, you should be able to search in "Job Posting" page the position you are interested in by using the search bar. 

### Actual Result
Everything worked as expected. I was able to log in as student. Then, on the "Job Posting" page, I was able to search for jobs by entering the title of the position in the search bar.

### Status
- _Search by using the search bar_ - pass

## UAT-07 (Extended Email Notification)

### Description
Test results for User Story 7 will be documented here.

### Test Steps
_Send the email notification_ 

    1. I log in as an employer.
    2. On the side bar, I click on "Jobs". 
    3. I see the "Job Posting" page.
    4. I click on one of my postings.
    5. I see the job posting I selected. 
    6. I click on "Applications" button.
    7. I see all applications for that job posting.
    8. I click on one of the applications.
    9. I see more details about the applicant.
    10. I click on Accept/Reject button.
    11. I see the text box where I type my custom email.
    12. I successfully sent this email to the applicant. 

### Expected Result
As an employer, I am able to send the custom email to the applicant if he or she is selected by using the text box while accepting or rejecting his or her application. 

### Actual Result
Everything worked as expected. I was able to log in as an employer, then open applications page. I was able to click on the application I'm interested in and I saw more details about the applicant. Finally, I was then able to send a personalized email while approving/rejecting the candidate. 

### Status
- _Send the email notification_ - pass
