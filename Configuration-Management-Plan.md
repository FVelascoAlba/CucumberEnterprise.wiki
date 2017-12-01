**1. INTRODUCTION**


This CMP template is designed to provide a standard outline and format for CMPs so that reviewers, approvers, and users of CMPs know where to find information.

The ambit of this document is the project Spotif and it establishes a plan to manage the products of the project, including the deliverables of the software and its documentation.

The baseline of this project are the outputs of the iteration defined in the elaboration phase.


**2. CRITERIA FOR THE IDENTIFICATION OF THE CONFIGURATION ELEMENTS UNDER THE CM PLAN**

For this project the configuration elements are the output of each iteration defined in the UDP planning.


**3. CONSTRAINTS AND ASSUMPTIONS AFFECTING THE PLAN**

Constraints affecting and guiding the CM process are defined in the section 5 of the “Defined Processes” documentation.


**4. RESPONSABILITIES AND AUTHORITIES OF THE PLAN**

Every member of the project is able to make commits to the Github platform, but only if it’s planned to make that commit. So that in the section 8.Planned activities, Agenda and Resources, there will be an agenda for all the commits and the one in charge of doing so.

The maximum authorities and only ones that can modify this agenda are the Director and the Project Manager of this Proje



**5. PROJECT MANAGEMENT**

The format of the versioning for this project will be the following: Major.Minor.Patch, being:
* Minor: The number of the iteration.
* Patch: Each change in each iteration.


**6. PLANNED ACTIVITIES, AGENDA AND RESOURCES**

The Organization have planned the following deliverables for each iteration and the members in charge:

![](https://github.com/Velaskus/CucumberEnterprise/blob/iteration_0/dad27dfca83cf1c6dcde555a0502e038.png)



**7. MAINTENANCE OF THE CM PLAN**

There is not an exact time to make changes to the project, the organization will make the necessary changes when they are necessary. 
This plan will be reviewed at the beginning of each phase, modified if necessary, approved by the director and project manager and distributed to every member.


**8. VERSIONS**

There are the following iterations in the project which include different versions. The organization cannot preview the errors which are going to appear in every version. In some iterations, there are two use cases instead of one, but the version for both of them will be the same because the organization considers that they are the same.

* Iteration 1
	
		Use case 1. Versions: 1.1.0 → 1.1.5

* Iteration 2
		
		Use cases 3 & 7. Versions: 1.2.0 →  1.2.6

* Iteration 3

		Use case 5. Versions: 1.3.0 → 1.3.4

* Iteration 4

		Use cases 4 & 8. Versions: 1.4.0 → 1.4.7

* Iteration 5

		Use case 2. Versions: 1.5.0 → 1.5.5

* Iteration 6

		Use case 9. Versions: 1.6.0 → 1.6.2

* Iteration 7

		Use case 10. Versions: 1.7.0 → 1.7.4

* Iteration 8 

		Use cases 6 & 11. Versions: 1.8.0 → 1.8.6


**9. CHANGES CONFIGURATION**

When the project owner wants to propose something to be done, he asks to the director to the project if that can be done. The director needs to ask to the rest of the team if that proposal can be done and how much it would cost. Whatever they say “yes” or “no”, the director has to tell back the project owner what he/she have decided.

Whenever there is an error, or something that was proposed have to change because it cannot be done, the error and the decisions taken to solve it have to be properly documented in a README text file. Those kind of changes are not needed to be approved by the Director of the Project, as they will be done by the Project Manager because it is his responsibility. 


**10. CONFIGURATION ITEMS**

Every configuration item of the project is an artefact which corresponds to a Maven module of a Maven project. Every iteration of the project has its Maven module, which includes the version of the product implemented in that iteration, the documentation, a README text file, the diagrams of the project, the defined processes, the pom.xml file.

