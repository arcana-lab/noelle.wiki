_WARNING: Not yet integrated in master. See [PR169](https://github.com/arcana-lab/noelle/pull/169)._

# LDGs to DOT graphs

`noelle-ldg-dot` is a tool that, given the ID of a loop in a bitcode, creates its dependence graph and converts it into a DOT (.dot) graph.

The instruction that compose the graph are more [concise](https://github.com/fsossai/lepto-inst) of what LLVM would normally print. For example, most types are hidden, callee names are demangled, template info is omitted, ecc.
Control dependences are hidden by default.

## Example

Consider the following C++ program:

```c++
#include <iostream>

int main(int argc, char *argv[]) {
  const int N = atoi(argv[1]);

  for (int i = 0; i < N; i++) {
    std::cout << i << "\n";
  }
  return 0;
}
```
An SVG image can be generated as below:
```bash
clang++ program.cpp -c -emit-llvm -O1 -Xclang -disable-llvm-passes -fno-exceptions
noelle-norm program.bc -o program.bc
noelle-ldg-dot program.bc --ldg-dot-loop-id=0 # creates ldg_id_0.dot
dot -Tsvg ldg_id_0.dot -o ldg_id_0.svg # or -Tpng
```
At this point, `ldg_id_0.svg` can be displayed using a web browser.

![ldg_id_0.svg](https://github.com/user-attachments/assets/b3dbcf7e-d95a-42f4-ae4d-b7f9b67d133f)

Alternatively, we can generate a simplified graph with the following:
```bash
noelle-ldg-dot program.bc --ldg-dot-loop-id=0 --ldg-dot-collapse-edges --ldg-dot-only-lc-edges
```

![collapse](https://github.com/user-attachments/assets/32ccd94d-06ae-4a4e-98f3-3eed6a99e7b0)

## Legend

![legend1](https://github.com/user-attachments/assets/21610d61-baab-49f2-a283-c4cc3ec44715)

![legend2](https://github.com/user-attachments/assets/84a0c39b-6d90-4c98-bd5c-cac137d14bf8)


