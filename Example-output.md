## Input example  
```
struct Stack<Element> {  
    var items = [Element]()  
    mutating func push(_ item: Element) {  
        items.append(item)  
    }  
    mutating func pop() -> Element {  
        return items.removeLast()  
    }  
}  
```
***


## Output example  
```
D_STRUCT
{'identifier': 'Stack'}
O_LESS
{'identifier': 'Element'}
O_BIGGER
DEL_LCP
D_VAR
{'identifier': 'items'}
DEL_EQUAL
DEL_LSP
{'identifier': 'Element'}
DEL_RSP
DEL_LP
DEL_RP
C_MUTATING
D_DEFINE_FUNCTION
{'identifier': 'push'}
DEL_LP
{'identifier': '_'}
{'identifier': 'item'}
DEL_COLON
{'identifier': 'Element'}
DEL_RP
DEL_LCP
{'identifier': 'items'}
DEL_DOT
{'identifier': 'append'}
DEL_LP
{'identifier': 'item'}
DEL_RP
DEL_RCP
C_MUTATING
D_DEFINE_FUNCTION
{'identifier': 'pop'}
DEL_LP
DEL_RP
DEL_ARROW
{'identifier': 'Element'}
DEL_LCP
S_RETURN
{'identifier': 'items'}
DEL_DOT
{'identifier': 'removeLast'}
DEL_LP
DEL_RP
DEL_RCP
DEL_RCP
```