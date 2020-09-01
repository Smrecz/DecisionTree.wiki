# Node `IDecisionNode<T, TResult>`

**Node performs a test and branches out into different Decisions.**<br/>
<br/>
<br/>
Node instance is created by calling `.Build()` on `DecisionNodeBuilder<T, TResult>`.<br/>
<br/>
Minimal Node configuration consists of **Title**, **Condition** and **Paths**.<br/>
<br/>

### Title

**Title** is a string defining node name.<br/>
_Title should be unique in scope of decision tree._<br/>
<br/>
Defined by `AddTitle(string)`

### Condition

**Condition** is a test expression that will be called when calling `.Evaluate()`.<br/>
Result of condition call will determine taken Path.<br/>
<br/>
Defined by `AddCondition(Expression<Func<T, TResult>>)`

### Paths

**Paths** is a collection of _key, value_ pairs that describe logic flow controlled by condition evaluation.<br/>
When Path key matches evaluation result `.Evaluate()` is called on associated `IDecision<T>`.<br/>
<br/>
Defined by `AddPath(TResult, IDecision<T>)`<br/>
<br/>
**DefaultPath** is type of Path without key - it matches any Condition check result not defined in paths.<br/>
<br/>
Defined by `AddDefault(IDecision<T>)`<br/>


## Optional node configurations

### Action

**Action** is an expression that will be called before evaluating the node.<br/>
<br/>
Defined by `AddAction(Expression<Func<T, T>>)`<br/>

### Action Path

**Action Path** is a Path with additional action to take before evaluating associated `IDecision`.<br/>
<br/>
Defined by `AddPath(TResult, IDecision<T>, IActionPath<T>)`<br/>
<br/>

# Result `IDecisionResult<T>`

**Result is a leaf type and serves as a final Decision.**<br/>
<br/>
<br/>
Result instance is created by calling `.Build()` on `DecisionResultBuilder<T>`.<br/>
<br/>
Minimal Result configuration can be just a **Title**.<br/>
<br/>

### Title

**Title** is a string defining Result name.<br/>
_Title should be unique in scope of decision tree._<br/>
<br/>
Defined by `AddTitle(string)`

## Optional node configurations

### Action

**Action** is an expression that will be called on Result evaluation.<br/>
<br/>
Defined by `AddAction(Expression<Func<T, T>>)`<br/>
<br/>

# Action `IDecisionAction<T>`

**Action performes defined action before following the path.**<br/>
<br/>
<br/>
Action instance is created by calling `.Build()` on `DecisionActionBuilder<T>`.<br/>
<br/>
Minimal Node configuration consists of **Title**, **Action** and **Path**.<br/>
<br/>

### Title

**Title** is a string defining Action name.<br/>
_Title should be unique in scope of decision tree._<br/>
<br/>
Defined by `AddTitle(string)`<br/>

### Action

**Action** is an expression that will be called before evaluating path's Decision.<br/>
<br/>
Defined by `AddAction(Expression<Func<T, T>>)`<br/>

### Path

**Path** is a reference to another Decision and `.Evaluate()` will be called on that reference after taking the action.<br/>
<br/>
Defined by `AddPath(IDecision<T>)`<br/>
<br/>


