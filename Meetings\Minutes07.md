# Minutes for Meeting 07
<dl>
  <dt>Date Time</dt>
  <dd>05-Sep-2016, 05:00pm - 05:45pm</dd>

  <dt>Location</dt>
  <dd>Level 4 Ingkarni Wardli, University of Adelaide</dd>

  <dt>Attendees</dt>
  <dd>Craig Keogh, Michael Humphris, Christoph Treude</dd>

  <dt>Next Meeting</dt>
  <dd>Friday 9-Sep-2016 03:00pm at Room 4.36, Level 4 Ingkarni Wardli, University of Adelaide</dd>
</dl>

## Discussion
1. Ingenuity. Christoph reminded that Poster is due mid October.
  1. What category are we in? Christoph to advise.
  1. Computers available. We have the opportunity to demo the software.
1. End of week 7 first marks. We are following most of the rules as posted on Slack #general. Craig didn't know git comments were marked - Craig's git comments have been ok, but will improve them now.
1. Git log. A casual browse of the [github log](https://github.com/serp2016/sanfl/commits/master) indicates branch merges ok ("Merge pull request..."), but there are commits that "look" like they are straight on to master. We haven't committed straight to master. Michael explained that's a github "feature" for non-complex branches:

    ```
     o
     | \
     |  x               (x is the branch)
     |  |               (o is the master)
     |  x
     | /
     o
    ```

  Github is "helpful" by "left-shifting" the branch into the master:

    ```
     o
     | 
     x                 (x was the branch)
     |                 (o is the master)
     x  
     | 
     o
    ```

1. Model Design: [[Dev\ModelDesign]]
  1. Where is the reserved match-ups to be stored in database? Craig thought RoundConfig, using the key/value. The key/value was an allowance for future expansion, and to make it easier, but it actually makes [#37 Assign Games to Rounds](https://github.com/serp2016/sanfl/issues/37) and [#52 View Games in a Round](https://github.com/serp2016/sanfl/issues/52) harder.
  1. Create a MatchConfig to store the reserved match-ups. With:
    1. id
    1. homeTeam
    1. awayTeam
    1. round_id
    1. priority
  1. Discussed storing reserved match-ups in the match table. The match table is for generated matches - it would be good to keep the generated results (output) and input in separate tables.
  1. RoundConfig is unused at this stage, but keep.
1. Discussed [#37 Assign Games to Rounds](https://github.com/serp2016/sanfl/issues/37)
  1. This issue for the creation. There should be an issue for read, update, delete. Created in meeting - not assigned.
  1. Craig is expecting to complete [#37](https://github.com/serp2016/sanfl/issues/37) in the next couple of days. Craig will run out of issues. Re-assigned [#43](https://github.com/serp2016/sanfl/issues/43) to Craig.
1. Raise with client: do we need to handle:
  1. If a team requests: we want a home game on round x, don't care who against.
1. Discussed nested `ngFor` loops in components.
  1. Best solution is to preload in `ngInit` and traverse a data tree.
1. Discussed [App Themes](https://github.com/serp2016/sanfl/pull/51).
  1. Colours are too bold.
  1. With red tables, when the app does displays an error (in red) it won't stand-out.
1. Christoph raised the client may have a graphic designer available.

## Actions
| # | Assigned To | Action | Due  |
| --- | ----------- | ------ | ---- |
| 1 | All | Produce demo for [Sprint 4](https://github.com/serp2016/sanfl/milestone/4) | 09-Sep-16 |
