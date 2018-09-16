# BNF Grammars  
  
***  
### Grammar for let  
const := 'let' Name [: type] = Value[, Name [:type [? type]] = Value]*  
Name := FirstLetter [Letter]*  
FirstLetter := [a-z] | [A-Z] | {_, and some weird symbols from official [article](https://docs.swift.org/swift-book/ReferenceManual/LexicalStructure.html)}  
Letter := {FirstLetter}+ {Digit}*  
Digit := [0-9]  

### Transducer for let
