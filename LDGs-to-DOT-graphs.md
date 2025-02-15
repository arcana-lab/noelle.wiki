_WARNING: Not yet integrated in master. See [PR169](https://github.com/arcana-lab/noelle/pull/169)._

# LDGs to DOT graphs

`noelle-ldg-dot` is a tool that, given the ID of a loop in a bitcode, creates its dependence graph and converts it into a DOT (.dot) graph.

The instruction that compose the graph are more [concise](https://github.com/fsossai/lepto-inst) of what LLVM would normally print. For example, most types are hidden, callee names are demangled, template info is omitted, ecc.
Control dependences are hidden by default.

## Legend

![legend1](https://github.com/user-attachments/assets/21610d61-baab-49f2-a283-c4cc3ec44715)

![legend2](https://github.com/user-attachments/assets/84a0c39b-6d90-4c98-bd5c-cac137d14bf8)


