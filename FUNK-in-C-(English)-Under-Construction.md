# What is FUNK

FUNK is a lightweight stackless coroutine simulation in C.

FUNK requires GCC extension - "Labels as Values" - to implement the continuation inside a C function.

FUNK uses heap memory to preserve the persistent states of coroutine.

FUNK has only a few C Macro definitions and one struct definition. There are no more than 100 lines of code. It's easy to understand, to play with, and to modify.

FUNK aims to allow developers to write a stateful function as quickly as possible, and the code looks as simple and natural as possible.

# Coroutine

A coroutine is a stateful function. It takes the form of a normal function. But the caller can call the function many times. The callee returns two states: Yield or Exit. If the callee returns Yield, it 'pauses' its work and returns the control of processor to the caller. The caller should call again some times later until the callee finishes the job (returning Exit). But it can also do something else before doing so, for example, calling another coroutine (multitasking) or polling some state (checking event). It's a different control-flow mechanism from while-loop state machine or hierarchical event dispatching.

Let's change the viewpoint to inside a coroutine. Of course any stateful thing could be represented by a state machine processing external events. Anything triggers the internal state change could be viewed as an event, including invoking a method call on an object (OO). The object can explicitly represent the state by dedicated variables, that is, the state machine pattern. There's nothing wrong to represent the state explicitly, but the two levels of switch statement in code pattern, either switch state first, event second, or vice versa, is awkward, unnatural, and hard to maintain.

Supposing we are writing code to communicate with a modem. We send AT command, wait for response, parse the results and decide what to do next accordingly. Every time a command is sent, we move to a new state, after the response, we branch to another state. If the states are a linear sequence, there's not much trouble writing the code in state machine pattern or event driven pattern. But when there are many branches, ifs and thens, such code pattern quickly falls into a chaos. Very hard to read and change.

This is why many programmers refer to coroutine as the most natural way to program. The states is **implicitly** coded inside the control flow, and the code is much easier to understand, to modify and to maintain.

# Implementation

It's not hard to modeling a coroutine in OO language. It basically needs 4 things: a struct or a class represents the persistent states for subsequent call, a constructor, a destructor, and a run method, the last two are probably 'virtual' method.

But even you use OO language, you must hand-coded the above 4 language constructs. In most cases they are all necessary. It's a burden for programmers.

FUNK packs all 4 things into one C function constructs. It combines construct, destructor, and run logic into one function. It also embeds a struct definition inside the function construct. With the help of macro definitions. Developers just write one `if` block for constructor error processing logic, one `if` block for destructor logic, and all other codes are for run logic, which is unavoidable.

FUNK provides two function-like macros, YIELD and EXIT, to be used inside a coroutine. The former implements the most important logic for coroutine: continuation.

You can call another coroutine inside one coroutine. FUNK provides a CALL_FUNK macro to do this. You can also cancel (KILL) a running (YIELD) coroutine. And if the code is properly written, this coroutine will KILL it's own sub-coroutines if any. 

This feature is extremely useful and practical when a high level state machine observes a state change or receives a message, and decides to destroy all sub-state machine and do the state transition. Without this facility, the higher layer must wait for current job returns to proceed, which is impossible in many situations.

FUNK packs so many features and functionalities in just 7 easy-to-use macro definitions and 1 struct definitions, in less than 100 lines of code.

Look at the first code sample:

```C
Continuation * sum(Continuation * co,
    int a, int b, int c, int * ret)
{
  VAR_BEGIN
    int sum;
    Continuation* sub;
  VAR_END

  if (!this || a < 0 || b < 0 || c < 0)
  { *ret = -1; EXIT(); }
  if (KILL_SIGNALLED()) {
    KILL_FUNC(this->sub, add, 0, 0, 0);
    EXIT();
  }

  while (CALL_FUNK(this->sub, add, a, b, &this->sum))
    YIELD();

  if (this->sum == -1) // mem fail
  {
    *ret = -1;
    EXIT();
  }

  while (CALL_FUNK(this->sub, add, this->sum, c, ret))
    YIELD();

  EXIT();
}
```








