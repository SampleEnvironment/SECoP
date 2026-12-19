- Feature: Adjust Datatypes
- Status: Final
- Submit Date: 2018-10-25
- Authors: SECoP committee
- Type: Issue
- PR:
- Version: 1.0

Summary
=======

Simplify the description of the `tuple` datatype, make the wording of `struct`
easier, and make the limits of datatypes consistent.


Issue text
==========

Motivation
----------

The current definition of the ``tuple`` datatype uses superfluous nesting.
The current wording of the ``struct`` datatype is difficult.

Proposal
--------

1.  Change the datatype of ``tuple``
    so it contains the datatypes of its elements as
    elements 2..N of the ``tuple`` datatype. i.e. change:

    .. list-table::
        :widths: 20 80
        :stub-columns: 1

        * - Datatype
          - | ``["tuple", [<datatype>, <datatype>, ...]]``

        * - Example
          - | ``["tuple", [["int"], ["string"]]]``

        * - Transport example
          - | as JSON-array:
            | ``[300,"accelerating"]``

    to:

    .. list-table::
        :widths: 20 80
        :stub-columns: 1

        * - Datatype
          - | ``["tuple", <datatype>, <datatype>, ...]``

        * - Example
          - | ``["tuple", ["int"], ["string"]]``

        * - Transport example
          - | as JSON-array:
            | ``[300,"accelerating"]``

2.  Rename the ``struct`` datatype to ``collection`` or something better
    expressible if not filled during transport.

3.  Re-order the limits consistently in all datatypes having limits
    (e.g. in min,max order).

4.  Make limits mandatory.

Discussion
----------

Preliminary discussion quickly postponed until Lutz is back again.

Video conference 2018-11-07
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Decisions:

- Proposal accepted with one minor change: ``["double"]`` should be able to
  specify ``null`` for each of its limits.
- Another change of structure in the descriptive data was also decided: the
  listing of modules/accessibles which so far used a list of 2*N elements is
  changed to a list of N 2-tuples, stronger grouping the names with the named
  items.
- Closing this issue.
