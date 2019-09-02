# The start of our TDD
## Technical Design Document

### Universal Coding Conventions
- private member variables `_underscoreCamelCase`
- public member variables  if ( > 1 word) `camelCase` else `Capital` case.


### Inheriting and polymorphism specifics 
#### 1. Interactable.cs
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

Here's a [link to the generator](https://www.tablesgenerator.com/markdown_tables) I used to make this table.

### Making prefabs work
- [ ] How does the Time Camera work?
- [ ] Time Camera requisites
