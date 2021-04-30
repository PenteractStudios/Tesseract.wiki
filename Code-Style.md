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
2. Project (internal) files
3. Library (external) files
4. Brofiler
5. “Leaks.h” only if in a .cpp file

```
#include "ThisClass.h"

#include "Globals.h"
#include "Application.h"
#include "GameObject.h"
#include "Modules/AnyModule.h"
#include "Components/AnyComponent.h"
#include "Resources/AnyResource.h"
#include "Utils/AnyUtils.h"

#include "ExternalLibraryHeaders.h"
#include <std/system classes>

#include "Brofiler.h"

#include "Utils/Leaks.h"
```


Make sure to use as little imports as possible. It's important for compilation speed.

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

# Comments

All functions and members in the .h files should be commented. _Exceptions: Constructor, Destructor, Getters & Setters._

Functions that `override` should also not be commented to avoid self-repetition. They must be commented if they introduce a specific funtionality.

The comments must be a short and concise description on what the function does, or what is the member for. Explain when or why it is used if you see fit.

Use comments to subdivide sections of the header. _Core functions, setters, getters, auxiliary funcs, etc..._

Reference members of the class as `'member'` and function calls as `function()` or `classObject->function()` if they come from another class.

Use professional language. Dont break words, use punctuation and casing correctly.

Use Ctrl+K+D to tabulate the file correctly!!


	// ------- Core Functions ------ //
	virtual void Init();				// Initialises the Component attributes to default values. Called on gameObject->InitComponents().
	virtual void Update();				// Updates the Component when something special happens. Will do something if 'type' is not UNKOWN.

	// ---- Visibility Setters ----- //	**_do not comment!_**
	void Enable();
	void Disable();

	// ---------- Getters ---------- //	<-- **_Keep the same width for all sections!_**
	ComponentType GetType() const;

	private:
	const char* objName = " ";			// This comment may be redundant, but for the sake of consistency and just in case, write it.
	ComponentType type = ComponentType::UNKNOWN;	// See ComponentType.h for a list of all available types.

It is advised to write the comments as the last step before merging the branch, this way you don't loose time writing an explanation for a member or function that you might remove or change later on.

# Other

Remember to specify destructors in base classes (or else it can cause undefined behavior).

Use “class enum” instead of “enum” when possible.
