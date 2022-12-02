## Episode 1: Hello World!
In this first tutorial we’re going to learn how to issue commands to BombSquad as it is running, which is very useful for modding and tinkering purposes.

* **Option 1: The In-Game Console**

If you are running BombSquad on Mac, Windows, or Linux, you can simply press backquote (`) or F2 to bring down the system console which will let you issue Python commands directly to the game. 

* **Option 2: [Workspace](https://github.com/efroemling/ballistica/wiki/Workspaces)**


### Ok, you’re connected; now say hello.
At this point you can enter python commands for the game to run.  As an example, type the following and hit return:

```python
dir(ba)
```

This will print a list of everything in the ‘bs’ module, which contains bombsquad’s core functionality.  To learn more about something, you can use the builtin Python help.  For instance, type the following to learn about the ‘bs.screenMessage’ function:

```python
help(ba.screenmessage)
```

As you can see via help, this function lets us print stuff to the screen.  Let’s give it a whirl by typing the following:

```python
ba.screenmessage("HELLO WORLD!")
```

When you hit return you should see that message pop up in BombSquad.  Ta-da!

And that’s it for our first tutorial.  In the next tutorial we’ll build on that by looking at BombSquad’s internal scripts and starting to modify them for our nefarious purposes.  Cheers!

[Modding guide main page](https://github.com/efroemling/ballistica/wiki/Modding-Guide)