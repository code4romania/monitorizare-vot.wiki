1. There are 3 levels of administrative boundaries. Polling station IDs are unique only to the lowest level.
   Changes in the interface were needed: choosing from 3 connected select boxes or putting boundary unique id by hand in select box.
   Changes are still needed both on API side and apps to handle such cases dynamically.

2. We needed multiple forms
   Apps interfaces needed to be adapted

3. Polling stations IDs sometimes doesn't start from 1 and sometimes are not a consecutive range. Example: https://wybory2018.pkw.gov.pl/pl/obwody/146514


When doing new deployments check:
- data
  - does polling stations have unique IDs? on which level uniuqe?
- types
  - does polling station unique IDs are numbers? That's how it is now done in DB