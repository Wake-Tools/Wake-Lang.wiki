## Quote

Usually quote are used to send argument with space, or path with space. 

This can be result in a nightmare when you have not planned quote for every path of your build process

What happen when you send a path containing a space to your app?

`python C:\My Folder\Script.py`

This is will likely fail to

`python C:\My` with arg `Folder\Script.py`

Solution is to add quote

`python "C:\My Folder\Script.py"`

But maybe 99% of the time you never use space in your path, and someday someone add a space and break all your build process :(

So for now the solution is to add quote everywhere for everything
  
Here with variable, we don't take any chance:

`python "{path}Script.py"`

But this add an extra layer of complexity

Instead, what about if we use a single char to represent spacing? 

So with this principle, we do not mix separator and spacing

But which char can be used as space, without going to an escaping frenzy?

Luckily we have a series of special character in the ascii table that was forgotten and they can be used to extend our alphabet.

So wake take the problem in a different way

In the ascii table, first *31 chars* are used for control code, and they can be used for this purpose

Here is one interesting code #1

* SOH Start of Heading [0x01] - Caret notation ^A

Interestingly, you can add this code using a caret notation in most applications, for example in _Notepad++_ by pressing `CTRL+MAJ+A` give the *SOH*

Then SOH can be represent as a single 'dot' to represent a 'space' and not a delimiter

See here:

`python C:\MyFolder\Script.py`

No quote, no nightmare. Simplicity is your friend