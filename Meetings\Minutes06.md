# Minutes for Meeting 06
<dl>
  <dt>Date Time</dt>
  <dd>29-Aug-2016, 05:00pm - 06:20pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Ingkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Monday 5-Sep-2016 05:00pm at Level 4 Ingkarni Wardli, University of Adelaide</dd>
</dl>

## Discussion
1. Reviewed pull request for [#29 Database versioning](https://github.com/serp2016/sanfl/pull/45). Approved to merge.
1. Discussed edit fixture user interface. Happy with edit button and in-place edits. During editing, the edit button disappears and is replaced with cancel and save buttons.
1. [#36 Fixture list view](https://github.com/serp2016/sanfl/issues/36) needs number of rounds calculation. Agreed to place calculation code in the UI, can move code to a more appropriate location later.
1. Assigned user stories to sprint 4, assigned user stories to students, assigned story points.
1. Discussed fixture generation. Algorithms:
 1. random
 1. edge / graph ([Algorithms Unplugged, Section 27](http://www.springer.com/la/book/9783642153273))
   1. fails on manual reservation. Can solve using a repair algorithm
 1. back-tracking
 1. flexible CSP
1. Agreed to investigate back-tracking & flexible CSP.
 1. Prefer fuzzy version of flexible CSP, but harder.
1. Create a task: create a demo example for back-tracking, and a demo example for flexible CSP. Assign 13 story points.
 

## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Louis | Create a task in github for fixture generation demos | 1-Sep-16 |
