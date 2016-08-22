# Minutes for Meeting 05
<dl>
  <dt>Date Time</dt>
  <dd>22-Aug-2016, 05:00pm - 05:50pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Ingkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris, Christoph Treude</dd>

  <dt>Next Meeting</dt>
  <dd>Friday 26-Aug-2016 03:00pm at Room 4.36, Level 4 Ingkarni Wardli, University of Adelaide</dd>
</dl>

## Discussion
1. Christoph said the user manual should describe how to achieve each of the constraints on page 5 of the SANFL slide-pack.
1. Christoph suggested to plan future sprints, not just current sprint. Ideally plan the user stories, but otherwise create the sprint milestones in github and write in the milestone description.
 1. Future planning will help identify what the team will produce by the end, and provide an opportunity to drop features, if the project is looking like not completing in time.
 1. Provides opportunity for stretch-goals.
1. Discussed route id vs presenter design (see slack channel). Decided on route id because it can provide auto bread-crumbing and less state-tracking is required.
1. Discussed the layout of components & child components.
 1. Agreed on structure:

  ```
            App
           /   \
     leagues   league
                 |
                fixture
  ```

 1. The start page is as-in (the league list page)
 1. Clicking on league opens a new top-level component, the league details.
 1. League details has the bread-crumbing at the top, and a dashboard on the left.
 1. Fixture component is child component of league details, and uses child routing.
1. Discussed there is currently no 'View Fixtures' user story. Craig will create a basic view fixtures on his 'Create Fixture' branch. A 'View Fixtures' user story will be created, which will enhance the basic list to full featured.
1. Christoph asked about testing. A test plan or test framework will be looked at in the next sprint. Automated testing could be useful especially for the solver module.

## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | Michael | Share 'View League Details' work so Craig can align his 'Create Fixture' | 23-Aug-16 |
