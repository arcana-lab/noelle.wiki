_WARNING: Not yet integrated in master. Available in branch [pragma](https://github.com/arcana-lab/noelle/tree/pragma)._

Noelle provides a set of special functions to mark and delimit code regions, just as you would do with `#pragma`s attached to a compound statement in C/C++.

## Marking source code (C++)

```c++
#include <iostream>
#include "arcana/noelle/core/Pragma.h"

int main(int argc, char **argv) {
  int N = 3;
  auto p = noelle_pragma_begin("john.doe", "abc", &N, 5);
  for (int i = 0; i < N; i++) {
    auto p2 = noelle_pragma_begin("john.doe.nested");
    std::cout << i << "\n";
    noelle_pragma_end(p2);
  }
  noelle_pragma_end(p);
  return 0;
}
```

## Marking source code (C)

```c++
#include <stdio.h>
#include "arcana/noelle/core/Pragma.h"

int main(int argc, char **argv) {
  int N = 3;
  pragma_t p = noelle_pragma_begin("john.doe");
  noelle_pragma_arg_str(p, "abc");
  noelle_pragma_arg_ptr(p, &N);
  noelle_pragma_arg_int(p, 5);
  for (int i = 0; i < N; i++) {
    pragma_t p2 = noelle_pragma_begin("john.doe.nested");
    printf("%d\n", i);
    noelle_pragma_end(p2);
  }
  noelle_pragma_end(p);
  return 0;
}

```
## In a pipeline

We don't want any transformation to interfere with pragma functions.
This is likely to happen unless LLVM is oblivious to their definitions.

```bash
gclang++ \
  -c \  # we must produce an object file
        # because pragmas will be undefined
  -I $(shell noelle-config --include) \  # for Pragma.h
  -O1 \
  -Xclang \
  -disable-llvm-passes \
  -DNOELLE_PRAGMA_BODY_DISABLE \ # pragma functions will be
                                 # declared but not defined
  -o program.o \
  program.cpp
get-bc -o program.bc program.o
noelle-norm program.bc -o program_norm.bc # normalize the code (including mem2reg, which promotes pragma_ts)
noelle-pragma program_norm.bc  # prints all noelle pragmas found

# Trasformations on `program.bc`
# ...

noelle-load -PragmaEraser program.bc -o program.bc

```
The bitcode can now be compiled to a binary.

## Profiling

Suppose we want to perform a profile-guided optimization of a program with Noelle pragmas. In order to create an executable binary _and_ preserve all pragmas, we can tell the compiler to link against the `libpragma.so` shared library.

```bash
clang++ \
  -I $(shell noelle-config --include) \  # for Pragma.h
  -DNOELLE_PRAGMA_BODY_DISABLE \ # pragma functions will be
                                 # declared but not defined
  -L$(noelle-config --prefix)/lib \ # search for shared libraries
                                    # in this directory
  -Wl,-rpath=$(noelle-config --prefix)/lib \ # hardcode the path
                                             # of the directory in the
                                             # binary
  -lpragma \ # contains the valid pragma calls (libpragma.so)
  program.cpp
```
The parameter `-Wl,-rpath=...` might not be needed. To check if the binary will find its dependences at runtime, check whether `libpragma.so` is mapped to a valid file using `ldd a.out`.

## Example pass 1

```c++
#include "arcana/noelle/core/PragmaAnalysis.hpp"

bool TerminatorPass::runOnModule(Module &M) {
  auto &noelle = getAnalysis<NoellePass>().getNoelle();
  arcana::noelle::PragmaAnalysis PA;
  noelle.addAnalysis(&PA); // We don't want our pragma functions to
                           // interfere with dependence analyses.
                           // To achieve transparency, instruct the analysis
                           // engine on how to ignore any apparent dependence.

  // Let's go!
  //
  //     begin delimiter     directive    arg0   arg1  arg2
  //           |                 |         |      |     |
  //   noelle_pragma_begin ( "john.doe", "abc",  &N,    5 );
  // 
  // Suppose we want to redefine N to be 5 at the point where
  // the pragma is located.

  auto &F = *M.getFunction("main");

  // Match all directives starting with john.doe
  // john.doe.nested will be part of the forest
  arcana::noelle::PragmaForest PF(F, "john.doe");
                                  
  if (PF.isEmpty()) {
    return; // no pragma found
  }

  IRBuilder<> Builder(M.getContext());
  PF.print(errs());
  PF.visitPreOrder([&](PragmaTree *T, auto /*level*/) {
    auto Args = T->getArguments();
    StringRef str;
    bool arg0isString = PragmaTree::getStringFromArg(Args[0], str);
    if (arg0isString  && str == "abc") {
      int newIntValue;
      bool arg2isInt = PragmaTree::getIntFromArg(Args[2], newIntValue);
      assert(arg2isInt);
      errs() << "Setting variable to " << newIntValue << "\n";
  
      Builder.SetInsertPoint(T->getBeginDelimiter());
      Builder.CreateStore(/*Val=*/Args[2], /*Ptr=*/Args[1]);
    }
    return false;
  });
}
```

## Example pass 2

Let's tag a loop tree with a number.
```c++
void foo() {
  auto p = noelle_pragma_begin("loop.tag", 1);
  for (;;) { }
  noelle_pragma_end(p);
}
```
Compiler code:
```c++
auto LS = someLoopStructure();
arcana::noelle::PragmaForest PF(F, "loop.tag");
auto T = PF.findInnermostPragmaFor(LS->getHeader());
if (T == nullptr) {
  // The loop is not contained in any pragma
} else {
  auto FirstArg = T->getArguments()[0];
  int tag;
  assert(PragmaTree::getIntFromArg(FirstArg, tag));
  errs() << tag << "\n";
}
```