# Meeting #2
Date: October 3rd, 2016

## Progress
* wiki homepage
* time tracking
* document restructured
* new documentation content (Initial situation, ZMQ, Scope (Motivation, Goals), Mgmt Summary, Methodology, ...)
* partial fix for ba-roadster-app's bug

## Problems
* understanding the exact usage of the DIM
  * can we really give each node its node in the DIM tree structure?
  * otherwise we can't guarantee shared state to be consistent (total order)
* browser hangs when trying to log into ba-roadster-app

## Agenda
* take a look at Everhour time tracking reports
* CI required?
* technical discussion (ML w/o HA, ML-HA, SL-HA)
* tips for testing distributed services?

## Goals
* understanding DIM exactly
* finish protocol designs

## Meeting Minutes

Attendees: Manuel Schuler, Prof. Mehta, Patrik Wenger

### Findings
* send agenda as mail (copy/pasted) to prof, the evening before, or 24h before in case there's something significant to prepare for
* time tracking: aim for +/- 10% (but just log all the time to create representative statistics)
* test only our contributions, not already tested code like the ZMQ library or the Roadster framework (of course)


### Pending
* [x] Everhour: merge projects
* testing:
  * [ ] think about a possible CI solution
  * otherwise test manually at end of iterations
* [ ] write Scope->Goals in retrospective, more concrete (impossible goals turned down as such), with difference to original goals (in Task Description)
