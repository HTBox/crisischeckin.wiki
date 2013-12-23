This page is aimed at defining a ubiquitous language for the project, in order to have a clear alignment between the business of managing volunteers in a crisis and the software project.

## Glossary
### Roles:
* **Volunteer**: Someone that helps at one or more disaster events.
* **Cluster Coordinator**: The person managing a cluster at one disaster event. The primary role of Cluster coordination is to ensure that humanitarian assistance programmes in any one geographic or thematic area of work do not conflict, overlap with, or result in major gaps in service delivery.
* **Humanitarian Coordinator**: The person that manages all clusters at one disaster event.
* **System Administrator**: someone from Humanitarian Toolbox that provides support.

### Concepts:
* **Disaster**: A sudden, calamitous event that seriously disrupts the functioning of a community or society and causes human, material, and economic or environmental losses that exceed the community’s or society’s ability to cope using its own resources. A disaster is identified by a disaster number (_DISNO_), where the first two digits of the DISNO indicate the fiscal year in which the event occurred; the 
last three digits are sequence numbers within the fiscal year. Numbers 001 through 100 are assigned to declared disasters and numbers 101 through 999 to undeclared disasters.
* **Volunteer Commitment**: A commitment made by a volunteer to be available for a particular disaster in the specified commitment time period.
* **[[Clusters]]**: An area of expertise defined by the UN under which humanitarian efforts at each disaster are managed. The list of clusters is managed by the UN, and will change or update very infrequently, if at all. Volunteers register under their area of expertise by cluster.

## Business Rules
A volunteer can commit to volunteer in a disaster for a specific time period.
* **closed question:** Does a volunteer commits for a specific cluster? currently the cluster is associated with the person (volunteer) at registration, can't the same volunteer commit to different disasters with different clusters? 
* **answer:** Volunteers will identify by cluster when they register. That is their area of expertise. It's very unlikely that volunteers will change clusters. There are not plans to support that kind of change at this time.
* **open question:** Can a volunteer commit for multiple disasters/clusters simultaneously? i.e. he is available for several clusters/disaster but later appointed to one of them
* **open question**: Is it required to specify the end date? what if the volunteer is available until further notice?

Currently, a disaster is defined by a disaster Id, name and whether it is active.
* **open question** Is the disaster name be unique? (this is the current implementation)
* **open question** What uniquely identifies a disaster? (Is it a DisNo described above?) [Bill Wagner] Good question, so far we'd like to have a unique 'friendly' name for volunteers'.
* **closed question** Do disasters have start date? end date? what are the formal terms? Can we deduce that a disaster is active if it only has a start date?
* **answer**: Obviously, they have a start date. We decided against an end date, but rather gave administrators the ability to 'close' a disaster site. We decided that because it's not easy to predict when a site will close. It would probably surprise many of the folks working on this app how long-lived some efforts are. There are still volunteers helping people recover from natural disasters that took place before 2008. 