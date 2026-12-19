- Feature: JSON values vs documents
- Status: Final
- Submit Date: 2018-01-30
- Authors: SECoP committee
- Type: Issue
- PR:
- Version: 1.0

Summary
=======

May the third part of a message be a simple JSON value (e.g. a bare string or
number), or does it have to be a JSON document (object or array)?


Issue text
==========

Let's first define:

* a *JSON document* is either a *JSON object* or a *JSON array*
* a *simple JSON value* (for example a bare string or number) is a *JSON value*,
  which is not a *JSON document*

Some JSON libraries do not allow simple JSON values in their conversion
functions.  Whether or not a simple JSON value is a valid JSON text, is
controversial, see this `stackoverflow issue
<https://stackoverflow.com/questions/19569221>`_ and :rfc:`8259`.

Decision
--------

The third part of a SECoP message can be any JSON value.

Programming Hint
----------------

If an implementation uses a library, which can not convert simple JSON values,
the implementation can add square brackets around a JSON value, decode it and
take the first element of the result.  When encoding the reverse action might be
used as a workaround.  See also :rfc:`7493`.
