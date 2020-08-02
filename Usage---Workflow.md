Toot has many moving parts, so you can personalize every moment of a tutorial.

# The workflow
The workflow can be viewed as the "manager" & "workers" that work on some data.

The "manager" being the `Tooter` class. It will receive all of the "workers" and use them when a tutorial step requires it.
Here are the "workers":
- `ITootEmphasizer`: takes care of emphasizing (and deemphasizing) the DOM element that a `TootStep` is for.
- `ITootDisplay`: take care of showing (and hiding) the `TootStep`'s text & interactions to the user.

Finally, there is the `TootStep`, mentioned earlier. This is the data, because the system is build so you never directly instantiate this class.
The idea is to store every tutorial step in a json, so you can load it at anytime, anywhere with ease.

Once you add your `ITootEmphasizer`, `ITootDisplay` & `TootStep` to a `Toot`, you can call `Toot.show(...)` by passing it an array of the ids you gave to the `TootStep`s. That array effectively represents the tutorial. 