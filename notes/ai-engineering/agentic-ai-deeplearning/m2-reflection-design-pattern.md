# Reflection Design Pattern

[agentic_workflows_M2_learner.pdf](assets/agentic_workflows_M2_learner.pdf)

## Reflection to improve the output

Like how humans reflect on the output and make adjustment, introduce a same flow in LLMs. Example:

- Reflection to write a better email
- Reflection to improve code
Use diff model for reasoning & evaluating

#### Reflection with External Feedback

Reflection usually give a modest improvement if there is no new information, but if we provide external feedback maybe either in the form of the output of the code generated it can be much more powerful.

### Why not just directly generate? (Zero Shot)

Points to remember:

- Clearly indicate the reflection action
- Specify criteria to check

Try reasoning models for reflection model for better performance, it may help.