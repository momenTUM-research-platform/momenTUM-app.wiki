# Challenges & consequences of open-sourcing app code

Presentation by Dr. Claire Garnett on _[Drink less](https://github.com/UCL-Centre-for-Behaviour-Change/DrinkLess-public)_

https://opendigitalhealth.org/event/open-source-app-code-challenges-and-consequences/

## Background:

- App developed at UCL center for behaviour change with outside professional developers
- Aimed at reducing alcohol consumption
- ~4 years of development followed by ongoing RCT
- Only iOS version due to limited resources
- GPLv3 License (same we use)
- Last commit April 2021

## Motivation for Open Source

- Advancement of field through Open Science
- Cheaper for other researchers, reduction of duplication of effort
- Transparency, good will, higher initial trust -> more use
- possible outside contributions lead to better quality code (not observed in this project)

## Possible concerns beforehand

- Copying without attribution or citation
- Additional documentation for outside users is time & money consuming
- Loss of profit depending on business model
- Uncovering and abuse of security issues

None of these observed

## License

- Chose copyleft license over more permissive license as they wanted to make all future developments available to the public
- Therefore GLP over MIT

## Consequences of open-sourcing

- Quicker progress of field, enabling evidence-based interventions more easily
- App more widely used (no outside use observed for this app)

## Outcome

- Results of trial not available yet
- If successful, Android version planned
- App developed by several different developers, researchers are not developers, lax technical oversight
- App highly complex, therefore maintainability and reusability questionable
- Open source != useful for outsiders

# Comments by others

## Intellectual Property difficulties

- Who has to agree to open source? Researcher, developer, funder, university?
- Story shared about failed attempt to open-source project due to missing awareness about open source and its advantages, blocked by university administration

## Maintenance

- Software updates: Budgeted $10.000 for three years for developer time to keep up with dependency/iOS changes
- Further updates depending on trial outcome, NGOs available to fund it
- Storage of analytics data might become expensive with time

# Summary

Team is happy with decision and did not run into any of the expected concerns and will probably open-source future projects.

I believe the opportunity for reuse/future extension is small, as code complexity is already harming productivity and the app is highly domain specific. Nevertheless, it sets a precedent for other researchers and decision-makers.

Takeaway for us: To make our app useful to researchers, it must be usable without coding expertise (including setup, maintenance), while financial resources seem to be available. We need to grant access to data sufficient to enable randomized control studies for validation.
