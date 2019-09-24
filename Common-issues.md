## Fody weavers failing

```
  Bearded.TD: [] Fody: An unhandled exception occurred:
Exception:
Failed to execute weaver C:\Users\amulware\git\td\Weavers\bin\Debug\Weavers.dll
Type:
System.Exception
StackTrace:
   at InnerWeaver.ExecuteWeavers() in C:\projects\fody\FodyIsolated\InnerWeaver.cs:line 214
   at InnerWeaver.Execute() in C:\projects\fody\FodyIsolated\InnerWeaver.cs:line 110
Source:
FodyIsolated
TargetSite:
Void ExecuteWeavers()
Object reference not set to an instance of an object.
Type:
System.NullReferenceException
StackTrace:
   at Weavers.ReferenceFinder.GetMethodReference(TypeReference typeReference, Func`2 predicate) in C:\Users\amulware\git\td\src\Weavers\ReferenceFinder.cs:line 81
   at Weavers.ReferenceFinder.GetConstructorReference(TypeReference typeReference) in C:\Users\amulware\git\td\src\Weavers\ReferenceFinder.cs:line 58
   at Weavers.TechEffects.ImplementationWeaver.preProcessTypeDictionary() in C:\Users\amulware\git\td\src\Weavers\TechEffects\ImplementationWeaver.cs:line 67
   at Weavers.TechEffects.ImplementationWeaver.Execute() in C:\Users\amulware\git\td\src\Weavers\TechEffects\ImplementationWeaver.cs:line 50
   at Weavers.TechEffects.TechEffectWeaver.Execute() in C:\Users\amulware\git\td\src\Weavers\TechEffects\TechEffectWeaver.cs:line 11
   at InnerWeaver.ExecuteWeavers() in C:\projects\fody\FodyIsolated\InnerWeaver.cs:line 210
Source:
Weavers
TargetSite:
Mono.Cecil.MethodReference GetMethodReference(Mono.Cecil.TypeReference, System.Func`2[Mono.Cecil.MethodDefinition,System.Boolean])
```

This happens when the weavers can't find the system dictionary type. Fix by opening in Visual Studio. It may not compile in Visual Studio, but switching back to Rider seems to fix it.