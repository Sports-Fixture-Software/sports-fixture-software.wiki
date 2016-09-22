# Minutes for Meeting 09
<dl>
  <dt>Date Time</dt>
  <dd>22-Sep-2016,  04:00pm - 05:00pm</dd>

  <dt>Location</dt>
  <dd>Riverside Meeting Room, Adelaide Oval</dd>

  <dt>Attendees</dt>
  <dd>Tom Hurley (SANFL), James O'Neill (SANFL Website & IT Manager), Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Friday 07-Oct-2016 04:00pm at TBA, University of Adelaide</dd>
</dl>

## Discussion
1. Demonstration of the app at the end of Sprint 5. Tom is happy with app and the design presented. Tom likes the styling and said the app is easy to use.
1. James provided input regarding the graphic design of the app:
  1. Font is good and complies with corporate designs.
  1. Blue banner is good.
  1. James will provide the SANFL style guide, that details colours. The corporate colours are the colours from the logo - which the app already uses.
  1. The alternate colouring on tables is good and consistent with their corporate designs.
1. Discussed the flexibility of constraints
  1. Tom agreed to support just one team (Crows) that play all away games. As having 3 (or more) teams that play all away games can lead to impossible fixture solution.
  1. Tom said split byes can be manually split after fixture generation, and manually shuffling the dates 1 week later. Therefore split byes are low priority, but would prefer not to do this manual step.
  1. Split byes can be handled either:
    1. Accommodate split byes in the fixture solver; or
    1. Solve the fixture without split byes, and just display the round over two weekends. This is our preference. Tom happy with this approach.
1. Discussed spread byes.
  1. Tom said it is important for the user to choose the spread bye weekends. For example, may wish not to have a spread bye on Easter, ANZAC etc because they are good attendance weekends.
  1. The spread bye user interface can be in the rounds page - propose the user can add a match-up of 'anybody' vs bye. Investigation needed whether this can be supported by the fixture solver.
1. Discussed opponent spacing.
  1. Aim for a full rotation (as close as possible) with a minimum 5 week period.
  1. Tom said it is OK if opponent spacing is not user adjustable. Perhaps add a stretch feature for user adjustable because this can be handy for other leagues.  For example, some leagues play some opponents twice, some opponents 3 times.
  1. Consider: if hard-coding the 5 week period: what if the user enters 6 teams - the hard-coded 5 week period would fail.
  1. Consider: a fixture where teams play each other 3 times.
1. Agreed on priority order for constraints. They are, from highest priority to lowest priority:
  1. One team plays all away games.
  1. Home & Away spacing.
  1. Spread byes
  1. Opponent spacing
  1. Split byes

## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Craig | Book a room in Ingkarni Wardli for meeting on 07-Oct-2016 04:00pm and email attendees the location| 05-Oct-16 |
| 2 | Games | Email SANFL Style Guide | 24-Sep-16 |
| 3 | Craig, Louis, Michael | Conduct Sprint 6 and prepare a prototype application for meeting on 07-Oct-2016 04:00pm | 07-Oct-16 |