# Data Flow Analysis
New compiler transformations need to understand specific and new code properties related to how data might change through the code. Because of this, designing new data flow analyses is essential to identifying these new code properties. Data flow analysis follows a generic recipe of traversing the control flow graphs to collect information about what might happen at run time.

## DFA Abstraction
For each point in a program, a DFA combines information about all possible run time instances of the same program point.
**Data-flow Value** is the set of all possible program states that can be observed at a given program point.
** Data-flow Analysis** computes IN and OUT sets by computing the DFA-specific transfer functions.

## Transfer Functions
A transfer function, _f_, relates relates the data-flow values before and after and instruction, _i_.
* In a forward data-flow problem
  * OUT[_i_] = _f_( IN[_i_] )
* In a backward data-flow problem
  * IN[_i_] = _f_( OUT[_i_] )

The transfer function relies on information that reaches _i_ and transforms the information to propagate the result to the rest of the CFG.
* GEN[_i_] = data flow value added by _i_
* KILL[_i_] = data flow value removed because of _i_
GEN[_i_] and KILL[_i_] are DFA-specific and typically independent of the data and control flow.

## NOELLE's Data Flow Engine
Implementing a data flow analysis that scales well with the number of instructions takes time and effort. The typical optimizations are DFA-agnostic, therefore a general data-flow engine can be built once and used by many data-flow analyses.