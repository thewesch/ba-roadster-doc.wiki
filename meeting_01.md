# Meeting #1
Date: September 27th, 2016

## Progress
* [x] Roadster example app with more architecture documentation (thanks to Andy)
* [x] Gather exact requirements
  - [ ] polish and integrate into documentation
* [ ] Document initial situation
  - [ ] what's Roadster, its goals, its architecture, ...
  - [x] diagrams of Roadster
* [x] Roadster test suite running
* [x] Risk analysis
* [x] phase-wise Gantt charts

## Problems
* [x] project management infrastructure
* [ ] Roadster WebUI

## Agenda
* [phase planning](phases_iterations)
* Risks: level of detail?
* Review of documentation outlines
  - Is Scope what we agreed upon back in May?
  - Do Requirements go into Context or into their own chapter?
  - Do Requirements as such even exist or only in the form of Use Cases? 

## Goals
* translate German network architecture labels to English ([#2](https://github.com/thewesch/ba-roadster-doc/issues/2))
* plan protocols
* finish documenting initial situation
* finish polishing and integrating requirements into documentation (either as such or as use cases)
* start recording time digitally on Everhour

## Meeting Minutes

Attendees: Manuel Schuler, Prof. Mehta, Patrik Wenger

### Findings
* task description (the printed, signed, and scanned [PDF](https://github.com/thewesch/ba-roadster-doc/blob/master/task_description/task_description.pdf)) goes into the appendix

* general document structure:
  - Abstract
  - Management Summary
  - TOC (or somewhere else)
  - Scope
    - Motivation (Why do we care about this thesis?)
    - Initial situation
      - brief description of Roadster and its architecture
      - a few words about ZMQ to be able to understand the rest of the document
    - Goals (Again the goals from the Task Description? Broken down?)
  - Requirements (as list (cross-cutting stuff like security) and/or use cases)
  - Methodology (What did we do to arrive at the goal?)
  - Results
  - Discussion
  - Conclusion
* Methodology and Results could either be clustered or interlaced, whatever's more readable
* requirements are not part of the context
* further literature about Roadster's internals or ZMQ goes into the appendix
* personal goal (such as producing an opensource library) can be mentioned in the Mgmt Summary
* SE1 literature (something like _Application Design and Management_) has more info on this
* write everything in past tense (from the point of view of a future reader)

### Pending
* [x] fix project plan
* [x] add final milestones ([T: Delivery](https://github.com/thewesch/ba-roadster-doc/milestone/6))
* [ ] plan testing infrastructure ([#14](https://github.com/thewesch/ba-roadster-doc/issues/14))
* [ ] discuss the more technical sides/problems in about 2-3 weeks (11th or 18th Oct 2016)