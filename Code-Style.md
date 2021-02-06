# Casing

* FileNames
* variableNames
* FunctionNames
* ClassNames
* memberNames
* MethodNames

# Brackets

Brackets in same line

Never do one line if/if-else in new lines (you can do one-line ifs in the same line). 

# Headers

Remove as many imports as possible from headers. Move them to .cpp file if possible.

Remove as much code from headers as possible (inline getters and setters in the .cpp).

# Imports

Order (separate blocks with a blank line):
1. Header file
2. Project files
   1. globals.h
   2. gameobject.h
   3. components.h
   4. application.h
   5. modules.h
   6. panels.h
3. Library files
4. Brofiler
5. “Leaks.h” if in a .cpp file

Go as small as possible with imports. It’s better to use multiple imports of small files than a big import.

# Classes

Basic order:
1. Public members
2. Protected members
3. Private members

Specific order:
1. Constructors / Destructors
2. Overridden Methods
3. Methods
4. Class Members (variables)??

Respect the order in the .h file inside the .cpp file too.

Always use override when overriding base class methods.

Always use virtual when a method is meant to be overridden.

# Other

Remember to specify destructors in base classes (or else it can cause undefined behavior).

Use “class enum” instead of “enum” when possible.
