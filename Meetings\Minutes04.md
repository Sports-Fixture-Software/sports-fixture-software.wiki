# Minutes for Meeting 04
<dl>
  <dt>Date Time</dt>
  <dd>15-Aug-2016, 05:00pm - 05:50pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Ingkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris</dd>

  <dt>Next Meeting</dt>
  <dd>Monday 22-Aug-2016 05:00pm at Level 4 Ingkarni Wardli, University of Adelaide</dd>
</dl>

## Discussion
1. Reviewed pull request on issue [#25 Update Build System](https://github.com/serp2016/sanfl/issues/25)
1. Reminder to review issue [#5 Create Leagues](https://github.com/serp2016/sanfl/issues/5)
1. Agreed on a project name 'SANFL Fixture Software'
1. Discussed Object-relational mapping (ORM)
 1. Craig investigated Bookshelf (together with Knex), and Sequelizejs. Both have annoying behavior of: your Models need to extend an instance variable, not a class. This makes Inversion of Control (IOC) difficult.
 1. Discussed have a choice:
   1. hand write SQL, but need to version the database and handle migrations (when the schema changes).
    1. use Bookshelf, but a hack is needed: to IOC, need to manually get injector, and get an instance
 1. Agreed to try with Bookshelf and the hack.
1. No deleting user stories from github, move them out of the way. They may be reinstated in the future.

## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Louis | Review [[Minutes for meeting 03a held 12-Aug-16|Meetings\Minutes03a]] and add issues to icebox| 23-Aug-16 |
| 2 | Craig | Book room and email team & Tom for next client meeting on 26-Aug-16 03:00pm | 24-Aug-16 |
