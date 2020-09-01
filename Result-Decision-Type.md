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