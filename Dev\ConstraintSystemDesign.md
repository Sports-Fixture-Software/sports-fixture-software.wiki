# Constraint System Design

Discussed 26/09/2016
![Classes, Interfaces, and Signatures](http://i.imgur.com/JaXd2yp.jpg)

I'll try to explain this more while it's still fresh in my mind.

### ConstraintFactory
This is made up of two things: The Constraint enumeration and the ConstraintFactory class.

The Constraint enumeration is made up of all the names of the constraints, assigned to positive integer values. These are used as keys to map to constraint functions provided by the ConstraintFactory. 0 is reserved for MEETS_CONSTRAINTS, which is not mapped to any function, but is just a value returned by constraint checking functions when none of the constraints are violated.

ConstraintFactory is a class that houses methods that generate constraint functions according to required parameters. Each of the constraint functions generated must take in both an object that implements the FixtureInterface interface (shown above as ConTable) and the match proposed to place in the FixtureInterface. They must also return a boolean -- true for constraint met, false for constraint violated.

Every time a new constraint on fixtures is to be implemented into the program, the Constraint enumeration must have a new value added for it, and ConstraintFactory must have a new method to generate functions to check for it.
---
### Team (Requires further development)
The team interface has the members required to check for constraints. _Unlike the models we have, Team objects may have to be assigned to fixtures, possibly individually if needed. The class could stand to be renamed or reworked. These things in the Team interface may be added to Leagues and Fixtures in order for them to have customisable constraints._

The member "index" is the number used to refer to the team in the fixture generation. This may be replaced with the ID stored in the database later on.

The member "C" (standing for constraints map, may be renamed) is a hashmap that keys values from the Constraints enumeration above to functions used to check them for this team. This is initially populated by the constraints of the Team's parent global constraints (normally the fixture level constraints).

The member "constraintsSatisfied" is a method that runs the given FixtureInterface (a structure that can access specific Matches in a fixture) through constraint checks given the proposed Match (Match being a round, a home team index, and an away team index). The constraint functions are accessed via the member constraints map "c".

The member addConstraint is meant to replace a function mapped from "c" in order to allow a team to have a constraint unique from other teams in a league or fixture.

**Problems:** The question of where to put the constraintsSatisfied method and how to deal with updating local vs. global constraints do not have obvious answers. Potentially unique constraints are each on the levels of the Teams, Fixtures, and Leagues. constraintsSatisfied could be made independent of all three structures, but it would have to be given access to all of the teams' c maps, as well as the fixture and the league's c maps, on top of the FixtureInterface and the proposed match.

While this would be possible, populating the c map with initial functions may pose another carry-over problem. A league is created with a c map full of default constraint functions, those functions are altered a little, then teams are made. The teams are initialised with the same functions in their c maps as their parent -- the league. Some teams then have some of those functions replaced with new ones. The league updates its functions and has to permeate those changed to the teams without overwriting unique constraints. In a related matter, the leagues have to have their rules used where the teams have not been overwritten specifically and have to receive new league constraints in a similar manner to the teams.

_We're working with two different hierarchies here:_ The League above the equal teams and fixtures of the database versus the League -> Fixture -> Team hierarchy of the constraints. This will require some more work.

There may be some ways to do this, perhaps by having a second c map that maps to a flag for whether the constraint accepts its parent's version or its own. Alternatively, we could have some team-specific data stored on the fixture level, initially imported from the real teams themselves. Both of these approaches have problems.

**Current Solution To C Maps:**  
Each team and fixture has two C maps. One for constraints on its level and one for constraints on the above level.

Team-level constraints are stored in one C map in each team. This is checked first when iterating through constraints.

Fixture-level constraints are stored in a C map in each fixture. This is supplied to the second C map in each team by the fixture when the fixture is instructed to generate. If the team-level map does not have a constraint, this map will be checked per team during generation.

The league-level constraints are stored in a C map in each league. This is supplied to a second C map in fixtures when updated or when a new fixture is created. When a fixture is generated, it overlaps a C map of its own constraints over the top of the league level constraints before propagating the result to teams.

This ensures that all teams will have a complete set of constraints in order of precedence when they need them during specific fixture generation.