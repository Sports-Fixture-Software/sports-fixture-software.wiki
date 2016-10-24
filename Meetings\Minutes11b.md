# Minutes for Meeting 11b
<dl>
  <dt>Date Time</dt>
  <dd>07-Oct-2016,  04:30pm - 05:10pm</dd>

  <dt>Location</dt>
  <dd>4.36 Meeting Room, Level 4 Inkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Monday 10-Oct-2016 05:00pm at Level 4 Inkarni Wardli, University of Adelaide</dd>
</dl>


## [Sprint 6](https://github.com/serp2016/sanfl/milestone/6) Retrospective
### What went well
1. Client demonstration went well - 5 features presented - [Team constraints](https://github.com/serp2016/sanfl/issues/88), [Fixture constraints](https://github.com/serp2016/sanfl/issues/87), [League constraints](https://github.com/serp2016/sanfl/issues/86), [Editing generated fixture](https://github.com/serp2016/sanfl/issues/83), [Export CSV](https://github.com/serp2016/sanfl/issues/77)
1. Client is happy with the app
1. Reminders about pull requests on Slack channel work well
1. Up to 100 github issues
1. We have a clear plan on what to do
1. We have a clear plan to achieve the end of the project
1. Self assigning issues went well

### What didn't go well
1. Didn't achieve all the story points we planned
1. Missed some daily stand-up meetings

### What could we improve
1. More automated testing

## Discussion
1. Discussed poster, layout, images, algorithm description
1. Algorithm currently only generates 5 rounds (for 6 teams) - discussed implementation details for the second (and subsequent) half of the season
  1. Switching home vs away between halves is difficult, and not likely to be complete in the remaining project time.
1. Opponent spacing
  1. No UI necessary
  1. The algorithm already places opponent spacing at maximum distance (full rotation).
1. Split byes
  1. Does not require algorithm support, just UI support, but unlikely to complete in the remaining project time.
1. Discussed spread byes. UI will be in the reserve match-ups screen: the user can reserve 'Any' vs 'Bye'. This is challenging to implement in the scheduler.
1. Ingenuity - attendance required Thursday night 27-Oct-2016, and all day Friday 28-Oct-2016.

## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Craig, Louis, Michael | Prepare Ingenuity poster | 11-Oct-16 |
| 2 | Craig, Louis, Michael | Conduct Sprint 7 and prepare a demonstration application for meeting on 24-Oct-16 4:00pm | 24-Oct-16 |.
