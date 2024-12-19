Welcome to the whenz-lang wiki!

Putting some preliminary language documentation here.

```
// You can now launch a module and pass literals
// its currently not possible to pass results of 
// expressions yet.
when event app_starts do once
   launch module SomeModuleDirectory with
      @literalInSomeModule = Print this inside SomeModuleDirectory
   end
```