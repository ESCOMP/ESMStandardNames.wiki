## Agenda

- [PRs](#PRs-and-issues-for-main-branch)
- [Action items from last time](#action-items-from-last-time)
- [Standard Names governance](#Standard-Names-governance)
- [Standard Names updates](#Standard-Names-updates)
- [New items](#New-items-for-discussion)
- [Other issues needing discussion](#other-issues-needing-discussion)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, 

## PRs and Issues for main branch

 - [Create v0.2.0 (v1.0.0?) tag for JEDI stable version. #96](https://github.com/ESCOMP/ESMStandardNames/issues/96)
 - [Changes after rename of CCPPStandardNames --> ESMStandardNames #98](https://github.com/ESCOMP/ESMStandardNames/pull/98)

## Action items from last time

 - Continue iterating on rules document, open PRs to v1 branch as needed
   - Latest PR merged: https://github.com/ESCOMP/ESMStandardNames/pull/87

 - Develop an automated script that generates the entire possible list based on specified rules and base names
   - Down the road? Create an issue


## Standard Names governance

We should stand up a group containing at least one member from each group using (or considering using) Standard Names
 - NCAR/CGD
   - CESM/SIMA
     - Many present
   - ESMF
     - Ann Tsay responded that she would inquire about other ESMF team members, but was willing to be POC in the meantime
 - NOAA/DTC
   - Many present
 - JCSDA
   - François Hebert did not respond, will follow up
   - Steve Vahl?
 - NRL
   - Dom
 - NORESM down the road

These members can meet regularly as needed to discuss updates to the standard names, rules, and other Standard Names topics.

## Standard Names updates

Opened issues that were brought up in the last PR and not resolved:

 - [Define or disambiguate "nonphysics" #90](https://github.com/ESCOMP/ESMStandardNames/issues/90)
 - [Merge latest changes from main #91](https://github.com/ESCOMP/ESMStandardNames/issues/91)
 - [Convert instances of weight to scaling_factor for clarity #92](https://github.com/ESCOMP/ESMStandardNames/issues/92)
 - [Expand on long_name descriptions for base names #93](https://github.com/ESCOMP/ESMStandardNames/issues/93)
 - [Include more information on the role of "units" #94](https://github.com/ESCOMP/ESMStandardNames/issues/94)
 - [Define and include more standard abbreviations in the list of Acronyms, Abbreviations, and Aliases #95](https://github.com/ESCOMP/ESMStandardNames/issues/95)
 - [Inclusion of "specific humidity" in long_name entries, yea or nay? #97](https://github.com/ESCOMP/ESMStandardNames/issues/97)
 - [Use of _for_coupling suffix to indicate variables needed for coupling](https://github.com/ESCOMP/ESMStandardNames/issues/99)


1. Decide what variables should and should not be standard names
  - "flag" and "index" variables (some boolean, some integer)?
    - From the notes, it sounds like we had previously considered not including "flag" variables (boolean)
    - For CCPP, could these variables be packaged into a constituents object?
    - For other use-cases, 
    - Currently (with "index" variables) represent approximately **half** (!!) of all standard names, and many have questionable value for inter-component functionality
    - If flags are included, how to name them? We currently have "flag_for_", "control_for_", "identifier_for_", "do_", and some have no qualifier at all!
  - scheme-specific tuning coefficients/weights
  - scheme-specific bins (e.g. GOCART aerosols)

2. Should Standard Names include constants, or should this be a separate standard?
  - Should we include definitions, or just the names? Should the names be base names? (probably)

3. Develop an automated script that generates the entire possible list based on specified rules and base names
 - Is this still a road we want to go down?

## To-do/Action items

 - Include definition of air


## Other issues needing discussion

## Notes
