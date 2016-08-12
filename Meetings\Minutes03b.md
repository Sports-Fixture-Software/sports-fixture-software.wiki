# Minutes for Meeting 03b
<dl>
  <dt>Date Time</dt>
  <dd>12-Aug-2016,  03:40pm - 04:10pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Inkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Monday 15-Aug-2016 05:00pm at Level 4 Inkarni Wardli, University of Adelaide</dd>
</dl>

## Discussion
1. Discussed UI enhancements to the 'add league' feature using a bootstrap callout.
1. Discussed model-layer database service design:
 1. Create a parent database service that just opens, returns and closes the database.
 1. Create league service that handles league API. Then a team service that handles a team API, etc.
 1. The league service will have a `constructor(DatabaseService)` where DatabaseService is auto-injected via Angular2 Inverse Of Control (IOC) injector.
1. Object-Relational Mapping (ORM):
 1. Not many good ones for node.js.
 1. Investigate. Discussed there are basic ORMs that do the type handling, and advanced ORMs that provide a hierachical object, and when you access a field, that field is lazy loaded from the database. e.g. league data:

    ```
    {
      id : 1,
      name: 'SANFL',
      fixtures: [ <lazy loaded on access> ]
    }
    ```

 1. Aim for an advanced ORM if possible.
1. Discussed future database API. Each feature implementer creates the database API they need. Or if you want someone else to do it (Craig has some knowledge in databases), then create new 'task' issue for the API you need and assign to a team member.

## [Sprint 2](https://github.com/serp2016/sanfl/milestone/2) Retrospective
### What went well
1. Features implemented (league list)
1. git & github worked well, including branching, pull requests, merging.
1. Good team communication
1. Team members always had a task to do, and it was clear what tasks were assigned to you
1. Slack's 'Howdy' bot works well

### What didn't go well
1. Some features/issues blocked by waiting for team to implement an API
1. Pull request reviews were slowish

### What could we improve
1. Aim to allow 2 days to conduct reviews. If reviewers haven't completed review in 2 days, ping the reviewers on the Slack channel. Best to ping in the morning 9am after the 'Howdy' bot stand-up meeting.
  
## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Craig, Louis, Michael | Conduct Sprint 3 and prepare a demonstration application for meeting on 26-Aug-16 3:00pm | 26-Aug-16 |