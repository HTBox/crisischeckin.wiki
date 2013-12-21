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
* **[[Clusters]]**: A group of organizations coalescing around a common sector of humanitarian relief and work together in a spirit of partnership and inclusivity. Each global level cluster has a _lead agency_ which organizes coordination, strengthens preparedness, and acts as the provider of last resort for each major response area. Lead agencies are usually large UN agencies, such as the High Commissioner for Refugees or the World Food Program, capable of facilitating the coordination of all humanitarian actors, including local and national non-government organizations.  

## Business Rules
A volunteer can commit to volunteer in a disaster for a specific time period.
* **open question:** Does a volunteer commits for a specific cluster? currently the cluster is associated with the person (volunteer) at registration, can't the same volunteer commit to different disasters with different clusters?
* **open question:** Can a volunteer commit for multiple disasters/clusters simultaneously? i.e. he is available for several clusters/disaster but later appointed to one of them
* **open question**: Is it required to specify the end date? what if the volunteer is available until further notice?

Currently, a disaster is defined by a disaster Id, name and whether it is active.
* **open question** Is the disaster name be unique? (this is the current implementation)
* **open question** What uniquely identifies a disaster? (Is it a DisNo described above?)
* **open question** Do disasters have start date? end date? what are the formal terms? Can we deduce that a disaster is active if it only has a start date?