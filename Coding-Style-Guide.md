## Motivation
One principle in the Ballistica project as compared to the original BombSquad code is more organized code and coding conventions. When I started writing BombSquad I was not very concerned with such things since it was just me, but now my hope is to get more people involved, and in my experience it is good to enforce common standards in group projects to keep things consistent and equally accessible to all. Some of this can be enforced automatically via linters, but some more stylistic and philosophical choices cannot be. This page will serve as a list of those. If you plan to contribute to the project, please look over these and try to be a 'good citizen' by conforming as much as possible to these conventions. And if you feel that something should be added or changed here, let's discuss it.

## Lint Checks
The root project Makefile contains several targets used to check code. You can run `make check` to run them all, or run `make help` and look under the 'Checking' section for individual ones, which can be more efficient. For instance, `make pylint` will run only PyLint checks, which encompasses most style-related checks. Note that in order for code to be accepted into the project it will need to pass all of these tests. (if `make preflight` passes, you can be pretty certain your code is acceptable).

## Python Guidelines

### Base Guidelines
1. Follow all rules in [PEP-8](https://www.python.org/dev/peps/pep-0008/), Python's official style guide. This covers many areas such as capitalization, spacing, and naming conventions.
1. In addition, follow the [Google Python Style Guide](http://google.github.io/styleguide/pyguide.html) when possible (minus the exceptions listed below). This includes many smart coding practices which help keep things readable and maintainable by others.

### Exceptions, Clarifications, and Additions:
1. #### Auto-formatting is your friend.
    Our auto-formatting will handle a large amount of [PEP-8](https://www.python.org/dev/peps/pep-0008/) compliance. Run `make format` in a terminal in the root of the project to auto-format everything. This will take a little longer the first time you run it but should be very fast afterwards. Remember to reload your files after you do this if your editor doesn't do so automatically. It can sometimes be convenient to code 'quick and dirty' and rely on this auto-formatting to make things pretty afterwards.
1. #### Limit lines to 79 characters.
    As per [PEP-8](https://www.python.org/dev/peps/pep-0008/). This should generally be handled by auto-formatting, but sometimes you may be required to break up long strings/etc. I used to be against the idea of limiting line lengths based on arbitrary technical limitations of long-obsolete equipment (come on, what modern monitor can only display 80 lines!?!), but over time I've come to see it rather as an agreed-upon standard allowing multiple editors to be set up side by side while ensuring that all code is visible. And I think it subtly encourages some good coding practices such as avoiding excessive nested conditionals since that results in very cramped looking code.
1. Use spaces, not tabs, and 4 spaces per indentation level.
1. #### Avoid wildcard imports.
    Don't do things like: `from foo import *` because it makes it unclear which names are present and where names come from.
1. #### Importing classes/functions is ok.
    [Section 2.2](http://google.github.io/styleguide/pyguide.html#22-imports) of Google's style guide states to never import classes or functions directly, but this is allowed in Ballistica, as I feel it is often the cleanest looking option for working with the game's package hierarchies.
    ```python
    # Too wordy (though maybe ok for limited use):
    import bastd.ui.config
    checkbox = bastd.ui.config.ConfigCheckBox()

    # Less wordy, but 'config' is not very descriptive by itself:
    from bastd.ui import config
    checkbox = config.ConfigCheckBox()

    # More descriptive but adds extra names to keep track of:
    import bastd.ui.config as stdconfigui
    checkbox = stdconfigui.ConfigCheckBox()

    # Feels cleanest as long as the class name is sufficiently descriptive:
    from bastd.ui.config import ConfigCheckBox
    checkbox = ConfigCheckBox()
    ```
1. #### Use descriptive public names.
    In line with the previous note, try to keep public names significantly descriptive on their own without relying on the package hierarchy to clarify their meaning, even if this results in a bit of redundancy. For instance, the class name 'bastd.ui.appinvite.AppInviteWindow' is preferable to 'bastd.ui.appinvite.Window'. This way the class can be imported directly without resulting in an ambiguous 'Window' name. This also enables a design pattern where all public names are imported into the top level package module and the package hierarchy is essentially just for internal organization (see the 'ba' package as an example of this).
1. #### It's ok to use staticmethod.
    [Section 2.17](http://google.github.io/styleguide/pyguide.html#217-function-and-method-decorators) of Google's style guide states to avoid `@staticmethod` and instead use module-level functions for such purposes. Because Ballistica encourages importing classes directly, `@staticmethod` is acceptable too as it can keep functionality bundled with its relevant classes and avoid the need for additional imports.
1. #### Don't explicitly inherit from object.
    [Section 3.9](http://google.github.io/styleguide/pyguide.html#39-classes) of Google's style guide says to always have classes inherit from 'object' if they do not inherit from other classes. Since Ballistica is Python 3+ only, this is unnecessary and should be avoided.
1. #### Use f-strings.
    [Section 3.10](http://google.github.io/styleguide/pyguide.html#310-strings) of Google's style guide says to use the `format` method or `%` operator for formatting strings. Since Ballistica is using newer versions of Python, [f-strings](https://www.python.org/dev/peps/pep-0498/) are available and preferred, as they are generally more efficient and more readable. 
1. #### Avoid backslashes for line continuation.
    In many cases parentheses can be used instead, which will allow auto-formatting to work better.
    ```python
    # Don't do this:
    # (running 'make format' will ignore these lines due to the '\'s)

    from typing import Any, Optional, Dict, Union, Iterable, ClassVar, \
         List, Set, Mapping, Tuple

    my_val = first_value + second_value + third_value + fourth_value \
         + fifth_value + sixth_value + seventh_value + eighth_value

    # Do this:
    # (running 'make format' will keep these lines nice and pretty for you)
  
    from typing import (Any, Optional, Dict, Union, Iterable, ClassVar,
                        List, Set, Mapping, Tuple)

    my_val = (first_value + second_value + third_value + fourth_value
              + fifth_value + sixth_value + seventh_value + eighth_value)
    ```
1. #### Influence code layout with trailing commas.
    Ballistica's auto-formatting is set up so trailing commas can be used to hint at code layout. Use your best judgement on what is more readable for your particular set of data, function call, etc. There are corner cases where our auto-formatting looks unreadable by default but by futzing with trailing commas it can be much improved. Remember, however, that in certain cases a trailing comma can change the meaning of code: `(1)` is simply an int within (unnecessary) parentheses while `(1,)` is a tuple containing a single int.
    ```python
    # Running 'make format' will give the following results
    # without and with a trailing comma, respectively:

    mylist = ['first', 'second', 'third', 'fourth']

    mylist = [
        'first',
        'second',
        'third',
        'fourth',
    ]
    ```
1. #### Handle 'Existable' objects with care.
    Some Ballistica classes such as ba.Node, ba.Player, ba.InputDevice, and ba.Actor represent entities that can cease to 'exist' at some point independent of their Python lifecycle (as revealed through their `exists()` function). An example of this is a player disconnecting from a game; although the corresponding ba.Player objects will remain for as long as references to them remain, attempting to use them after the player has left (when `exists()` returns False) may result in errors. The following practices should be observed to minimize the chance of such problems occurring:
    1. Code that optionally accepts an 'Existable' object should use the value of `None` to represent the no-object case; it should never accept non-existing objects for that purpose. For example, the constructor for an explosion object which may or may not originate from a `ba.Player` could take a `source_player` argument with `Optional[ba.Player]` as its type. This clearly communicates to the caller (and to the static type checker) that a player is optional, which would not be the case if it only accepted only `ba.Player` and checked `exists()` at runtime.
    1. Code receiving an 'Existable' object as a function argument/etc. should assume that the object still exists, and is encouraged to use statements such as `assert obj.exists()` or simply `assert obj` to verify this. If an invalid object is passed, it is the fault of the caller and should be fixed on that end either by passing `None` or by avoiding the call. The `ba.existing()` function can be useful on the calling end for handling such cases by converting invalid objects to None.
    1. Code passing or otherwise exposing 'Existable' objects should be written defensively if there is any chance that the object has died since it was acquired. For instance, if a `ba.Player` reference is stored at the start of a game and then passed to a function at a later time, it should be passed as `ba.existing(player)`, which will translate invalid references to `None` and inform the type system that it is now an `ba.Player | None`, not simply a `ba.Player`. If, however, the player reference gets used immediately at the start of the game when it is received, it can be logically assumed that it still exists and can be passed directly (player departures are high level events on the main event loop and it can be assumed they will not happen in the middle of a continuous block of code).
    ```python
    # Examples of handling 'Existable' objects properly:

    def print_player_name(player: ba.Player) -> None:
        """Print a name given a player."""

        # We should assume the player we were passed still exists.
        # (the caller needs to be fixed otherwise)
        assert player.exists()

        print(f'Player name is {player.get_name()}')

    def print_possible_player(player: ba.Player | None) -> None:
        """Print a player name if a player is passed."""

        # IF we were passed a player, we should assume they still exist.
        # (the caller needs to be fixed otherwise)
        assert player is None or player.exists()

        if player:
            print(f'Player name is {player.get_name()}')
        else:
            print('No player was given.')

    def print_player_later(player: ba.Player) -> None:
        """Print a player name later if they are still around."""

        # We should assume the player we were passed still exists.
        # (the caller needs to be fixed otherwise)
        assert player.exists()

        # Print the player name one second in the future. However, they may have
        # left before our print fires, so we'll need to use ba.existing() to
        # convert an invalid reference into None (which changes its type from
        # 'Player' to 'Optional[Player]' in the type-checker's eyes).
        ba.timer(1.0, lambda: print_possible_player(ba.existing(player)))
    ```
1. #### Expose complete, strong types by default.
    Ballistica's type checking makes use of Python [Generics](https://mypy.readthedocs.io/en/stable/generics.html), which means that sometimes the type checker knows more about object types than Python itself does at runtime. For instance, if an object is declared with the type `list[float]` then the type checker will prevent us from writing code that adds a string or a bool to that list. At runtime, however, all lists are simply of type `list` and Python will happily let us add anything to it. So for type checking to be effective, we need to make sure that our complete static types remain intact in as much code as possible so we don't silently do illegal stuff.
    ```python

    # Example of unbound generics reducing the effectiveness of type checking:

    mystrings: list[str] = ['foo', 'bar']
    mystrings.append(1)  # Mypy will flag this as an error as we would expect.

    def add_int_to_list(targetlist: list) -> None:
        # targetlist is an unbound generic, ie: list[Any], therefore
        # we can add anything to it without triggering errors.
        targetlist.append(1)

    # Mypy will NOT flag this as an error although it breaks our internal logic. 
    add_int_to_list(mystrings)
    ```
    These same principles apply to Ballistica's generic types: things like `ba.Activity`, `ba.Player`, and `ba.Team`. For example, `ba.Player` declarations can specify a team type and `ba.Team` declarations can specify a player type, which allows code such as the following to be type-checked: (see notes [here](https://github.com/efroemling/ballistica/wiki/Knowledge-Nuggets#mypy-getting-a-variables-type) on using the `reveal_type()` function)
    ```python

    # Define a MyTeam that knows it contains MyPlayers and vice versa:

    class MyTeam(ba.Team['MyPlayer']):
        pass

    class MyPlayer(ba.Player[MyTeam]):
        def __init__(self) -> None:
            self.score = 0

    # This function properly uses concrete bound types:
    def print_teammate_scores(player: MyPlayer) -> None:
        for i, p in enumerate(player.team.players):
            print(f'teammate {i} score is {p.score}')

            # Because Mypy knows that player is a MyPlayer, it knows
            # that player.team is a MyTeam and thus that
            # player.team.players is a list of MyPlayers. Thus,
            # reveal_type(p) will display 'MyPlayer' here and Mypy
            # can properly type check its use.

            # ..and thus this code will properly be caught as an error.
            # "MyPlayer has no 'total_score' attribute"
            print(f'teammate {i} score is {p.total_score}')

    # This function, however, uses unbound generics and is unsafe:
    def print_teammate_scores_bad(player: ba.Player) -> None:
        for i, p in enumerate(player.team.players):

            # Here, 'player' has an unbound generic type: ba.Player[Any].
            # Therefore, the type checker doesn't know what type
            # 'player.team' is, much less 'player.team.players'.
            # Thus, reveal_type(p) will display 'Any' here.

            # ..and this broken code will not be caught until runtime
            # when it triggers an AttributeError.
            print(f'teammate {i} score is {p.total_score}')

    ```
    So what is the lesson here?

    It is not always obvious when code is unsafe due to unbound generics or types becoming `Any`. Ideally the user should [look out for these situations](https://github.com/efroemling/ballistica/wiki/Knowledge-Nuggets#beware-the-any-type), but they can be easy to miss.

    To help in this process, code intended for reuse should be written defensively to avoid creating these scenarios as much as possible.

    As a real-world example, let's create a class designed to be sent as a 'message' between Actors, Activities, etc. We will start by doing it the wrong way:
    ```python
    class PlayerIsAwesomeMessage:
        """Inform something that a specific player is, in fact, awesome."""
        def __init__(self, player: ba.Player) -> None:

            # We want these messages to be usable by any game type
            # no matter what player type they use, so we need
            # to accept/store ba.Player (ie: ba.Player[Any])
            self.player = player

    # Code in an Activity, Actor, etc. might handle these messages in this way:
    def handlemessage(msg: Any) -> None:
        if isinstance(msg, PlayerIsAwesomeMessage):
            
            # reveal_type(msg.player) will give 'ba.Player[Any]' here, and thus
            # reveal_type(msg.player.team) will give 'Any', which means the
            # following code is completely not type checked. If we later rename
            # or remove the 'awesomeness' attribute from the team, or simply
            # mistype it here, we will not know this code is broken until we
            # hit it at runtime.
            msg.player.team.awesomeness += 1
    ```
    Technically we could improve type safety here be inserting an `assert isinstance(msg.player, MyPlayer)` before the last line, but most users would not think to do this and by default we would have silently un-typechecked code. So how do we improve this?
    
    One might think we should make PlayerIsAwesomeMessage itself a generic class:
    ```python
    from typing import Generic, TypeVar

    T = TypeVar('T', bound=ba.Player)

    class PlayerIsAwesomeMessage(Generic[T]):
        """Inform something that this player is, in fact, awesome."""
        def __init__(self, player: T) -> None:
            self.player = player

    # Ok, we've created a generic class; its 'T' type will be dependent
    # on the type of player we pass it. 

    msg = PlayerIsAwesomeMessage(myplayer)

    # So if we do a reveal_type(msg) here, we will see
    # 'PlayerIsAwesomeMessage[MyPlayer]' and reveal_type(msg.player)
    # will give us 'MyPlayer'. So this 'msg' object is now type-safe.
    # That's good.

    # ...BUT...

    # ...this doesn't actually help on the receiving end of our use case:
    def handlemessage(msg: Any) -> None:
        if isinstance(msg, PlayerIsAwesomeMessage):
            # If you recall, extended type info such as generic
            # type-arguments is not available at runtime. In Python's eyes,
            # there is a single PlayerIsAwesomeMessage type, and we can't do
            # something like `isinstance(msg, PlayerIsAwesomeMessage[MyPlayer]).`
            # So at this point in the code, reveal_type(msg) will give us
            # 'PlayerIsAwesomeType[Any]', and reveal_type(msg.player) now gives
            # us 'Any', which is actually WORSE than our previous attempt which
            # at least gave us ba.Player[Any].
            msg.player.this.code.will.not.be.typechecked(':(')

            # We could, once again, do `assert isinstance(msg.player, MyPlayer)`
            # or use typing.cast() to get a strong type, but we want strong
            # types to happen by default, not through extra work.
    ```
    So hmmm; what to do?

    Thankfully there is a somewhat elegant solution for this scenario: require the user to pass a Type.
    ```python
    from typing import Type, TypeVar

    T = TypeVar('T', bound=ba.Player)

    class PlayerIsAwesomeMessage:
        """Inform something that this player is, in fact, awesome."""
        def __init__(self, player: ba.Player) -> None:

            # We still store a ba.Player[Any], but we make
            # it private so the user won't access it directly.
            self._player = player

        # Now, to access our player value, we simply
        # require the user to pass the player type they
        # are dealing with, and return our player as that
        # type. This will be a known constant for any given
        # game module so this isn't too ugly a thing to do.
        def getplayer(self, playertype: Type[T]) -> T:
            assert isinstance(self._player, playertype)
            return self._player

    def handlemessage(msg: Any) -> None:
        if isinstance(msg, PlayerIsAwesomeMessage):

            # Now accessing the message's player is a bit
            # more verbose, but it 'forces' strong typing which
            # is a worthwhile tradeoff.
            msg.getplayer(MyPlayer).team.awesomeness += 1

            # So now reveal_type(msg.getplayer(MyPlayer)) gives
            # us 'MyPlayer' and all access is properly type
            # checked by default. Hooray!
    ```
    The moral of this story is to try and encourage strong typing in a fashion that fits the use-case. Because messages are passed as opaque objects and player types are constant across a given game, explicitly asking for the player type is a good solution here. In other cases generic classes may be more elegant, or hard-coding a concrete player type might be. Just consider the situation and try to avoid propagating that dreaded `Any`.

## C++ Guidelines

### Base Guidelines
1. As much as possible, follow the advice in the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) except for the overrides noted below.

### Exceptions, Clarifications, and Additions:
1. #### C++ Exceptions Allowed
    Google's [guidelines](https://google.github.io/styleguide/cppguide.html#Exceptions) disallow the use of C++ exceptions largely in order to play nicely with existing non-exception-friendly code. Because we are a monolithic codebase and can ensure consistent exception handling throughout, we embrace their use.

2. #### Private Function Names
    Google's [guidelines](https://google.github.io/styleguide/cppguide.html#Function_Names) do not specify special naming for private functions, but we optionally add a trailing underscore to them in a similar manner to private member variables.
    ```c++
    class MyClass {
      public:
        void MyPublicMethod() {}
      private:
        void MyPrivateMethod_() {}
    }
    ```

3. #### Getter/Setter Function Names
    Google's [guidelines](https://google.github.io/styleguide/cppguide.html#Function_Names) specify that getter/setter functions may be named like variables (snake_case()) instead of the usual PascalCase(). We want to elaborate on and slightly modify this convention. In a nutshell, snake_case functions should always resolve to a simple direct access of some contained object.
    - Snake-case methods should always be defined within the class declaration (allowing the compiler to optionally inline the code in all circumstances).
    - Virtual functions should never be snake_case, as they will never be inlined and involve looking up function pointers based on the class.
    - Snake-case methods should do nothing but assign to or return member variables and should contain no other logic or side effects or checks when compiled in release mode. This means assert() or other such debug-mode-only checks are allowed, but things like BA_PRECONDITION() are not (since BA_PRECONDITION() runs in release mode).
    - Snake-case methods should only access values directly contained in themselves or in embedded child objects; pointer redirections count as logic and are disallowed. So a getter that returns `subobj_.pos.x` can be snake_case but one that returns `subobjptr_->pos.x` can not.
    - Snake-case methods may themselves call methods or operators of child objects, but only ones that meet all this same simple-direct-access criteria (so that the entire nested function chain can be optimized down to a simple member variable access). Generally this means calling other snake_case methods of self or child objects is ok, but calling operators depends on what the operator does.
    - Though this slightly blurs the 'no-logic' rule, we also allow snake_case for simple value comparisons; in particular returning whether a value is nullptr or not. A statements such as `foo.exists()` can be more convenient than `foo.get() != nullptr`.
    - Functions that qualify for snake_case naming may still choose to use PascalCase if they are not performance sensitive; this way they don't need to be renamed in the future if checks or side effects are added.

    With these guidelines adhered to, a user calling a snake_case method can assume that the function call will be optimized away into a direct access of underlying class instance data, meaning that snake_case methods can be conceptualized simply as direct member variable access.
    ```c++
    // Some examples of methods that should and should not be snake_case:
    class MyClass {
      public:

        // Defined inline and simple access; can be snake_case.
        auto foo() const { return foo_; }

        // Extra logic involved beyond getting/setting;
        // should not be snake_case.
        auto FooNext() const { return foo_ + 1; }

        // Defined inline and simple assignment: can be snake_case.
        void set_foo(int val) { foo_ = val; }

        // Not defined inline; should not be snake_case.
        void SetFoo(int val);
        
        // Has checks or side effects only on debug builds:
        // can be snake_case.
        void set_bar(int val) {
          assert(val > 0);
          bar_ = val;
        }

        // Has checks or side effects on all builds:
        // should not be snake_case.
        void SetBar(int val) {
          BA_PRECONDITION(val > 0);
          bar_ = val;
        }

        // Multiple variables involved but logically still
        // simple value assignment: can be snake_case.
        void set_eep(int val1, int val2) {
          eep1_ = val1;
          eep2_ = val2;
        }

        // Calling member method which itself resolves to
        // direct member access: can be snake_case.
        auto foof() const -> Foof* {
          return foof_.get();
        }

        // Pointer redirection constitutes extra logic;
        // should not be snake_case.
        auto FoofSubVal() const {
          return foof_.get()->subval;
        }

        // No pointer redirection here; can be snake_case.
        auto foof2_sub_val() const {
          return foof2_.subval;
        }

        // Accessing operator* of a member which in this case
        // (Object::Ref) performs checks and may throw exceptions;
        // should not be snake_case.
        auto Foof() -> Foof {
          return *foof_;
        }

        // Simple single value comparison; can be snake_case.
        auto has_foof() const { return foof_.get() != nullptr; }

      private:
        int foo_{};
        int bar_{};
        int eep1_{};
        int eep2_{};
        Object::Ref<Foof> foof_;
        Foof foof2_;
    }
    ```

---

[[<<  Editor Setup | Editor Setup]]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
[[Dependency System  >> | Dependency System]]