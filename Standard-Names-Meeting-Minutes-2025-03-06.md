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

5. Decide what variables should and should not be standard names
  - We had previously discussed not including "flag" variables (boolean)
  - For CCPP, could they be packaged into a constituents object? 

7. Develop an automated script that generates the entire possible list based on specified rules and base names

9. The use of "coupling" and "coupled" in variable names is ambiguous and problematic. https://github.com/ESCOMP/ESMStandardNames/pull/87#discussion_r1884645079

## To-do/Action items

 - Include definition of air


## Other issues needing discussion

## Notes

- Use of “for_coupling” and “for_coupled_process” in variable names?
  - Need copy to distinguish the one that’s going to the coupler
  - Jesse votes “for_surface_coupling” for specificity
  - Michael - doesn’t matter that it’s “for coupling”, just matters that it can’t be touched
    - Jesse - maybe “after_physics” or something?
    - Cheryl - maybe “before_coupling” or “after_coupling”
      - Jesse - need to specify what type of coupling
  - Dom - something in the metadata that describes the process it’s used for?
  - We’ll stick with “for_coupler” for now and expand from there
  - Still have the situation Cheryl is encountering - wanting to “save” a variable BEFORE coupling to use it after coupling
    - Could end up being “before_ccpp_group” or “after_ccpp_group” or something like that
  - New and standardization of existing abbreviations/acronyms
    - Need to have the “valid” abbreviations included in the rules
    - Jesse - should be spelled out somewhere
      - Michael K - full name in long name; acronym in standard name
