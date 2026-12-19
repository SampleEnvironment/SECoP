- Feature: Default Parameters 'value' and 'target'
- Status: Rejected
- Submit Date: 2018-01-30
- Authors: SECoP committee
- Type: Issue
- PR:
- Version: 1.0

Summary
=======

May the parameter name be omitted in messages referring to the `value` or
`target` parameter?


Issue text
==========

In some implementations, in the "read" and "update" messages "<module>:value"
can be just replaced by "<module>", and in "change" and "changed" message
"<module>:target" can be replaced by "<module>".

Decision
--------

All messages sent by clients and servers MUST contain the parameter name when
referring to the *value* or *target* parameter. However, they may support these
shortcuts on messages received, but they do not need to.
