Welcome to the Monsters Slayer Agency Web-based Information System.

# Evaluation
As an evaluator you can refer to these wiki pages if you are uncertain about some of our solutions and specific implementations. We will try to explain here as much as we can. Especially [About Project page](https://github.com/monster-slayers/web-is/wiki/About-Project) may be helpful to you.
## No unit tests for repository objects?
As we extended our repository interfaces ("daos") by `CrudRepository` implementation of these interfaces is up to Spring Framework. Thus we are not implementing the unit tests for those as one does not write unit tests for others implementation. Instead we sufficiently covered by unit testing our entity classes.