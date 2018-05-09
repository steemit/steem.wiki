### Indentation
Use spaces, not tabs for indentation. The indent size is 3 spaces.

## Suggestions

- Pass by **const** reference, not pointer, whenever possible. If you need to operate on non-const object, better use pointer than reference to avoid confusion during evaluating variable assignment i.e.:<br/>
`
 account_object& oneAccount = _db.get<account_object>(name1)
 account_object& secondAccount = _db.get<account_object>(name2);
 /// Consider you need to replace variables for some reason (just replace reference values, not objects itself)
 secondAccount = oneAccount; /// Here **object contents** is rewritten, not just references
`
- inout/output function arguments declare as pointers, i.e.:<br/>
`
void doSomething(const std::string& input, std::string* output);
/// At caller side is visible difference that 2nd argument can be modified inside function:
std::string out;
doSomething("ABC", &out); 
`
- Prefer code sharing and avoid code copies
- use `private/protected` members to limit access to class contents and simplify its maintenance