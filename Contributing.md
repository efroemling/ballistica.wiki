If you'd like to contribute to the project, the following is a list of guidelines and potential ways to do so:

## Bug Fixes:
These are always welcome, and often the easiest way to get started contributing to the project. During normal operation, the app should print nothing to stdout/logs, so if you see stack traces or other messages showing up there it generally means something is wrong that can potentially be fixed.

## Code Cleanup:
Some of Ballistica's code dates back to 2004(!) and so there are numerous places that could be tidied up or modernized. Some examples include creating proper Python [Enum](https://github.com/efroemling/ballistica/wiki/Knowledge-Nuggets#enums-are-handy) classes to replaced hard-coded string values, creating Python [Data Classes](https://github.com/efroemling/ballistica/wiki/Knowledge-Nuggets#data-classes-are-handy) to replace simple dictionaries, or simply breaking dwon overly large or complex classes and methods into more manageable/extensible pieces.