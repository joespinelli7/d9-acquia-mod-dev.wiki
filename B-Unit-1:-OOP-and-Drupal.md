This section will cover OOP concepts you should be competent in to develop for Drupal.

### What is OOP?
- Group related functions & variables into a Unit.
- A Unit is called a "Class".
- Function is "Method".
- Variable is "Property".

### Classes: 
- Programmer-defined data type: includes local functions (methods) and local data (properties).
- You can think of class as a blueprint for making many instances of the same kind of object.
- Term for creating an object is called instantiation:
Instantiation occurs with the keyword `new`
`$my_object = new Class();`, when you instantiate an instance of a class, you get an object
- Ex. create a Zoo program

**Dragon Class:**
- Properties: local data. Color, size, numberOfLimbs, age, type
- Methods: local functions. `burnThings()`, `eat()`, `fly()`
<img width="500" alt="image" src="https://github.com/joespinelli7/d9-acquia-mod-dev/assets/42076766/7ecca4a7-b3b1-4902-9630-294a3e308a85">

- Line 3: begins Dragon class definition
- Lines 6-9: declare properties
- Lines 12-18: the methods
- Scenario where you have to add another animal such as a Penguin, you can't create a Penguin object from the Dragon class b/c although they may have similarities properties such as age and size, many of the actions a Dragon can perform cannot be done by a Penguin.
- This helps us conceptualize what classes we need and how they'll interact, it's up to the developer to define how objects interact with each other.

### Extending a Class and Inheritance:
- Inheritance prevents code duplication (same code being written more than once).
- Child class extends Parent class.
<img width="500" alt="image" src="https://github.com/joespinelli7/d9-acquia-mod-dev/assets/42076766/5731fc4e-e1e4-42b8-944f-8ca68cb0ac3e">

- From diagram above, you can see how Dragon and Penguin class inherit properties and methods from parent Animal class and extend it by adding properties and methods specific to their objects.

**Difference between Extending and Implementing another class:**
- `implements` means you are using the elements of the interface in your class while `extends` means that you are creating a subclass of the base class you are extending. You can only extend one class in your child class but you can implement as many interfaces as you'd like. Implementing is using the functionality of a class but not creating its own subclass.

### Other OOP concepts:
**Access Modifiers:**
Access from the point of view of other code outside the class.
- Public
Access: outside or inside the class. Ex. Penguin class can access any public methods or properties from Dragon class.
- Private:
Access: only from inside the class
- Protected:
Access: subclasses or inside the cla ss

**`$this` keyword:**
Work w/ Properties and Methods within the class itself.
- Ex, in Dragon class needing to refer to a property to use properties value for a method:
<img width="500" alt="image" src="https://github.com/joespinelli7/d9-acquia-mod-dev/assets/42076766/ac0cdc6b-a887-4bf4-b8d7-ce30f4a69358">

**PHP Magic Methods**
Article: https://www.geeksforgeeks.org/what-are-magic-methods-and-how-to-use-them-in-php/
- Called automatically, no need to call them.
- Names always start w/ two underscores __
- Ex: `__construct()`. Used to do something upon creation (instantiation) of an object of a class, usually set a value to a property.

**Namespaces:**
An abstract concept and a way to encapsulate items. In short, files of same name can exist as long as they're in diff. directories.
- E.g. directories and files as namespaces. Two README.md files can exist in diff. directories but cannot in the same directory.
- Drupal code is namespaced by the module name.
- `use` keyword: import functionality of other namespace.