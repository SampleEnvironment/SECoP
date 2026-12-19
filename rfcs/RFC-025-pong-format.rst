- Feature: Pong Format
- Status: Final
- Submit Date: 2018-06-05
- Authors: SECoP committee
- Type: Issue
- PR:
- Version: 1.0

Summary
=======

Make the syntax of the `pong` message consistent with the other messages.


Issue text
==========

Proposal
--------

For a more consistent syntax, the pong syntax should be:

.. code::

    pong <id> [null, {"t": <localtime>}]

For debugging purposes, when *id* in the ping command is omitted, in the pong
command there are two spaces after **pong**.  A client SHOULD always send an
id.  However, the client parser MUST treat two consecutive spaces as two
separators with an empty string in between.

With no timestamp, the pong message will contain an empty JSON object for the
qualifiers:

.. code::

    pong <id> [null, {}]

Decision
--------

Decided 2018-06-13 in Lund.
