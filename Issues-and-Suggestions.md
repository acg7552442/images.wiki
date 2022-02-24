### Account Record Types
According to the README.md documentation on the main repository, there are five user types (hence, record types):
   1. Hero (Learner)
   2. Trainer
   3. QC
   4. Management
   5. Employer

*Current state: 
Only the Hero record type is declared and used.  Currently, Account has a self-lookup field, Trainer. 

*Suggestion: 
Add the other record types but prioritize Trainer and Management record types because these accounts create Curricula, as stated in README.md.  curricula. 

### Curriculum Object
*Current state: 
1. Curriculum object has no parent and has three children: Cohort, Account, and Titan. With only two custom fields, both optional - Name and Technology picklist, its main functionality is for association with a Cohort and with a grouping of Titans, both via lookup. Curriculum does not control the sequencing of Titans. It is realized through the **Required Titan** field of Titan.
2. Curriculum has no relationship with Skill object.
![curriculum](curriculum object.png)


*Consequences of Titans sequencing themselves:
1. There is at most one prerequisite (Titan) per Titan.  A Titan without prerequisites starts off a tree of Titans.
2. A Curriculum is associated via lookup with a Titan tree or a disjoint union of Titan trees.
3. Curricula cannot share Titans because of 1. If Curriculum A shares Titan 1 with Curriculum B, then both Curricula are superimposed because the prerequisite of Titan 1 in Curriculum A takes over. And this leads back to the root of Curriculum A. 


*Suggestions for the Curriculum Object:
1. Put a junction box between Curriculum and Titan to function as the Curriculum's mapping from Required Titan to the Requiring Titan. This allows multiple prerequisites per Titan and Titan sharing between Curricula. A Titan without prerequisites maps to Null. 

2. Curriculum must define the set of skills to be developed in the learners. Titans then execute the curriculum based on the skills. Put a junction box between Curriculum and Skill, defining the assignment of a skills set to each Curriculum instance.  Put another junction box between Curriculum and Titan that gives the assignment of a subset of the Curriculum's skills set to the Titan. 

3. Junction Curriculum with Project or Titan with Project. Final projects that integrate content and skills from the totality of Titans in the associated curriculum may be defined in the Curriculum object. Smaller projects may have better association with Titan. These are issues to further analyze. Nonetheless the junction boxes connecting to Project have to exist.

By giving Curriculum power to define what its skills and content, the junction boxes will facilitate revisions of curricula by curriculum-builders - the trainers and management.  


### Titan Object
*Current state: 
The data model had many-to-many relationship between Titan and Exam, each with self-lookups. The Data Model team agreed not to change anything and to focus on not breaking the logic of the existing program.   

![Schema Builder Current Titan-Exam Relationships](https://github.com/acg7552442/images/blob/673668b83d612539c921159603ac669e8d5b1f7e/titanExamRelationship.png)

Titan's **First Exam** field starts off a sequence of exams, continued subsequently by Exam's **Next Exam** field until the sequence ends.

*Consequence of Exams sequencing themselves:
1. The actual sequence is determined by the first exam.  If two Titans use the same first exam, as in reusing a diagnostic exam, then both will share the entire sequence.
2. Titans cannot share exams. If a Titan uses a first exam that is third in another Titan's sequence, then the two sequences are superimposed from the third exam to the end of the sequence because of the **Next Exam** field.  

*Suggestions for the Titan Object:
1. Place a junction box between Titan and Exam that represents the Titan's sequencing of exams.  The fields are Titan, Exam, and Rank of Exam in the Titan's sequence. 

2. Have Curriculum define the Titan's skills set. This is Suggestion #2 in the Curriculum Object section above. By doing this, skills-based weighting of exam scores can be directed by Titan. 

Giving Titan control over Exam facilitates revisions to exam grouping, sharing, and sequencing arising from trainer decisions or from curriculum changes.   Weighting exam scores by skills will be within the assigned skills assigned by Curriculum to Titan.

3.Because Titan exams assess content and skills learned by Hero, junction Titan with Video/Lecture Notes and junction Skill with Video/Lecture Notes. Titan must control the grouping/sequencing of videos and lecture notes. Again, this can be done with a junction box.

### Floating Objects
1. Job object
2. ?Flow? objects are not related to anything but User and only through system fields. 


### Optional Field/s that should be required
Exam Question object has an optional picklist field, Question Type, with no set default value. This field should always have a value.

### Lost fields

1. Exam Question object has a strange Missing Word? Checkbox field, occurring in the Core package. Missing_Word__c seems to be a type of question; therefore, it should be one of the Question Type Picklist  field's options in the Exam Question object. 


|Field Label| API Name | Data Type           | 
|-----------|----------|---------------------| 
|Missing Word?| Missing_Word__c  Checkbox,default false|
2. Feedback object has two fields with the same label, occurring in the Core package.
 
|Field Label| API Name | Data Type           | 
|-----------|----------|---------------------| 
|Fluency    |Fluence__c| Number(1,0),required|
|Fluency    |Fluency__c| Number(1,0)	     |

### Technology picklist field appears in multiple objects 