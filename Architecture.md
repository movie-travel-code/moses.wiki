# Architecture
The architecture is as shown below. The parser is the core of the entire translation process. Since the `parser` implemented as [recursive descent parser][1], the `parser` calling `scanner` to get the next token to decide calling which `parse*()` method. We use the syntax directed translation(SDT) for the compiler frontend, that's means we will do the semantic analysis on-the-fly. After the parsing and semantic analysis, we will get a complete AST. And we will visit the AST to generate the IR. 
![parser](image/moses-Architecture.png)

*Note: The whole infrasture of moses is borrowed from llvm2.6.*

## Parser
I first define the moses grammar, yup, the grammar is borrowed from swift. After that, I translate the grammar to the LL(1) form through [hackingoff][2], a cool tool about compiler frontend. You can read the `doc/Front-end/moses0.1-grammar.md` and `doc/Front-end/Generate First Set, Follow Set, and Predict Set from Grammar.pdf` for the details.

After I got the first set, follow set and predict set, I write the code to parse the sources according to the predict set. My parser frame is borrowed from from clang2.6, a typical recursive decsent parser.

Temporarily I didn't implement ast-dump method. If the moses get more and more complicated, ast-dump is the most important approach to debug and figure out what happend when we compile the sources.

## AST
## AST visitor
We do not yet have the right way to traverse the AST, but we will have it anyway. We only have the method `Accept()` in each AST node type, like below:

```C++
class ContinueStatement final : public StatementAST {
public:
  virtual IRValue Accept(Visitor<IRValue> *v) const { return v->visit(this);}
};
````

Yea, as you can see, the `Accept()` just return `IRValue` for now, that because we just have one consumer, IR builder, need to visit AST. In the future, the `Accept()` method need to change, like using `Optional<>`, to support the variety of requirements for traversing the AST.

## IR Builder
As you can see, the IR design is borrowed from llvm-ir, but the IR builder is implemented by the book 《[Engineering a compiler][3]》, this book helped me a lot about how to optimize the data flow analysis.

The main class of IR builder is `ModuleBuilder`, it implement a serial of `visit*()` methods. And each `visit*()` has a `Emit*()` method to generate the IR.

The main task of the IR builder is translate the AST into the IR, and organize the relationship between the `Function`, `BasicBlock` and `Instruction`. We have no the symbol concept in the IR, on the contrary, we have symbol for parsing, and we have `Instruction` member in symbol, like code below, in `VariableSymbol`, we have related `IR::AllocaInstPtr`.

```C++
class VariableSymbol final : public Symbol {
  bool IsInitial;
  VarDeclPtr VD;
  IR::AllocaInstPtr allocaInst;

public:
  // ...
};
```

### SSA
The in-memory as shown below:
![in-memory](image/InMemoryIRAndTexturalIR.png)
#### Compute the dominate tree

## ExecutionEngine
The execution engine is borrowed from llvm2.6.
# Algorithm

[1]: https://en.wikipedia.org/wiki/Recursive_descent_parser
[2]: http://hackingoff.com/
[3]: https://www.amazon.com/Engineering-Compiler-Keith-Cooper/dp/012088478X