## Agenda

- [Standard Names governance](#Standard-Names-governance)
- [Standard Names rules](#Standard-Names-rules)
- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Other issues needing discussion](#other-issues-needing-discussion)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, 

## Action items from last time

 - Make "announcement" discussion about rename and overhaul
   - Done!

 - Continue iterating on rules document, open PRs to v1 branch as needed

 - Develop an automated script that generates the entire possible list based on specified rules and base names


## Standard Names governance

We should stand up a group containing at least one member from each group using (or considering using) Standard Names
 - NCAR/CGD
   - CESM/SIMA
     - Many present
   - ESMF
     - Contact Ann Tsay
 - NOAA/DTC
   - Many present
 - JCSDA
   - Potential POC?
 - NRL
   - Dom
   - Sue Chen (suggestion from Ligia)
 - ???

These members can meet regularly as needed to discuss updates to the standard names, rules, and other Standard Names topics.

## Standard Names rules

0. Rules on PR reviews and merging

1. Latest rules updates:
   - Created a branch ``release/v1`` for this work to occur on
   - PR with last meeting's changes plus more open: https://github.com/ESCOMP/CCPPStandardNames/pull/85
   - Next round of changes for discussion started in a new google doc
     - [Standard Names Rules v2](https://docs.google.com/document/d/19ysUCWDhv53W8fQbElW7opr_1Pm7ck95QRUyKM_qy4E/edit)

2. We should rename the repository to remove CCPP from the name
  - Seems like something more descriptive than "Standard Names" should be used
  - "Earth System Standard Names"?

3. What is "air"?
  - I promise this is an important question
  - Does it include CO2? Does it include trace gases? Does it include all trace gases, or just well-mixed gases?
    - https://www.noaa.gov/jetstream/atmosphere 
  - Is it an assumed composition? Can we use the same "air" variables in the troposphere as the ionosphere?

4. Questions about mixing ratios
  - Here there seems to be [a conflict between meteorology and atmospheric chemistry](https://en.wikipedia.org/wiki/Mixing_ratio#In_atmospheric_chemistry_and_meteorology)
    - In meteorology, it is assumed "with respect to dry air" (typically water vapor)
    - In atmospheric chemistry, it is assumed "with respect to *all other constituents*"
  - Our current rules don't even explicitly say that a mixing ratio is wrt to air, or dry air, or anything by default.

5. "Longwave" and "shortwave"
  - Currently not defined, and could lead to disagreements based on different definitions
    - Longwave
      - Synonym for infrared?
      - Specifically the thermal emission spectrum?
      - Some other wavelength range? >400nm?
    - Shortwave
      - Synonym for UV?
      - UV + Visible?
      - Specifically the solar emission spectrum?
      - Some other wavelength range? <400nm?
  - Define or disallow? Or allow only in reference to a particular type of radiation scheme?
    - I lean towards the last option.
  - Continuing down the rabbit hole, what about existing "allowed" terms...none of these are strictly defined
    - infrared
    - near-infrared
    - visible
    - ultraviolet

6. Decide what units to support
  - https://github.com/ESCOMP/CCPPStandardNames/issues/63
  - This is different from any restrictions that CCPP framework wants to make on the acceptable units
  - Should we try to list supported units, or just say "SI units and geometric combinations thereof are permitted" at the top of the units table?

7. Decide what variables should and should not be standard names
  - "flag" and "index" variables (some boolean, some integer)?
    - Currently (with "index" variables) represent approximately **half** (!!) of all standard names, and many have questionable value for inter-component functionality
    - If flags are included, how to name them? We currently have "flag_for_", "control_for_", "identifier_for_", "do_", and some have no qualifier at all!
  - scheme-specific tuning coefficients/weights
  - scheme-specific bins (e.g. GOCART aerosols)


8. Should Standard Names include constants, or should this be a separate standard?
  - Should we include definitions, or just the names? Should the names be base names? (probably)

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

## Action items


## Other issues needing discussion

## Notes



