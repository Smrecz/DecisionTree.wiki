### # `ConvertToDotGraph`

Defined decision tree can be converted to a DOT graph definition using **ConvertToDotGraph** method.

Graph nodes will be generated from DecisionNode conditions or DecisionResults.

Labels on arrows will be generated form DecisionNode paths.

> ### # `GraphOptions`<br>
> `IsHorizontal `- Will generate graph definition with horizontal layout attribute.<br>
> `UseUniquePaths `- Will generate graph definition where each node visit has unique Id and separate block.