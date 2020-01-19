# Base classes

All base classes implements `IDisposable` and has a protected property `IsDisposing` that can be use to not execute the command. Your can optionally override `void Dispose(bool isDisposing)` to dispose your command.

```C#
public class Command<T> : Murk.Command.BaseCommand<T>
{
  public override void Execute(T parameter)
  {
    if (IsDisposing)
      returnl;
    // do your thing...
  }
  
  public override void Dispose(bool isDisposing)
  {
    IsDisposing = isDisposing;
    if (IsDisposing)
    {
      // do your thing...
    }
  }
}
```