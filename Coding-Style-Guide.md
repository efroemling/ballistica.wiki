## Motivation
One principle in the Ballistica project as compared to the original BombSquad code is more organized code and coding conventions. When I started writing BombSquad I was not very concerned with such things since it was just me, but now my hope is to get more people involved, and in my experience it is good for enforce common standards in group projects to keep things equally accessible to all. Some of this can be enforced automatically via linters, but some more stylistic and philosophical choices cannot be. I'll try to list those here to avoid surprises.

## Lint Checks
The root project Makefile contains several targets used to check code. You can run `make check` to run them all, or run `make help` and look under the 'Checking' section for individual ones, which can be more efficient. For instance, `make pylint` will run only PyLint checks, which encompasses most style-related checks. Note that in order for code to be accepted into the project it will need to pass all of these tests. (if `make preflight` passes, you can be pretty certain your code is acceptable).

## Python Style