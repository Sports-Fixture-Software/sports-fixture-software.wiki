# Minutes for Meeting 14a
<dl>
  <dt>Date Time</dt>
  <dd>24-Oct-2016,  04:30pm - 5:40pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Inkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Louis Griffith, Michael Humphris, Christoph Treude</dd>

  <dt>Next Meeting</dt>
  <dd>Ingenuity, Thurs 27-Oct-2016</dd>
</dl>

## [Sprint 7](https://github.com/serp2016/sanfl/milestone/7) Retrospective
### What went well
1. Client demonstration went well - 2 features presented - [Extended Length Fixtures](https://github.com/serp2016/sanfl/issues/114), [Export specific team](https://github.com/serp2016/sanfl/issues/80)
1. Big features completed
1. Good team communication
1. Good team collaboration on features. Pull request [#126](https://github.com/serp2016/sanfl/pull/126) and [#120](https://github.com/serp2016/sanfl/pull/120) are some examples, plus others.
1. Good application testing, including:
  1. Scheduler algorithm testing
  1. Database service testing
  1. Util testing
  1. End-to-end testing, exercising most of the features of the application
1. A preview release of the application done
1. Slack is working well - code snippets, uploads, pinging users.

### What didn't go well
1. Pulls after sprint deadline
1. Missed some daily stand-up meetings
1. Did not achieve story point target

### What could we improve
1. Nothing. We've done 7 sprints now, most problems have been ironed out.

## Discussion
1. Scheduler algorithm:
  1. Home and away spacing constraint severely restricts the number of solutions, and therefore the DFS scheduler is taking a really long time to solve. The DFS scheduler was working great (& fast) when there were many solutions spread through-out the solution tree.
  1. Simulated annealing may help. Will investigate.
1. Constraint design:
  1. The high league & fixture constraints are to be flattened into team constraints.
1. Planned sprint 8. Created issues, assigned issues, priority, estimated story points.
1. Discussed the demo presentation & demo video.
1. Spread bye design:
  1. Investigate inserting catch-up rounds before fixture generation.
  1. Another option - but only supports even spread of spread byes - is to pull the first match assigned and set as bye.

## Actions
See [[Meetings\Minutes14]]
