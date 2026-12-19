- Feature: wanted_target Parameter
- Status: Rejected
- Submit Date: 2017-11-27
- Authors: SECoP committee
- Type: Issue
- PR:
- Version: 1.0

Summary
=======

Should there be a separate `wanted_target` parameter, so that `target` reflects
the value actually used by the hardware?


Issue text
==========

From the minutes of the meeting on 27 November 2017:

Create an issue (to be discussed) for:
reading the (RO) target parameter gives you the hardware value.

If there is no start command available, writing to the (RW) wanted_target
starts the action, else you need to call start() after writing to
wanted_target.  In any case, the target parameter reflects the value used by
the hardware.

Decision
--------

Lutz thinks that looking at the status (and predefining a few values for it) may
be sufficient and to have an additional parameter 'wanted_target' can be
avoided.

Rejected (decision meeting 2018-02-13 in Grenoble).
