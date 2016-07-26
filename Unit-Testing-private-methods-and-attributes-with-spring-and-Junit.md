Unit Testing is essential for code quality and delivering better software. By concept, unit testing is to assure that the small part of your code is implemented as designed and off course functional. In the other hand the encapsulation principle rules that a Business Class must not expose your implementation details but only a public access for your logic.

That said, the question that comes first to my mind is: how can I test a private method accessed by a public "orchestrator" method without redesigning the whole class? The answer is simple: changing the private methods access modifiers, wright?

The answer is no. Use reflection. I 've already been using a custom generic method in some older projects despite of the criticism of the purists until I found out that was a common problem and better yet already been resolved by the Spring Framework since version 2.5.

ReflectionUtils is what you are looking for. Lets go to the examples.

Lets say you have a simple controller with an Autowired attribute like this

`public class ProductController {}`

working progress...
