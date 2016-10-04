# Minutes for Meeting 11
<dl>
  <dt>Date Time</dt>
  <dd>03-Oct-2016,  04:15pm - 5:15pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Inkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Friday 07-Oct-2016 04:00pm at TBA, University of Adelaide</dd>
</dl>

## Discussion
1. Depth-first search schedule algorithm.
  1. Integrating: 2 choices:
     1. Alter algorithm to use database model structures; or
     1. Add a conversion layer to convert from database model to schedule algorithm data structures.
  1. Agreed to go with option 2 - conversion layer because this allows schedule algorithm to define its own data structures - if extra data is needed for state, etc.
1. Constraint system design
  1. Could have 3 hash maps: team (reference first), fixture (reference 2nd), league (reference 3rd)
  1. Could merge fixture and league hashmaps because all constraints are common to both. If constraint set in fixture then use, otherwise use league constraint.
1. Discussed [#87](https://github.com/serp2016/sanfl/issues/87) "Create UI for fixture level home & away spacing constraint"
  1. Reviewed design posted on Slack.
  1. Use only 1 checkbox. If checked, then use the value entered, and overrides league-level constraint. If unchecked, then inherits from league-level constraint. Show text indicating inheritance is active. Don't show the inherited value - the user has to navigate to league if they want to view the value.
  1. Start and end date should be compulsory.
1. Discussed [#77](https://github.com/serp2016/sanfl/issues/77) "Export CSV"
  1. Tom provided a nice-looking spreadsheet example. We could format CSV so he could copy and paste into the nice-looking spreadsheet. We decided against this.
  1. Instead layout in 4 columns.
1. Discussed poster.
  1. Reviewed poster on Slack.
  1. Agree to landscape.
  1. Discussed layout: Problem, Constraints, Algorithm, Solution.
  1. Explain our problem is big - explain how big.
  1. Could add limitations of algorithm.
  1. Discussed images:
    1. Flow chart
    1. 3D matrix
    1. Spreadsheet view of algorithm (posted on Slack)
    1. Not too many screenshots because they are boring
    1. SANFL logo & footys
1. Reviewed backlog, assigned issues. Added new issues: [#101](https://github.com/serp2016/sanfl/issues/101) [#102](https://github.com/serp2016/sanfl/issues/102)


## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Craig| Book room for client meeting | 04-Oct-16 |
| 2 | Louis| Provide words on algorithm for poster | 09-Oct-16 |
| 3 | Michael| Add graphics to poster | 09-Oct-16 |
| 4 | Craig, Louis, Michael| Complete poster | 11-Oct-16 |
| 5 | Craig, Louis, Michael | Conduct Sprint 6 and prepare a demonstration application for meeting on 07-Oct-16 4:00pm | 07-Oct-16 |.
