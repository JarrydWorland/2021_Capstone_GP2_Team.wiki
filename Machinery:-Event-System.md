Event management has been implemented using the singleton design pattern to
reduce complexity and enforce one instance of the EventManager object, a
central class where all events are registered, unregistered, and emitted. It
has been designed in a way that allows for multiple events to be associated to
a single event type. This way we can emit an event type and all associated
events of that type will run.

# Example Usage

defining an event type

```cs
class MyEventArgs : EventArgs
{
    // whatever data you want
    public int Foo;
    public float Bar;
}
```

listening for an event of your type

```cs
class Example : MonoBehaviour
{
    private void Start()
    {
        // using a method
        EventManager.Register<MyEventArgs>(OnMyEvent);

        // or using a lambda
        EventManager.Register((MyEventArgs args) => {
            print("Event Received by Lambda")
            print(args.Foo);
            print(args.Bar);
        });
    }

    private void OnMyEvent(MyEventArgs args)
    {
        print("Event Received!");
        print(args.Foo);
        print(args.Bar);
    }
}
```
emitting your event type
```cs
class Example : MonoBehaviour
{
    private void Example()
    {
        // Send an event with the given values. It will be received by anything
        // that is listening for events of the given type.
        EventManager.Emit(new MyEventArgs
        {
            Foo = 5,
            Bar = 7.2f
        });
    }
}
```

# Public API

## EventManager

A static class which provides access to the event system, the EventManager can be used to register handlers to listen for events of a given type, or to emit events of a given type so that registered handlers can receive it.

### Register

Registers a handler to receive events of type T

```cs
public static EventId<T> Register<T>(Action<T> handler) where T : EventArgs
```

Name          | Type                     | Description
------------- | ------------------------ | ---------------------------------------------
handler       | Action\<T\>              | A function that receives T and returns void
`return`      | EventId\<T\>             | An EventId that can be used to unregister the registered event


### UnRegister

UnRegisters an already registered handler so that it no longer receives events of type T

```cs
public static void Unregister<T>(EventId<T> eventId) where T : EventArgs
```

Name          | Type                     | Description
------------- | ------------------------ | ---------------------------------------------
eventId       | EventId\<T\>             | The EventId associated with the registered handler

### Emit

Emit an event of type T so that all registered handlers receive it.

```cs
public static void Emit<T>(T eventArgs) where T : EventArgs
```

Name          | Type                     | Description
------------- | ------------------------ | ---------------------------------------------
eventArgs     | T                        | The event data to be received by each 
