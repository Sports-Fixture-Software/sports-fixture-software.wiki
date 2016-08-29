# Minutes for Meeting 05b
<dl>
  <dt>Date Time</dt>
  <dd>26-Aug-2016,  03:30pm - 04:15pm</dd>

  <dt>Location</dt>
  <dd>4.36 Meeting Room, Level 4 Inkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Monday 29-Aug-2016 05:00pm at Level 4 Inkarni Wardli, University of Adelaide</dd>
</dl>

## [Sprint 3](https://github.com/serp2016/sanfl/milestone/3) Retrospective
### What went well
1. More story points completed in [Sprint 3](https://github.com/serp2016/sanfl/milestone/3) than [Sprint 2](https://github.com/serp2016/sanfl/milestone/2)
1. Good client demonstration at end of sprint
1. Good team communication
1. It was clear what tasks were assigned to you

### What didn't go well
1. Some features depended of other features. And the other features were not implemented yet.
1. Version increase in Angular framework caused problems
1. Some inconsistency with getters/setters
1. A task was estimated without the team reviewing & agreeing on the estimate

### What could we improve
1. Increases in version to major framework components to be handled by a separate issue
1. All task estimate changes must be reviewed & agreed by all team members either in team meetings or slack channel
1. Reach common agreement on getters/setters

## Discussion
1. Agreed on: if just getting/setting a private variable, don't use a getter/setter. If doing more - for example, the models call the superclass - getters/setters are ok.
1. Agreed on: use typescript's 'parameter properties' [Ref 1](https://www.stevefenton.co.uk/2013/04/stop-manually-assigning-typescript-constructor-parameters/), [Ref 2](https://www.typescriptlang.org/docs/handbook/classes.html#parameter-properties)
1. Discussed the fixture generator
 1. Agreed to have a service
 1. Possible to create a driver to test the fixture generator via the command-line. For example `node driver.js`
1. For the match-up constraints, start with a list view because it is easier. Can do calendar view later if time.
1. Our aim is 70 story points per fortnight
1. Regarding the Add Fixtures, move start date and end date into the edit fixtures details.
1. Discussed design of edit fixture details.
 1. Design to be the same as edit league details.
 1. Routes will be:

    ```
    /league/1
    /fixture/2
    ```

 1. Routes like this will lose auto-breadcrumb, but we can manually track breadcrumbs. Suggest a breadcrumb service with push & pop operations.
 1. This design was chosen because: league component owns the left nav menu. The fixture child (shown in pink) cannot change the parent left nav menu (without hacks). The chosen design: the fixture component replaces the league component (shown in yellow).  
 ![Component Layout](https://github.com/serp2016/sanfl/raw/misc/wiki/doc/wiki/component_layout.png)
1. Discussed how 'Round' (Model layer) will be populated.
 1. At fixture creation, no 'Round's are created.
 1. If a round constrainted entered by the user, then the 'Round' is created, together with the associated 'RoundConfig'
 1. When fixture is generated, the fixture generated fills in the 'Round' gaps.
1. For Sprint 4, the match-ups page should be a list showing columns: Round number, Date, Ordered list of who plays who.

![Entity Relationship](https://github.com/serp2016/sanfl/raw/f646ed9ee8e4d41b61c9136006597012cf7a6693/doc/design/model_entity_relationship.png)