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