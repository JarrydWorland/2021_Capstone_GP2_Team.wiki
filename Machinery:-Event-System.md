Event management has been implemented using the singleton design pattern to reduce complexity and enforce one instance of the EventManager object, a central class where all events are registered, unregistered, and emitted. It has been designed in a way that allows for multiple events to be associated to a single event type. This way we can emit an event type and all associated events of that type will run.

Below is an example use-case of the event management system.
```csharp
private EventId<HealthChangedEventArgs> _eventId;
private float _value = 1.0f;

public float Value
{
    get => _value;
    set
    {
        float oldValue = _value;
        _value = value.Clamp(0.0f, 1.0f);

        EventManager.Emit(new HealthChangedEventArgs
        {
            GameObject = gameObject,
            OldValue = oldValue,
            NewValue = _value
        });

        if (oldValue == 0.0f) EventManager.Unregister(_eventId);
    }
}

private void Start()
{
    _eventId = EventManager.Register((HealthChangedEventArgs args) =>
        Debug.Log($"Old: {args.OldValue}, New: {args.NewValue}"));
}

private class HealthChangedEventArgs : EventArgs
{
    public GameObject GameObject;
    public float OldValue;
    public float NewValue;
}
```
