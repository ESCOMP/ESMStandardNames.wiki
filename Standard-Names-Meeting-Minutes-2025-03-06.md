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
Jordan Powers, Cheryl Craig, Michael Kavulich, Jesse Nusbaumer, Grant Firl, Courtney Peverley, Soren Rasmussen, Dom Heinzeller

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
- #96 - versioning?
  - Michael K proposes waiting for the dust to settle before official version 1
  - v0.2.0 vs v1.0.0?
    - Jesse votes 0.2.0, general agreement on that
  - No official use of the existing “v1” in XML
- Automated list generation based on rules/base names
  - Jesse - add script to check validity of proposed standard name instead?
    - Michael K - not all inclusions are listed; would need more fine-grained breakdown of the names
    - Jesse - not part of the CI, but something that we could run to validate things from our perspective
    - Jesse to open an issue
- Michael K started document describing governance and procedures for the standard names
- New issues
  - #90 - define or disambiguate “nonphysics”
    - Dom - when we started creating tendencies from physics, we had total tendencies and also due to other processes; decided to output the leftover as “nonphysics”
      - Not necessary because it can be derived from other values
  - #93 - Expand on long_name descriptions for base names
    - Grant - long names are context sensitive (can change whether in physics scheme or dycore; maybe we don’t have long names in the dictionary?
    - Courtney - maybe we change “long_name” to “description” or “comment” (or something) in the dictionary? To avoid overlap of verbiage w/ metadata
      - Michael K - more discussion needed on what we call it
        - Might want “description” field AND “comment” field
        - Apparently we already have a “comment” field! (at least for “section”s)
  - #94 - include more information on the role of “units”
    - Right now, the format of the standard names dictionary is that all the entries have “type” element that includes info about “kind” and “units”
      - Some don’t make sense to have units (ex. total_water)
      - Pull those out into their own section?
    - Dom - having these “standard name components” still called “standard_name=” is confusing
    - If combination of components is what decides the units, what do we do?
      - Theoretically, can piece those together (tendency = “s-1”, etc)?
      - Could get overly complicated
  - #97 - inclusion of “specific humidity” in long_name entries?
    - Courtney - maybe switch up the language like end with “(sometimes referred to as specific_humidity)”
      - Michael K proposed in issue
