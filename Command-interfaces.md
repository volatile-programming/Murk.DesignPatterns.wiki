# Interfaces

To use the insterfaces is simple as... better read the code.

```C#
public class Command<T> : Murk.Command.ICommand<T>
{
  public void Execute(T parameter)
  {
    // do your thing...
  }
}
```