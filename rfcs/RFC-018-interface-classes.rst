- Feature: Interface Classes
- Status: Obsolete
- Submit Date: 2018-01-30
- Authors: SECoP committee
- Type: Issue
- PR:
- Version: 1.0

Summary
=======

How to describe more specific kinds of modules without ending up with a huge
number of interface classes?

This issue is superseded by :ref:`rfc-027`, which collects the proposals for
additional interface classes.


Issue text
==========

Actually, only 3 interface classes are defined:

* readable (having at least the parameters *value* and *status*)
* writable (additional parameter *target*)
* drivable (additional command *stop*)

When thinking about interface classes defining more concrete types of modules,
we might possibly get a huge number of classes, as a lot of combinations of
options are imaginable.

Proposal
--------

In addition to the module property *interface_class*, *features* is introduced.
A feature describes a certain functionality, possibly using a number of
parameters and/or commands with predefined meanings.  A feature may also have
dependencies on other features or on the interface class.

Discussion
----------

Explicit listing of features seems better than guessing them from the existence
of parameters.

Open question: how to figure out the difference of an unknown base class to a
known base class?

Markus proposes to use features instead of interface classes.

Video conference 2018-11-07
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Markus does not support this.  An experiment can be performed without features
or classes, just by addressing the parameters and commands in a generic way.

Klaus wants more discussion about this.

Enrico supports this.
