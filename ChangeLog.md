##Change Log:

### Dynamitey 1.0.2.0
  * Tupler class optimized (2-5x faster than FSharp.Reflection)
  * .NET 4.0 support back!!
  * added Win Phone 8 Target
  * Invocation optimizations
  * API Docs
  * Assembly parameter added to LateType constructor for convenience.

### Dynamitey 0.8.0.5

  * Tupler class to dynamically manipulate tuples
  * `<<` can left pipe into curried functions
  * PCL compatible
  * DynamicObjects.BaseObject has IServiceProvider for ImpromptuInterface integration
  * Removed Obsolete methods

## ImpromptuInterface History:

### Core 6.1.4 / MVVM 4.0.11 / FSharp 1.2.11 
  * _Core_:  Fix for null comparison bug in `ActLike` proxy
  * _Core_:  Better proxy handling of generics
  * _Core_:  Extension Method to Instance Method Proxy
  * _Core_:  `UseNamedArgument` can be applied at interface level -Thanks @fearthecowboy!
### Core 6.0.6 / MVVM 4.0.6-beta / FSharp 1.2.6 
  * _Core_:  Strong Named (but not secret in Repository)
  * _Core_: Recursive Interfaces when using `ActLIke`
  * _Core_: `FluentRegex`
  * _Core_: `Impromtu.CoerceConvert(object target, Type type)` - This uses every dynamic conversion api avaialbe
  * _Core_: Fixed `ImpromptuDictionary` coercion bug with `Enums`
  * _Core_: Add Int and String indexer support to `InvokeGetChain` & `InvokeSetChain`
  * _Core_: Added Support for `Silverlight5`
  * _Core_: Added `Impromptu.InvokeBinaryOperator` and `Impromptu.InvokeUnaryOpartor`
  * _MVVM_: Strong Named (but not secret in Repository)
  * _MVVM_: Added support for dynamic property binding syntax in Silverlight 5
  * _MVVM_: Added 3rd party IoC support from combining with `NoMVVM`
  * _MVVM_: Updated configuring property dependencies to use Setup fluent property
  * _FSharp_: Strong Named (but not secret in Repository)

### Core 5.6.7 
  * Simplified Dynamic `ActLike` Syntax
  * Fixed bug involving subsequent named argument invoke calls forgeting argument names
### Core 5.6.6
  * Improved Com interop
### Core 5.6.4
  * Fixed recursive bug with type coercion of !ImpromptuDictionary & !ImpromptuGet
### FSharp 1.1.0
  * `>?>` operator for dynamically calling implicit operator
  * `>>?>>` operator for dynamically calling explicit operator
  * `dynAddAssign(obj)?Event<-EventHandler` operator for dynamically adding events
  * `dynSubtractAssign(obj)?Event<-EventHandler` operator for dynamically removing events
  * `dynArg(objArg)?Name` syntax for pairing argument names when dynamically invoking

### Core 5.6.2 / MVVM 3.6.2 / FSharp 1.0.2
  * _Core_: can cast type to `StaticContext` to late bind static methods
  * _Core_: interface proxy hides implementation methods with separate interface
  * _Core_: fixed large number of arguments bug (>15)
  * _Core_: `Build<>.NewList` is now property rather than method so that it can be stored and used from a variable
  * _Core_: Curry Cast no longer has artificial argument limit
  * _Core_: added `ImpromptuLazy<>` dynamic wrapper around `Lazy<>`
  * _Core_: added `ImpromptuLateLibraryType` dynamic lookup type at runtime can dynamically call static methods and constructor.
  * _FSharp_: Dynamic operator implementation
  * _FSharp_: `!?` prefix operator allows direct invoke of delegates/objects dynamically

### Core 5.5.8
  * Small curry bugs with currying instance and static methods.
  * Mono runtime & compiler fixes for currying.
### Core 5.5.6 / MVVM 3.5.6
  * _Core_: [UsageCurry Function & Method Currying/Partial Apply] with Impromptu.Curry
  * _Core_: Impromptu.Invoke(!CallSite,...) is now Impromptu.!InvokeCallSite(!CallSite,..) old name marked as obsolete.
  * _Core_: Impromptu.Invoke(target,...) allows for dynamic invocation of delegates and dynamic objects.
  * _Core_: !InvokeGetChained, !InvokeSetChained - Allows calling via property chain.
  * _Core_: !InvokeSetAll - Allows calling several properties in one method.
  * _Core_: Impromptu.!GetMemberNames() gets dynamic members and public properties.
  * _Core_: Interface result coercion of !ImpromptuGet & !ImpromptuDictionary fall back to !TypeConverter if need be (including builtin silverlight converters). 
  * _Core_: Proxy indexers now work with VB.NET
  * _Core_: Fixed issues with possible interface collisions.
  * _Core_: !PropertyNotifyChanged more efficient 
  * _Core_: !ImpromptuFactory can now create via method call with constructor args.
  * _MVVM_: new experimental window factory
### Core 5.1.1 / MVVM 3.1.1
  * _Core_: Fixed bug that wouldn't allow context parameter for really late binding to be just a plain Type object
  * _Core_: Improved proxy generation to include attributes used by  dynamic invocation to resolve overloads
  * _MVVM_: Added a Property-!ToString proxy object
### Core 5.0.4 / MVVM 3.0.4
  * _Core_: Fixed invocation issue with delegates that have out parameters in `ImpromptuDictionary`
  * _Core_: Fixed Issue with `InvokeConstructor` on Mono
  * _Core_: Improved Invoke methods performance by a factor of 2.
  * _Core_: Added a convenience factory method for `CacheableInvocation` the uses `CallInfo`
  * _Core_: Added equals/hashcode methods to `CacheableInvocation`
### Core 5.0.3 / MVVM 3.0.3
  * _Core_: Added missing event support for `ActLike`
  * _Core_: Added `Impromptu.InvokeIsEvent`, `Impromptu.InvokeAddAssign` and `InvokeSubtractAssign`
  * _Core_: Added `ImpromptuPropertyDescriptor` for Dynamic `PropertyDescriptor` and `ImpromptuList` implements`ITypedList`
  * _Core_: `ImpromptuForwarder` supports forwarding events.
  * _Core_: class Invocation breaking change `InvokeWithArgs` ->Invoke, and Invoke->`InvokeWithStoredArgs`
  * _Core_: Added `CacheableInvocation` with more signature information added in the creation of this invocation performance gains up to 25x faster on invoke.
  * _MVVM_: Added `ViewModel` Event Binding Syntax
  * _MVVM_: Added `ViewModel` specific `PropertyChange` subscription Syntax
  * _MVVM_: `ImpromptuBindingList` supports `DataGrid` `AutoColumns`
  * _All_: Added Public [http://www.symbolsource.org/Public/Home/VisualStudio symbol/source server debugging support]
### Core 4.0.7 / MVVM 2.0.7###
  * _Core_: `ActLike` Proxies and most dynamic classes now serializable.
  * _Core_: Added `ImpromptuForwarder` base class
  * _Core_: Added `ImpromptuRecorder` dynamic class
  * _Core_: Added  [UsageReallyLateBinding#dynamic_InvokeConvert(object_target,_Type_type,_bool_explict_#fa Impromptu.InvokeConvert] static method
  * _Core_: Added [UsageReallyLateBinding#dynamic_InvokeConstuctor(Type_type%2C_params_object%5B%5D_args) Impromptu.InvokeConstuctor] static method
  * _Core_: Added [UsageReallyLateBinding#dynamic_InvokeGetIndex(object_target%2C_params_object%5B%5D_indexes) Impromptu.Get\SetIndex] static method
  * _Core_: Suports [UsageReallyLateBinding#Advanced Syntax] for really late binding static methods (`InvokeStaticContext`), generic parameters(`InvokeMemberName`), and permissions context (`InvokeContext`),.
  * _Core_: Deprecated Call... static methods use `InvokeContext` syntax instead
  * _Core_: Fixed bug with proxying arrays
  * _mvvm_: Can put compile time [UsageMVVM#Option_B:_Static_Contract contract] on dynamic properties (gain intellisense) with `ImpromptuViewModel`
  * _mvvm_: Dependancies property on `ImpromptuViewModel` that allows linking properties on dependent properties. 
  * _mvvm_: `ImpromptuToString<TTarget>` proxy class allows replacing of `ToString` method so that you can bind model objects to view items.

### Core 3.1 / MVVM 1.09 ###
  * _Core:_ Added prototype object initialization syntax based on [http://weblogs.asp.net/bleroy/archive/2010/08/18/clay-malleable-c-dynamic-objects-part-2.aspx Clay]. `dynamic New # Impromptu.Builder();` 99% Compatible with Clay initialization syntax but resulting prototype object is `ImpromptuDictionary` which is *100x faster* than Clay.
  * _Core:_ `dynamic New # Impromptu.Builder<T>();` gives basic initialization syntax to work on any object, including `ExpandoObject` which is less compatible with Clay syntax but *500x faster* than Clay, or even clay objects themselves which can be [http://code.google.com/p/impromptu-interface/source/browse/UnitTestImpromptuInterface/ClayTest.cs#70 100% compatible] 
  * _Core:_ Better Support for Xaml Binding for `ImpromptuDictionary`
  * _Core:_ Added `InvokeArg` syntax for extreme late binding support with named arguments.
  * _Core:_ Added `[UseNamedArgument]` attribute that can be used on Methods or Method Arguments on an Interface to tell the proxy use the argument name in the binding.
  * _MVVM:_ `ImpromptuViewModel` Dynamically does work necessary for binding properties and commands that normally requires lots of boilerplate.
  * _MVVM:_ `ImpromptuRelayCommand` extreme late binding relay command.

### 3.0 ###
  * Silverlight passes all unit tests
  * `ImpromptuDictionary` will also act like a dynamic proxy for any `IDictionary<string,object>` including nested `IDictionary<string,object>`
  * Added `ImpromptuGet` dynamic proxy that only exposes getters including Funcs as methods (works with anonymous objects).
  * Added `Impromptu.FastDynamicInvoke(this Delegate del, params object[] args)` runs about 20x faster than `Delegate.DynamicInvoke(params object[] arg)`
  * All `Impromtu.Invoke` functions leveraging the DLR run faster than reflection in Microsoft.net & Silverlight
  * Added readable convenience syntax for inline lambdas `Return<T>.Arguments<T1,..>((T1,..)#> code)` and `ReturnVoid.Arguments<T1,..>((T1,..)#> code)`

### 2.x ###
Added functions to extremely late binding calls.
  * ```var result # Impromptu.InvokeMember(target, "name", arg1,...);```
  * ```Impromptu.InvokeMemberAction(target, "name",  arg1,...);```
  * ```var result # Impromptu.InvokeGet(target, "name");```
  * ```Impromptu.InvokeSet(target, "name", value);```
These calls can be used on static or dynamic objects.

### 1.x ###
  * Basic Functionality of `ActLike<Interface>()`
Plus some primitive base classes when using `ImpromptuInterface.Dynamic;`
  * `ImpromptuObject` --Similar to `DynamicObject` but the expected static return type from the wrapped interface can be queried.
  * `ImpromptuFactory` -- Functional base class, used to create fluent factories with less boilerplate
  * `ImpromptuDictionary` -- Similar to `ExpandoObject` but returns default of the static return type if the property has never been set.