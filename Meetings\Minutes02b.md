# Minutes for Meeting 02b
<dl>
  <dt>Date Time</dt>
  <dd>05-Aug-2016,  03:00pm - 04:15pm</dd>

  <dt>Location</dt>
  <dd>Riverside Meeting Room, Adelaide Oval</dd>

  <dt>Attendees</dt>
  <dd>Tom Hurley (SANFL), Matthew Wissell (Adelaide Oval IT), Craig Keogh, Louis Griffith,  Michael Humphris, Christoph Treude</dd>

  <dt>Next Meeting</dt>
  <dd>Friday 12-Aug-2016 03:00pm at TBA, University of Adelaide</dd>
</dl>

## Discussion
1. IT infrastructure:
 1. segregated virtual networks
 1. Windows clients that are 3-4 years old
 1. Windows server, but runs a virtual machine farm, able to stand up virtual machines of Windows or Linux.
 1. Can arrange access to a server-side virtual machine if required. May provide onsite access or virtual private network access.
 1. No USB access to servers, but servers can access secure FTP, dropbox, Google drive, etc. Fast internet.
 1. Can arrange access to Active Directory for authentication.
 1. No support for auto-deploy of client applications.
1. Matthew prefers a no-install-on-client option because it is easier to manage.
1. Confirmed venue booking is low priority. Venue booking needs to consider turf management - too many games destroys the grass.
 1. As a combination of turf management, anecdotal heuristics from management, and comparison with AFL line-ups, etc. are involved with venue management, this feature may be dropped completely.
 1. Dropping venue management along with the few management staff generating fixtures for a single league means that there is no longer any good precedent for server-side data. This means that the application may run on local machines without interactions with a network. Going down this path makes extensibility into server-side services such as shared databases difficult if it will be needed in the future, but the current project scope does not justify server-side services at this stage.
1. The AFL Fixture software displays a "score" for the fixture. A high score means it closely matches most/all constraints.
1. Be careful of situation like: R1: Glenelg v Sturt, R2: Adelaide v Glenelg, R3: Glenelg v Port. This would result in 3 home games in a row for Glenelg because Adelaide don't have a home ground. This **cannot** happen.
1. Would like to set the min/max number of home/away games for each team. Acknowledge there may be a "global" setting, but would also like team specific rules.
1. Would like to add dates & time into the program post fixture generation. The dates and times would be available in the PDF exports. Low priority.
1. Confirmed would like support for both split byes and spread byes.
1. On the match-ups UI mockup, discussed reserving byes - so you can state you want a team to have a bye on certain round. Like Adelaide requests the Crows reserves have the bye the same weekend as the AFL Crows.
 1. The option to reserve a 'bye vs. X' where X is a team picked by the fixture generator software is also a possibility.
 1. Post meeting discussion amongst the team included extending this to have reserved matchups of team vs. X where X is a blank to be filled by the fixture generator software.
1. On the match-ups UI mock-up, discussed entering split byes information on this page.
 1. Could stretch a box to indicate the games are split over two weekends. This would cause a shuffle down, and possibly break end-date constraint; or
 1. Could specify max number of matches for a round. The user may need some assistance - e.g. if you specify max 3 matches for a particular round, the user needs to specify max 2 matches for a round somewhere else (assuming a fixture where every team plays same number of games). If that "somewhere else" is the next round, the user has then created a split round.
1. Tom is happy with user interface mock-ups presented.

## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Craig | Email Tom and Matthew on IT architecture requirements | 8-Aug-16 |
| 2 | Louis | Book a room in Ingkarni Wardli for meeting on 12-Aug-16 3:00pm and email attendees the location| 10-Aug-16 |
| 3 | Craig, Louis, Michael | Conduct Sprint 2 and prepare a prototype application for meeting on 12-Aug-16 3:00pm | 12-Aug-16 |