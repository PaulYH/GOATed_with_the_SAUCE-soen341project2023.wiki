# Entities
## IdentityUser
This entity is an ASP.NET Core class which is used in the login and authentication features of the Blazor Server template available in Visual Studio. It is also the parent class of the Student, Employer, and Admin entities detailed below. More information on IdentityUser is [available on the ASP.NET Core documentation page.](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.identity.entityframeworkcore.identityuser?view=aspnetcore-1.1)
## Student
The Student entity is derived from the IdentityUser class, and features properties pertaining to the career candidates that use the CSA Platform.
### Properties
* FirstName (string)
* LastName (string)
* StudentNum (string)
* University (string)
* Program (string)
## Employer
The Employer entity is derived from the IdentityUser class, and features properties pertaining to employers seeking candidates through job posts.
### Properties
* CompanyName (string)
## Admin
The Admin entity is derived from the IdentityUser class, and features properties pertaining to platform administrators.
### Properties
This class does not have any unique properties at this time, it exists simply to distinguish this type of user form the others so it can more easily be given all permissions.
## JobPost
The JobPost entity serves as the object generated every time a user logged in as an Employer create a new job posting. It is visible or hidden from Student users based on its status, and offers information about the job provided by the Employer.
### Properties
* Id (int, unique)
* JobTitle (string)
* CreationDate (DateTime)
* ExpirationDate (DateTime)
* Status (enum)
* Location (string)
* JobType (enum -> **Onsite, Hybrid, Remote**)
* Salary (decimal)
* Description (string)
## JobApplication
The JobApplication entity is created by any user logged in as a Student, and associated with exactly one JobPost entity. It contains information about the candidate application, including the ability to attach a resume to it. This entity is then available to be viewed by the Employers who created the job post it is tied to.
### Properties
* Id (int, unique)
* CreationDate (DateTime)
* Status (enum -> **Submitted, Selected, Rejected**)

## Entity Relationship Diagram
![CSARelationshipDiagram](https://user-images.githubusercontent.com/98189487/218918639-475470a8-a22e-402d-8325-70a0af58ca4a.png)
