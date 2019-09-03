# The start of our TDD: Technical Design Document


### Universal Coding Conventions
- `private` member variables with one or multiple words
    - `_underscoreCamelCase` 
    - `_Capital` 
- `[SerializeField]` class for private members that you need to access in the inspector
- `public` member variables with one or multiple words
    - `camelCase`  
    - `Capital` 
- `PascalCase()` for all methods

## Signing your code
````
/*
 Author: Your Name
 Created: Look up your IDE's time stamp tool. I will probably offer up some links to several
*/
````
## Signing comments
````
//? E: Here are my two cents in your code!
{ some code }

//? S: Well here's another thing that can help!
{ yet more code }

//? M: The solution I came up with is...
````
_E: I use a [vscode extension](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments) which will turn any comment that follows `//? ` into blue text._

## Inheriting and polymorphism specifics 
### How to Make an Interactable object
When building an interactable script the following must be included to ensure happy and successful compiling.
1. Include member variable `Player interactor;`
2. Override the Interact method and pass in the aforementioned member variable as the parameter
`public override void Interact(Player interactor)  { ... } `


| Accessor             | Methods                       | What it does |
|----------------------|-------------------------------|--------------|
| public void          | `Highlight()`                 |              |
| public void          | `Unhighlight()`               |              |
| public abstract void | `Interact (Player interactor)`| *required    |
|                      |                |              |



### Other topics that need coverage
- [ ] How does the Time Camera work?
- [ ] Time Camera requisites
- [ ] Should we all use 1 IDE? (E: I have a preference)

### Resources to help make this a better document:
- [Markdown table generator](https://www.tablesgenerator.com/markdown_tables) I used to make the table above.