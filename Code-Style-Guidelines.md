# 1. Naming Conventions

- All names should be written in English.
- Use Get/Set to get or set variables, do not use synonyms
- Names must never have dual meaning, to ensure all concepts are represented uniquely.

**Variables**: must be in mixed case, starting with lower case.

- Single name: 
     > `speed`

     > ~~`Speed`~~

- Compound name:
     > `cameraShake`

     > ~~`camera_shake`~~

- Temporal variables (only used in a few lines of code) should have short names, whilst long-term variables (used multiple times along the code) can have long names.
- Temporal variable:
     >`m`
- Long-term variable:
     >`cameraShake`

- Generic variables: should have the same name as their type.

     >`void SetState(PlayerState* playerState)`

     >~~`void SetState(PlayerState* state)`~~

**Enums**: Must be all uppercase using underscore to separate words and in singular.
     >`PLAYER_STATE_MACHINE`
 
- Enums items: must start with the name of the enum, followed by the name of the item. The name of the item must be in uppercase.
     >`STATE_IDLE`

     >`STATE_TURN_RIGHT`

- If the name of the enum is long and composed, the elements can start with a shortening of the enum, followed by the name of the item. The name of the item must be in uppercase.
     >`PSM_IDLE`

     >`PSM_TURN_RIGHT`

- When creating a variable of the type enum, call it as the enum.
     >`PLAYER_STATE playerState;`

     >~~`PLAYER_STATE state;`~~

- When referring to an enum item, simply write its name.

     >`playerState = PLAYER_STATE_IDLE`; 

     >~~`machine = PLAYER_STATE::PLAYER_STATE_IDLE;`~~


**Constants**: Must be all uppercase using underscore to separate words.
- Also applies to define variables
     >`MOVEMENT_SPEED`

     >~~`movementSpeed`~~

**Functions and methods**: 
- Must be a short explanation of what the function or method does and must be written in mixed cade starting with uppercase

     >`LoadMap()`

- Keep in mind the object the function or method is referred to is implicit and should be avoided in the function or method.

     >`player.GetState();`

     >~~`player.GetPlayerState();`~~


- Names representing a collection of numbers must be in plural

     >`int values[];`

     >~~`int value[];`~~

- Bool variables should use the is prefix

     >`bool isSet, isVisible, isOpen;`

     >~~`bool Set, Visible, Open;`~~


File content must be kept within 80 columns. If you need more columns split the code onto 2 or more lines. Keep in easy to read.
- You can break:
  - After a comma
  - After an operator
Align the new line with the beginning of the expression on the previous line.

     >`for (int table = 0; table < nTables;`

     >`  table += tableStep) {`

     > ` if ((c1.type == COLLIDER_ARROW && c2.type == COLLIDER_IMP) ||`

     >`  (c1.type == COLLIDER_ARROW && c2.type == COLLIDER_IMP))`




     >~~`for (int table = 0; table < nTables; table += tableStep) {`~~

     >~~`for (int table = 0; table < nTables;`~~

     >~~`table += tableStep) {`~~

     >~~`for (int table = 0; table <`~~

     >~~`nTables; table += tableStep) {`~~




**Includes**:
- Should be grouped by their hierarchical position in the system with low levels files first. Leave an empty line between groups of include statements.

     >`#include <iostream>`

     >`#include "SDL\include\SDL_rect.h"`

     >`#include “map.h”`

     >`#include “player.h”`


     >~~`#include <iostream>`~~

     >~~`#include "SDL\include\SDL_rect.h"`~~

     >~~`#include “map.h”`~~

     >~~`#include “player.h”`~~



     >~~`#include "SDL\include\SDL_rect.h"`~~

     >~~`#include “map.h”`~~

     >~~`#include <iostream>`~~

     >~~`#include “player.h”`~~


**Iterator variables**:
- If the variable is a number, use i, (and j, k for nested loops):
     >`for (int i = 0; i < points; ++i)`
     >`for (int j = 0; j < points; ++j)`

- Else, use the standard naming convention:
     >`for (pugi::node animationsNode = node.child(“animation”); animationsNode; animationsNode.next_sibling(“animation”))`

**Number variables**:
- If iterators, increase/decrease them using ++variable/--variable.
     >`++i`

     >~~`i = i + 1`~~

     >~~`i++`~~


- Else, increase/decrease them using variable++/variable--.
     >`speed++`

     >~~`speed = speed + 1`~~

**Whitespace **:
- Use space to improve readability. Add space between operators and operands, commas, and semicolons, and colons. Add space on the outside of parentheses and brackets .

     >`a = (b + c) * d`

     >`while (true)`

     >`doSomething(a, b, c, d)`

     >`for (i = 0; i < 10; i++)`

     >~~`a=(b+c)*d`~~

     >~~`While(true)`~~

     >~~`doSomething(a,b,c,d)`~~

     >~~`for(i=0;i<10;i++)`~~

- Same applies to functions/methods and initialization of variables
     >`App->render->DrawQuad({ 1000, 10, 3, 13 }, 255, 255, 255, 255);`

     >`SDL_Rect rect{ 1, 1, 1, 1 }`

     >`GetProperty("Draw", false)`

     >
     >~~`App->render->DrawQuad({1000,10,3,13},255,255,255,255);`~~

     >~~`SDL_Rect rect{1,1,1,1}`~~

     >~~`GetProperty("Draw",false)`~~




**Parentheses**:
- In compound arithmetic expressions add parentheses, even if they don’t change order of operations.
     >`a = (b * c) + (d / e) - (f % g)`

     >~~`a = b * c + d / e - f % g`~~

     >~~`a = b*c + d/e - f%g`~~

- In Boolean expressions you should add parentheses around sub-expressions.
     >`if ((x + (2 * y) > z) || (p < q))`
     >~~`if (x + (2 * y) > z || p < q)`~~

**Between Lines**:
- Add one blank line between each logical block of code.

     >~~`Matrix4x4 matrix = new Matrix4x4();`

     >~~`double cosAngle = Math.cos(angle);`
     >~~`double sinAngle = Math.sin(angle);`

     >`matrix.setElement(1, 1, cosAngle);`
     >`matrix.setElement(1, 2, sinAngle);`
     >`matrix.setElement(2, 1, -sinAngle);`
     >`matrix.setElement(2, 2, cosAngle);`

`multiply(matrix);`


***
     >~~`Matrix4x4 matrix = new Matrix4x4();`
     >`double cosAngle = Math.cos(angle);`
     >`double sinAngle = Math.sin(angle);`
     >`matrix.setElement(1, 1, cosAngle);`
     >`matrix.setElement(1, 2, sinAngle);`
     >`matrix.setElement(2, 1, -sinAngle);`
     >`matrix.setElement(2, 2, cosAngle);`
     >`multiply(matrix);`~~




**Comments**:

- Put a descriptive comment before a logical block of code. Use // comments rather than	/* ... */    comments.

     >`// do X`
     >`...`

     >~~`/* do X */`~~
     >`...`
     
     >`...`
     >~~`// do X`~~

     >`...` 	~~`// do X`~~

- In variables comments use // in the same line.
     >`int playerX` //Player x coordinate

     >~~//Player x coordinate~~

     >`int playerX` 


# 2. Variables

- Never use magic numbers!
     >`speed = MAX_SPEED`

     >`speed = maxSpeed`

     >~~`speed = 50`~~

- If there is more than one variable of the same type, declarate them in the same line.
     >`int i, j, k, l`

     >~~`int i`~~

     >~~`int j`~~

     >~~`int k`~~

     >~~`int l`~~


- After its declaration, always initialize them.
	- Pointers must be initialized with default nullptr (over NULL).
	     >`char* name = nullptr`
- Floating numbers must be initialized with default 0.0f.
     >`float speed = 0.0f`

- Integer and unsigned integer numbers must be initialized with default 0.
     >`int childs = 0`

     >~~`int i = 0, j = 0 ,k = 0 ,l = 0`~~

     >~~`i = j = k = l = 0`~~

     >`uint points = 0`

- Booleans must be initialized with true or false.
     >`bool isChild= true`

- Minimize the use of global variables.

**Pointers and references**:
- should have their reference symbol next to the type rather than to the name.
     >`char* name = nullptr`

     >~~`char *name = nullptr`~~

**Classes**:
- It is preferred to use private (or protected) variables and access functions instead of public variables, which violate the encapsulation concept (hiding information).

**Structs**:
- It is preferred to use global variables.


# 3. Loops

- do-while loops can be avoided.
- Only use break and continue if they give higher readability.

**Infinite loops**: 
- Use the while(true) form

     >`while (true)`

     >~~`while (1)`~~

     >~~`for (;;)`~~









# 4. Conditionals

- If: when using ifs avoid the use of operators whenever possible

     >`if (isOpen) {}`

     >`if (!isOpen) {}`

     >~~`if (isOpen == true) {}`~~

     >~~`if (isOpen == false) {}`~~



- the conditional should be put on a separate line
     >`if (isOpen)`

     >	`Close()`

     >~~`if (isOpen) Close()`~~

- When working with booleans, put their true form in the if-part and leave the negative one for the else-part.
     >`if (isOpen)`~

     >	`Close()`

     >`else`

     >	`Open()`


- If there is only one sentence after the if-else statement, don’t use brackets.
     >`if (isOpen)`

     >`	Close()`

     >`else`

     >	`Open()`

     >`if (isHit) {`

     >`	speed--;`

     >`	ApplySpeed();`

     >`}`


# 5. Classes and structs
Use a struct when the class is essentially a data structure.

- Class elements must be written in this order

     >`Class SomeClass {`

     >`public:`

     >`	constructor and destructor`

     >`	public functions and methods`

     >`private:`

     >`	private functions and methods`

     >`public:`

     >	`public variables`

     >`private: `

     >`private variables`

     >`};`





# XML

- Booleans: must be 0 or 1.
<fullscreen value=“0”/>
<fullscreen value=“false”/>

- XML data structure

Animations:
<animations>
<idle speed=“10” loop=“1”>
<frame x=“1” y=“454” w=“48” h=“48”/>
<frame x=“50” y=“454” w=“48” h=“48”/>
</idle>
</animations>
