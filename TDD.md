# The start of our TDD
## Technical Design Document

### Universal Coding Conventions
- private member variables
    - if > one word then `_underscoreCamelCase`
    - else `_Capital` case
- private members that you need to access in the inspector should have the `[SerializeField]` class
- public member variables  
    - if > 1 word then `camelCase` 
    - else `Capital` case.
- All methods should be `PascalCase()` whether they have parameters or not.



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


### Resources to help make this a better document:
- [Markdown table generator](https://www.tablesgenerator.com/markdown_tables) I used to make this table.