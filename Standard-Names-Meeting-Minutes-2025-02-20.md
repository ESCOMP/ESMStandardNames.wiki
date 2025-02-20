## Agenda

- [Standard Names governance](#Standard-Names-governance)
- [Standard Names rules](#Standard-Names-rules)
- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Other issues needing discussion](#other-issues-needing-discussion)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Cheryl Craig, RhaeSung Kim, Jordan Powers, Jesse Nussbaumer, Courtney Peverley, Dustin Swales, Dom Heinzeller

## Action items from last time

 - Make "announcement" discussion about rename and overhaul
   - Done!

 - Continue iterating on rules document, open PRs to v1 branch as needed
   - Latest PR: https://github.com/ESCOMP/ESMStandardNames/pull/87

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
   - Contact François Hebert (Interface team lead)
 - NRL
   - Dom
   - Sue Chen (suggestion from Ligia)
 - NORESM?
   - Steve?

These members can meet regularly as needed to discuss updates to the standard names, rules, and other Standard Names topics.

## Standard Names rules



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

8. Character set: ASCII or larger UNICODE? https://github.com/ESCOMP/ESMStandardNames/pull/87#discussion_r1884642816

9. The use of "coupling" and "coupled" in variable names is ambiguous and problematic. https://github.com/ESCOMP/ESMStandardNames/pull/87#discussion_r1884645079

10. New and standardization of existing abbreviations https://github.com/ESCOMP/ESMStandardNames/pull/87#discussion_r1884643789
  - MYNN
  - MYJ
  - vis (visible)

11. Case insensitivity? https://github.com/ESCOMP/ESMStandardNames/pull/87#discussion_r1884644106

12. Defining units? https://github.com/ESCOMP/ESMStandardNames/pull/87#discussion_r1898068099 https://github.com/ESCOMP/ESMStandardNames/pull/87#discussion_r1948234344

13. Definition of "weight" https://github.com/ESCOMP/ESMStandardNames/pull/87#discussion_r1900158329

0. Rules on PR reviews and merging

## To-do/Action items

 - Include definition of air

## GitHub issues/PRs
**Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))**

 - [Reconsideration of Add four wind CF variables #73? #77](https://github.com/ESCOMP/CCPPStandardNames/issues/77)

 - [Update wind derivative/integral names #78](https://github.com/ESCOMP/CCPPStandardNames/pull/78)

 - [Update StandardNamesRules.rst: add _due_to_planetary_boundary_layer #80](https://github.com/ESCOMP/CCPPStandardNames/pull/80)

## Action items


## Other issues needing discussion

## Notes
- Second rules update
  - Michael K to ping Steve G to resolve his comments
- Character set (ASCII or more?)
  - Fortran standard is subset of ASCII (alpha-numeric, dash, underscore)
  - Python parsers in the framework throws error with non-ASCII characters
  - Jesse: Jerome added chemical species; IUPAC names can be long names (rather than the chemical formula)
  - Decision to stick to ASCII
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
- Existing rule is that we have case insensitivity (mirroring fortran standard)
  - Dustin has fix incoming that will make things case-insensitive
- Specific units for generic names?
  - Should we have units for everything? Including these that aren’t meant to be used on their own?
  - Do we even need to include units because of unit converters?
    - Dom - yes, unit conversions are computationally costly, can introduce unexpected errors; is good to have “preferred” units
    - Jesse - having units also helps a user “parse” what the standard name means
  - Will include “preferred units” in every section
- Definition of “weight”
  - Are we ever going to use “weight” to refer to mass * acceleration?
    - Not likely, but still might be confusing?
  - General consensus for using “scaling_factor” instead “weight”
