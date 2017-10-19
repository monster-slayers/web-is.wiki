This project is part of semestral project for course PA165 (Java EE) taught at Faculty of Informatics, Masaryk University which is part of master degree studies for computer science students.

# Requirements (IS MUNI)
Official requirements for the project *Monster Slayer Agency* taken from IS MUNI are as follows:
>"The web application is an information system for employment agency for monster slaying heroes. It keeps list of available heroes with their personal data (names, skills, images), library of known monster types (zombies, dragons, basilisks etc) and their attributes (size, food, resistance to fire etc.), customer requests (location, number and types of monsters, offered award), and archive of jobs (assigned heroes, performance evaluation). The application helps to finds heroes suitable for a new job by matching skills of heroes with attributes of monsters."

# Proposed Solution
As suggested in the above, there is need for at least of 4 entity classes to satisfy the requirements. Those classes are `Hero`, `MonsterType`, `CustomerRequest` and `Job`. Also, from the additional requirements for the first milestone it is required to include at least 2 types of actors that will interact with the system. It is not specified who the actors should be. The team settled on having 3 types of actors, those being `Hero`, `Client`, `Manager`. All these will be specifications of an abstract class `User`.

## `User`
`User` is an abstract class used to represent a user of the system. This includes heroes, clients and managers.

## `Manager`
A manager manages the data in the database. They basically have the rights to view, add, modify and delete anything and everything.

## `Hero`
Hero is an employee of the agency who can be assigned to a job preferably based on his attack elements as certain types of monsters are weak against certain elements.

## `Client`
A client can create `ClientRequest`s, edit them an view their status.

## `MonsterType`
This class represents a type of monster that is known to the agency. By a "monster type" we understand a specific monster species of which there multiple individuals spawning around the world. Each monster has its specific attributes. The most important one is list of their weaknesses which can be used to assign just the right hero to accomplish the job of killing the monster's kind.

## `CustomerRequest`
This class represents a request from a client towards the agency to eliminate certain number of chosen types of monsters (as we like to call it - *a kill list*). The client also provides the location and offered reward for a job well done.

## `Job`
Class `Job` defines assignment of a hero to deal with a specific client request. If a hero fails his job, a new job can be created fo the same client request with a different assignee. This way we can take track of all the jobs and archive them as requested in the requirements.
