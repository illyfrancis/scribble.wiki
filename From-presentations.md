### Real-world Akka Recipes (from Scala days)

#### Sentinels

* Supervisors handle failures BELOW them. Sentinels handle failure ABOVE

***

### [Effective Java reloaded](http://www.infoq.com/presentations/Effective-Java-techniques)

#### Forward

* Grammar
* Vocabulary
* Idiom

#### List
47, 8, 9, 10, 36, 38
48, 39, 15, 41, 49, 45, 43

#### 15. Minimize mutability

##### Recipe
* Don't provide mutators
* Ensure the class can't be extended (final and private constructors)
* Make all fields final
* Make all fields private
* Ensure exclusive access to any mutable components (defensive by copying)

##### Advantage
* Simple
* Inherently thread-safe
* Can be shared freely
* Can share internals

=> persistent data structure

##### Cons
* Require separate object for each distinct value

#### 49. Prefer primitive types to boxed primitives

##### Primitives vs. Reference type
* Values vs. Values + Identities
* Only funcation values vs. one nonfunctional value (has null)
* > time / space efficiency vs. < time /space efficiency

When to use boxed primitives
* when API requires it, generics, collection elements etc

#### 41. Use overloading judiciously

* Never export two overloadings with same number of parameters

#### 8. Obey the general contract when overriding equals

##### Know when not to override
* Inherently unique instances (e.g. thread)
* 'logical equality' unimportant
* superclass does the right thing
* equals will never be invoked
* singletons