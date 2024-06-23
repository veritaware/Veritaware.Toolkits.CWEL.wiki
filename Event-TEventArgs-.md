# Event Class
```C++
template<std::derived_from<EventArgs> TEventArgs>
class Event : public Object
```
Inheritance: Object → Event

## Definition

> Namespace: [vwr](https://github.com/veritaware/Veritaware.Toolkits.CWEL/wiki/vwr-namespace)  
> Header: [Event.hpp](https://github.com/veritaware/Veritaware.Toolkits.CWEL/blob/develop/include/Event.hpp)

Provides a class to notify other classes whenever something of interest occurs.
Calls back a delegate method when the event is raised.


## `delegate` function type

Represents the method that handles an event.
```C++
void EventHandler(Object* sender, TEventArgs* e);
```

