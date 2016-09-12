# Minutes for Meeting 07b
<dl>
  <dt>Date Time</dt>
  <dd>9-Sep-2016,  03:30pm - 04:15pm</dd>

  <dt>Location</dt>
  <dd>4.36 Meeting Room, Level 4 Inkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Monday 12-Aug-2016 05:00pm at Level 4 Inkarni Wardli, University of Adelaide</dd>
</dl>

## [Sprint 4](https://github.com/serp2016/sanfl/milestone/4) Retrospective
### What went well
1. Client is happy with the application
1. We are following the process as detailed by Christoph on slack #general.
1. Good team communication
1. Team working well together at solving the hard scheduling problem.

### What didn't go well
1. Didn't complete scheduling prototypes in the sprint
1. Didn't achieve all the story points we planned due to unforeseen circumstances outside of this project
1. Scheduling is a hard problem to solve (NP-hard)
1. Missed some daily stand-up meetings

### What could we improve
1. Splitting the scheduling problem into smaller components
1. Reduce the number of story points planned in a sprint
1. Try to participate in daily stand-up meetings

## Discussion
1. Regarding splitting the scheduling problem into small components: can design 'modular contraints', whereby the work can be split based on constraints.
1. Louis will create some design diagrams of the scheduling problem.
1. Michael will setup a small app framework, to help prototype the scheduling problem.
1. Regarding the delete feature [#10](https://github.com/serp2016/sanfl/issues/10) [#21](https://github.com/serp2016/sanfl/issues/21), tag as deleted, don't actually delete. This allows for undo, if we desire in the future.
1. Regarding the scheduling prototypes: create a prototype on a branch. The branch won't get merged to master (because just a prototype). Raise a review request via slack channel. Then (under a separate task), take the prototype and create code that can be incorporated into the application.
1. Discussed the twitter bootstrap's navbar. How to add icons, and the problem: the navbar collapses when the window is small, even though there is plenty of space. Can possibly place a breadcrumb inside a navbar to prevent this collapsing.


## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Louis | Create design diagrams | 22-Sep-16 |
| 2 | Craig, Louis, Michael | Conduct Sprint 5 and prepare a demonstration application for meeting on 22-Sep-16 4:00pm | 22-Sep-16 |.
