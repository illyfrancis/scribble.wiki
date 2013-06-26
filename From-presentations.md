### Real-world Akka Recipes (from Scala days)

#### Sentinels

* Supervisors handle failures BELOW them. Sentinels handle failure ABOVE

***

### Effective Java reloaded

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