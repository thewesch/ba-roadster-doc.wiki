# Meeting #6
Date: November 24th, 2016

## Progress
* see _Current progress_ in #61

## Problems
* see _Problems_ in #61

## Agenda
* What is the thesis about?
* What's the current progress?
* What are the next steps?

## Goals
* see _Current progress_ in #61

## Meeting Minutes

Attendees: Prof. Mehta, Beat Stettler, Sören Bleikertz, Manuel Schuler,  Patrik Wenger

### Findings
* We can send a mail to Prof. Mehta whenever we want to meet again.

### Pending
* [x] Why is there no sibling comunication?
  - The primary goal of the federation feature is that the root node has a complete overview of all subnodes.
  - A future version of Roadster might have certain subnodes only synchronize on certain subtrees. Sibling communication would have no point, if certain subnodes don't have a complete replica of the DIM.
* [x] Why not use something like Redis Cluster?
  - Client wanted something in his own control and reduce external dependencies such as additional server processes. For the same reason embedded databases are used.
  - A solution based on ZMQ/a pattern from the Zguide seemed more fitting into Roadster's existing design.
* [x] Why is the event journal not append-only?
  - A Case's lifecycle spans multiple states. If it was append-only, the journal would have to be searched for entries for a particular Case. This was the case in an older version of Roadster, but the client prefers the new solution.
* [ ] Induce latency in system tests. 
* [x] Remove the term "consensus" from documentation. 
* [ ] Feature idea: Implement some kind of threshold (number of subnodes) that could initiate a failover in case only the active HA peer's network link to subnodes is down.
* [ ] Feature idea: Sign the config.
  - The feature seems like a good idea at first. But there's really no value added by it, particularly not with regards to security. A cryptographic signature is verified using the signer's public key, and that public key has to be available on the respective node. An attacker with access to the system who wants to change the config file could simply change that public key as well.
* [x] Clarify misunderstanding about which nodes exactly are allowed to connect to ZMQ sockets, based on their public keys.
* [x] Invite client to end presentation.