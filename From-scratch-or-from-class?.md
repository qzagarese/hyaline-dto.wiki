
Hyaline allows you to create new types by selecting a base class to extend (java.lang.Object if not provided) and a template. 
If you need a small detail to be added or modified, you just provide that detail and this will not overwrite the general configuration.
To this end, Hyaline provides two methods:
- dtoFromScratch: discards all annotations in the base class and only adds those in your template. 
- dtoFromClass: keeps all the annotations in the base class but you can still overwrite them.


An example can better explain the differences between the two methods.
Consider a `Person` class like the one in the Getting started page. If field `firstName` is annotated as follows:

```java
private @JsonProperty("name") String firstName; 
```
then the json representation of a dto coming from the following invocation:

```java
Person dto = Hyaline.dtoFromScratch(person, new DTO() {});
```
would be:

```javascript
{
	"firstName" : "John",
	"lastName" : "Lennon",
	// address here
}
```
Annotation `@JsonProperty` is completely ignored.
If the dto is created by invoking:

```java
Person dto = Hyaline.dtoFromClass(person, new DTO() {});
```
the json representation would be:

```javascript
{
	"name" : "John",
	"lastName" : "Lennon",
	// address here
}
```
Here annotation `@JsonProperty` has been applied.
Finally, if the dto is created as follows:

```java
Person dto = Hyaline.dtoFromClass(person, new DTO() {
	private @JsonProperty("theName") String firstName; 
});
```
the json representation would be:

```javascript
{
	"theName" : "John",
	"lastName" : "Lennon",
	// address here
}
```
In this case, the `DTO` template provides a field named `firstName` that matches the one declared by class `Person`, so the instance of `@JsonProperty` overwrites the one specified in class `Person`.  
