# Developers Blog

## <a name="20151006"></a>06.10.2015 - A version for testability

> Anything not testable is useless.
(From [Uncle Bob](http://butunclebob.com/ArticleS.UncleBob.AgilePeopleStillDontGetIt))

At the moment I prepare a bigger change that increases the testability of IrrIMGUI. This change will not introduce fancy new features, but it will increase the stability on long term view and make it easier for projects that uses this library to check the behaviour of it's own logic.  

However this will lead to a small interface break. It is not a big issue, but version 0.3 will not run out of the box. You need to adapt your project on two points:

**1.) Factory function for IMGUI handle**

You cannot create an IrrIMGUI handle by `new` anymore. Instead of this you need to call a factory function, that assembles and creates this handle for you. This is the same way like Irrlicht does it:

Instead of
```cpp
  // Create GUI object
  CIMGUIHandle * const pGUI = new CIMGUIHandle(pDevice, &EventReceiver);
```

You should write this in future:
```cpp
  // Create GUI object
  IIMGUIHandle * const pGUI = createIMGUI(pDevice, &EventReceiver);
```

**2.) Drop it, do not delete it!**

You should not delete the IMGUI handle object anymore, but you can tell the object to delete itself:

Instead of
```cpp
  delete(pGUI);
```

You should write this in future:
```cpp
  pGUI->drop();
```

I guess for every experienced Irrlicht developer both will look quite familiar, right?

There are two reasons for the first change that affects the creation of the IMGUI handle object: Having an interface of the IMGUI handle will enable the users to enhance or adapt the functionalities of the handle by inherit from this interface. For example you can create your own handle, that is a wrapper around the original handle. Maybe for spying its actions. Or you can create a mock for your unit tests.

Actually the next version of IrrIMGUI will also deliver a full mock of the IMGUI handle for the CppUTest framework, so in your unit tests, you can create a object of this mock to check the calls to the handle.

There is also a good reason for the second interface change that affects the deletion of the IMGUI handle object. The next version will contain a counted reference class like Irrlicht uses it. Thus you can `grab` the IMGUI handle object if another object uses it and later `drop` it, when this object does not need it anymore. When you call `drop` more times than `grab` the object will destroy itself. 

This is an efficient way to prevent a too early destruction of the IMGUI handle object when different other objects still uses the reference to it. 
By the way: The IMGUI handle object will now do the same with the Irrlicht device object. Thus in version 0.3 you don't need to take care about the order of object deletion anymore. 