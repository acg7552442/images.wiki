Current state of the data model:

# Account Record Types
According to the README.md documentation on the main repository, there are five user types (hence, record types):
   1. Hero (Learner)
   2. Trainer
   3. QC
   4. Management
   5. Employer

Current state: 
Only the Hero record type is declared and used.  Currently, Account has a self-lookup field, Trainer. 

Suggestion: 
Add the other record types but prioritize Trainer and Management record types because these accounts create Curricula. Any LMS revolves around curricula. 

# Curriculum Object
Current state: 
Curriculum object has no parent and has three children: Cohort, Account, and Titan. It has two custom fields, both of which are optional - Name and Technology picklist.  Accounts that have access to it are trainer and management. These are record types that are not yet implemented.

###Suggestion
Create more fields - Description, grouping and prerequisite-based sequencing of Titans, grouping of skills, and perhaps, grouping of projects.  




## Titan Object
   