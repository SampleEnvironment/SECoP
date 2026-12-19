- Feature: Set SEC Node clock over SECoP
- Status: Rejected
- Submit Date: 2018-01-31
- Authors: SECoP committee
- Type: Issue
- PR:
- Version: 1.0

Summary
=======

Should there be a way for the ECS to set the clock of a SEC node over SECoP?


Issue text
==========

Proposal
--------

Provide a means to set the SEC node's clock from the ECS side.

Discussion
----------

In general there may be several clients - each one may try to set the SEC node
time to its own clock.  Only if we consider that all clients have synchronous
clocks, then it is not a problem.

In SECoP, there is the possibility to use relative timestamps.  Instead of
setting the time, the ECS can use the ping message to get the relative time and
then adjust further timestamps accordingly.

As we once agreed that the complexity should be moved more to the ECS side,
Markus suggests that relative timestamps should be used in case of a SEC node
with no synchronized clock, and no standard of clock setting over SECoP should
be provided.

Decision
--------

Rejected at the meeting 2018-02-13 in Grenoble.
