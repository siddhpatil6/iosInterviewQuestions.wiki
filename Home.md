Welcome to the iosInterviewQuestions wiki!

# App Delegate life Cycle Methods

* application: willFinishLaunchingWithOptions:— <br>
This method is your app’s first chance to execute code at launch time.<br>

* application:didFinishLaunchingWithOptions:—<br>
This method allows you to perform any final initialization before your app is displayed to the user.<br>

* applicationDidBecomeActive:—<br>
 Lets your app know that it is about to become the foreground app. Use this method for any last minute preparation.<br>

* applicationWillResignActive:—<br>
Lets you know that your app is transitioning away from being the foreground app. Use this method to put your app into a quiescent state.<br>

* applicationDidEnterBackground:—<br>
 Lets you know that your app is now running in the background and may be suspended at any time.<br>

* applicationWillEnterForeground:—<br>
 Lets you know that your app is moving out of the background and back into the foreground, but that it is not yet active.<br>

* applicationWillTerminate:—<br>
* Lets you know that your app is being terminated. This method is not called if your app is suspended.<br>


# What is @synthesize in Objective-C ? 
synthesize generates getter and setter methods for your property.

# What is @dynamic in Objective-C ? 
* We use dynamic for subclasses of NSManagedObject. @dynamic tells the compiler that getter and setters are implemented somewhere else.

# Why do we use synchronized ? 
* synchronized guarantees that only one thread can be executing that code in the block at any given time.

# What is the difference strong, weaks, read only and copy ?

* strong, weak, assign property attributes define how memory for that property will be managed.

* Strong means that the reference count will be increased and
* the reference to it will be maintained through the life of the object

* Weak, means that we are pointing to an object but not increasing its reference count. It’s often used when creating a parent child relationship. The parent has a strong reference to the child but the child only has a weak reference to the parent.

* Read only, we can set the property initially but then it can’t be changed.

* Copy, means that we’re copying the value of the object when it’s created. Also prevents its value from changing.

for more details check this out

# What is Dynamic Dispatch ? 
* Dynamic Dispatch is the process of sele
* ting which implementation of a polymorphic operation that’s a method or a function to call at run time. This means, that when we wanna invoke our methods like object method. but Swift does not default to dynamic dispatch

# What’s Code Coverage ? 
* Code coverage is a metric that helps us to measure the value of our unit tests.

# What’s Completion Handler ? 
* Completion handlers are super convenient when our app is making an API call, and we need to do something when that task is done, like updating the UI to show the data from the API call. We’ll see completion handlers in Apple’s APIs like dataTaskWithRequest and they can be pretty handy in your own code.

* The completion handler takes a chunk of code with 3 arguments:(NSData?, NSURLResponse?, NSError?) that returns nothing: Void. It’s a closure.

* The completion handlers have to marked @escaping since they are executed some point after the enclosing function has been executed.

