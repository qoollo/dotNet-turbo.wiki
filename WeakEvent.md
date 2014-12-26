Qoollo WeakEvent 
==========

Incorrect usage of .NET events are often lead to memory leaks. You should always remove subscription when you destroy listener. But in some cases there's no any good point to do so. For that cases you could use our **MulticastWeakDelegate**. It stores a weak reference to listener which not stop the GC from collection the listener object. 


Usage sample:
```C#
public class SampleClass
{
    // create our weak delegate for Start notifications
    private MulticastWeakDelegate<EventHandler> _onStart = new MulticastWeakDelegate<EventHandler>();

    // Wrap our weak delegate with standard event
    public event EventHandler OnStart
    {
        add { _onStart.Add(value); }
        remove { _onStart.Remove(value); }
    }

    public void Start()
    {
        // Get delegate to notify all alive listeners
        var deleg = _onStart.GetDelegate();
        if (deleg != null)
            deleg(this, EventArgs.Empty);
    }
}
```