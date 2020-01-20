Here, let's discuss some choices made. Good ones or not? you're invited to discuss them.

= Package jakarta.rs.ws.ext.hateoas

Honestly, I don't know if it's a good idea. The thing is using `.ext` to indicate it is an extension, to avoid clashes with something else. I didn't want to include our company name in packages, as it is intended to be of public large use (everybody hopes).

If any, by change, this could make up to Eclipse Foundation one day (year?) and people already use it, then there will be no need for repackaging, and users could seamlessly transition from "seij" artifacts to something wider.

Apart from core modules, `samples` for example, are branded (`net.seij`) as they don't need to be part of a reference implementation.

So, don't know if those are right choices, feel free to discuss it.

= Nullable / NotNull

To avoid dependencies on other projects and because Nullability in Java is still not normalized, `@NotNull` and `@Nullable` annotations had been created directly in this project. This shall move somewhere else. 
Contribution on discussing this is welcome (as well as a normalization in Java or JakartaEE).
Usually we'd go with jetbrain's annotations, but because it may be too vendor specific we avoided it. `javax.annotations` are tied to FindBugs, Google Guava as a dependency is not an option, `javax.validation` has no `@Nullable` and Android related libs are too tied to Android.

So, if everybody could accept `jakarta.lang.NotNull` and `jakarta.lang.Nullable`, considering `java.lang.xxx` is not possible yet, maybe Java could do a big step forward.

= GenericEntityWithLinks not extending GenericEntity

`GenericEntityWithLinks` should extend JaxRs `GenericEntity`. Because some JaxRs implementations (Jersey) unwraps
the entity and discards it before going through serialization, we can't. 

This can be seen in Jersey Response handle, here we find a `if (object instanceof GenericEntity) { this.entity = ((GenericEntity)object).getEntity() }`

As a consequence, serializers can't detect the `GenericEntityWithLinks` type and can not handle it properly.

Because of that, we needed to duplicate `GenericEntity` code to make this work.
