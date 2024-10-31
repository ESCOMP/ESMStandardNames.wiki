
## Agenda

- [Standard Names governance](#Standard-Names-governance)
- [Standard Names rules](#Standard-Names-rules)
- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Other issues needing discussion](#other-issues-needing-discussion)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Mike W., Jordan Powers, Dom H., Courtney P., Jesse N., Dustin S., Nate Crossette

## Standard Names governance

We should stand up a group containing at least one member from each group using (or considering using) Standard Names
 - NCAR/CGD
 - NOAA/DTC
 - JCSDA
 - NRL
 - ???

These members can meet bi-weekly as needed to discuss updates to the standard names, rules, and other Standard Names topics.

Do we need official guidelines on governance aside from the understanding that everyone gets a seat at the table if they wish?

## Standard Names rules

1. We should decide which rules need updating and update them accordingly. Might be best to make a first pass before inviting a larger group to keep the discussion tight.
 - I had started a PR but I decided a Google doc is a much better place to iterate for a complex set of proposed changes (also allows for easier comments/discussion)
 - [Standard Names Rules](https://docs.google.com/document/d/19VOPWYA6RrFpeLZokmO-wSOLW6qQvZ_t2djDE4HZQoQ/edit?usp=sharing)

2. We should rename the repository to remove CCPP from the name
  - Seems like something more descriptive than "Standard Names" should be used

3. Adopt a version numbering scheme to allow users of the standard names to reference a "frozen" standard rather than haphazardly updating
  - https://github.com/ESCOMP/CCPPStandardNames/issues/68

4. Decide what units to support
  - https://github.com/ESCOMP/CCPPStandardNames/issues/63
  - This dovetails into discussions on restrictions that CCPP framework wants to make on the acceptable units

5. Decide what variables should and should not be standard names
  - Do not include "flag" variables (boolean)

6. Should Standard Names include constants, or should this be a separate standard?

7. Develop an automated script that generates the entire possible list based on specified rules and base names

## GitHub issues/PRs
**Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))**

 - [Reconsideration of Add four wind CF variables #73? #77](https://github.com/ESCOMP/CCPPStandardNames/issues/77)

 - [Update wind derivative/integral names #78](https://github.com/ESCOMP/CCPPStandardNames/pull/78)

 - [Update StandardNamesRules.rst: add _due_to_planetary_boundary_layer #80](https://github.com/ESCOMP/CCPPStandardNames/pull/80)

## Other issues needing discussion

## Notes


### Gchat discussion:
You
9:31 AM
https://github.com/ESCOMP/CCPPStandardNames/wiki/Standard-Names-Meeting-Minutes-2024-10-31
keep
Pinned
You
9:35 AM
https://docs.google.com/document/d/19VOPWYA6RrFpeLZokmO-wSOLW6qQvZ_t2djDE4HZQoQ/edit?tab=t.0
Jesse Nusbaumer
9:44 AM
yeah no matter what there will always be exceptions
I think if we can just get most of the names will rule-based constructs and then just have the "outlier" list it would be beneficial
Dustin Swales - NOAA Federal
9:45 AM
agreed
Dustin Swales - NOAA Federal
9:53 AM
energy/heat/momentum flux
Nate Crossette
9:55 AM
Agreed with Courtney, because my feeling was that the energy flux name might make more sense being something like "cumulative_total_energy_flux_at_boundary"
Jesse Nusbaumer
10:07 AM
should we just add descriptions for them?  For example "core_medium" and "surrouding_medium", and then describe what those two different media are?
Courtney Peverley
10:07 AM
i like "surrounding_medium" for sure!
Dom Heinzeller
10:09 AM
the more I hear, the more I tend to agree with Mike K that the "state medium" needs to be part of the base name
Nate Crossette
10:10 AM
actually, BTW, I'm wrong, velocity is a 'state medium'
Dom Heinzeller
10:11 AM
in this case, either dry_air_pressure or pressure_of_dry_air
Jesse Nusbaumer
10:12 AM
I am pretty sure it is supposed to be delta-p for a given model layer
Dustin Swales - NOAA Federal
10:13 AM
^This
Jordan Powers
10:19 AM
Ah. Sounds like the term is for other contexts than synoptic analysis.  OK.
Nate Crossette
10:23 AM
I'm going to need to drop off for another meeting. Thanks for including me!
Jesse Nusbaumer
10:25 AM
That's a good point, flip it to horizontal_air_streamfunction?
