# Minutes for Meeting 03
<dl>
  <dt>Date Time</dt>
  <dd>09-Aug-2016,  04:00pm - 04:40pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Ingkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Friday 12-Aug-2016 03:00pm at Room 4.36, Level 4 Ingkarni Wardli, University of Adelaide</dd>
</dl>

## Discussion
1. Michael presented his progress since [[last meeting 05-Aug-16|Meetings\Minutes02b]]:
 1. Completed [#6](https://github.com/serp2016/sanfl/issues/6).
 1. Added 'howdy' bot.
  
1. Craig presented his progress since [[last meeting 05-Aug-16|Meetings\Minutes02b]]:  
 1. worked on [#7](https://github.com/serp2016/sanfl/issues/7), now in review.
 1. Added developer guide [[Adding Modules|Dev\AddingModules]].
 1. Electron & Angular familiarisation.

1. Louis presented his progress since [[last meeting 05-Aug-16|Meetings\Minutes02b]]:
 1. Electron & Angular familiarisation.

1. Model design:  
![Model design](https://github.com/serp2016/sanfl/raw/851e499def984253b6a6cd8c1fa6fcd0f7b53949/doc/design/model_entity_relationship.png)
 1. Improve the design by adding tables 'FixtureConfig', 'TeamConfig', 'MatchConfig'. Each of these tables have fields `type` and `payload`.
 1. Remove table 'MatchConstraint'.
1. With [[Adding Modules|Dev\AddingModules]], regarding typings, some modules work in global, some modules only work in local. Try global first.
1. 'Source Tree' is a good for managing git.
1. Sqlite vs single json file:- agree to start with Sqlite. Craig will try to keep the database back-end implementation upto speed with the front-end.
1. Github autocreating new issues for pull requests:
 1. the pull requests are annoying and clutter up scrum boards
 1. ignore pull request issues on zenhub : they are linked to story board issue anyway.
1. Create a new issue for the database backend work [#14](https://github.com/serp2016/sanfl/issues/14).
1. Our tasks for [Sprint 2](https://github.com/serp2016/sanfl/milestone/2) are ambitious. Our bare minimum is:
 1. list of leagues
 1. add league, edit league, delete leagues exist with UI controls but no backing implementation.
1. The demo at next meeting (Friday 4-Aug-2016 03:00pm at Room 4.36, Level 4 Ingkarni Wardli) will use Michael's computer. Michael will perform a build of the application.
1. The meeting-after-next will be a team meeting, Monday 15-Aug-2016 5:00pm Level 4 Ingkarni Wardli.

## [Sprint 1](https://github.com/serp2016/sanfl/milestone/1) Retrospective
### What went well
1. Team communicated well
1. All team members attended all client meetings and all team meetings
1. All team members on-time for all client meetings and all team meetings
1. Client meetings successful
1. All meetings minuted, promptly, with good detail

### What didn't go well
1. Email sent to client without team review.
1. A push to branch assigned to another team member.
1. Retrospective late.

### What could we improve
1. All emails to client must first be reviewed by all team members. Review via slack. Emails must CC @ctreude.
1. Only push to branches assigned to yourself. No pushing to branches assigned to other team members.
1. Retrospective should be held sooner after sprint completes. The [Sprint 2](https://github.com/serp2016/sanfl/milestone/2) retrospective is scheduled for Friday 12-Aug-16 3:45pm & 5:00pm - the same day [Sprint 2](https://github.com/serp2016/sanfl/milestone/2) ends.
  
## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Michael | Bring PC and software build to client meeting | 12-Aug-16 |
| 2 | Craig | Update model design | 9-Aug-16 |
