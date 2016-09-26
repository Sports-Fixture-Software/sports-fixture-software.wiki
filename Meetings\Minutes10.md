# Minutes for Meeting 10
<dl>
  <dt>Date Time</dt>
  <dd>26-Sep-2016,  05:00pm - 07:10pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Inkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Monday 03-Oct-2016 05:00pm at Level 4 Inkarni Wardli, University of Adelaide</dd>
</dl>

## [Sprint 5](https://github.com/serp2016/sanfl/milestone/5) Retrospective
### What went well
1. A lot of the user interface is done
1. Client is happy with the app
1. SANFL graphic designer (James O'Neill) is happy with the design
1. Good team communication
1. All team members were clearly tasked. This sprint required extra issues to be assigned - the team worked well to prioritise, estimate and assign extra issues.

### What didn't go well
1. Didn't achieve all the story points we planned
1. Missed some daily stand-up meetings

### What could we improve
1. Shorter daily stand-up meetings are ok. Do not miss stand-ups.
1. We agreed to self-assign issues. The self-assigner shall then check the team approves via the slack channel.

## Discussion
1. Assigned issues to Sprint 6
1. Estimated issues for Sprint 6
1. Discussed checking constraints on the fly
1. Discussed constraints:
  1. One team plays all away games.
    1. Team level constraint
    1. UI will have 4 integers: minimum home games, maximum home games, minimum away games, maximum away games.
    1. We should implement this constraint second.
  1. Home & Away spacing.
    1. A league or fixture constraint.
    1. If constraint set at league level, it becomes default for all new fixtures for that league.
    1. If constraint set at fixture level, it overrides the league level constraint.
    1. We should implement this constraint first.
  1. Spread byes
    1. A league or fixture constraint.
    1. If constraint set at league level, it becomes default for all new fixtures for that league.
    1. If constraint set at fixture level, it overrides the league level constraint.
  1. Opponent spacing
    1. A league or fixture constraint.
    1. If constraint set at league level, it becomes default for all new fixtures for that league.
    1. If constraint set at fixture level, it overrides the league level constraint.
  1. Split byes
    1. A user interface only constraint.
1. Discussed constraint system design. See [[Dev\ConstraintSystemDesign]]

## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Louis | Write up constraint system design | 27-Sep-16 |
| 2 | Craig, Louis, Michael | Conduct Sprint 6 and prepare a demonstration application for meeting on 07-Oct-16 4:00pm | 07-Oct-16 |.
