Welcome to the iosInterviewQuestions wiki!
# How to integrate PayPal?
https://www.simplifiedcoding.net/android-paypal-integration-tutorial/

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

# what is dataSource?

# what is notificationCenter?

#What is delegate?

# what is block?

# What is NSOperation?

# Type of NSOperation?

# what is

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

# Why is design pattern very important? 
Design patterns are reusable solutions to common problems in software design. They’re templates designed to help you write code that’s easy to understand and reuse. Most common Cocoa design patterns:

Creational: Singleton.
Structural: Decorator, Adapter, Facade.
Behavioral: Observer, and, Memento

# What is Singleton Pattern ? 
The Singleton design pattern ensures that only one instance exists for a given class and that there’s a global access point to that instance. It usually uses lazy loading to create the single instance when it’s needed the first time.

# What is Facade Design Pattern? 
The Facade design pattern provides a single interface to a complex subsystem. Instead of exposing the user to a set of classes and their APIs, you only expose one simple unified API.

# What is Decorator Design Pattern ? 
The Decorator pattern dynamically adds behaviors and responsibilities to an object without modifying its code. It’s an alternative to subclassing where you modify a class’s behavior by wrapping it with another object.

In Objective-C there are two very common implementations of this pattern: Category and Delegation. In Swift there are also two very common implementations of this pattern: Extensions and Delegation.

# What is Adapter Pattern ? 
An Adapter allows classes with incompatible interfaces to work together. It wraps itself around an object and exposes a standard interface to interact with that object.

# What is Observer Pattern ? 
In the Observer pattern, one object notifies other objects of any state changes.

Cocoa implements the observer pattern in two ways: Notifications and Key-Value Observing (KVO).

# What is Memento Pattern ? 
In Memento Pattern saves your stuff somewhere. Later on, this externalized state can be restored without violating encapsulation; that is, private data remains private. One of Apple’s specialized implementations of the Memento pattern is Archiving other hand iOS uses the Memento pattern as part of State Restoration.

# Explain MVC

* Models —
 responsible for the domain data or a data access layer which manipulates the data, think of ‘Person’ or ‘PersonDataProvider’ classes.

* Views —
 responsible for the presentation layer (GUI), for iOS environment think of everything starting with ‘UI’ prefix.

* Controller/Presenter/ViewModel — 
the glue or the mediator between the Model and the View, in general responsible for altering the Model by reacting to the user’s actions performed on the View and updating the View with changes from the Model.

