# CDK4KT

> [!NOTE]
> **This library is no longer actively developed.** Published versions remain
> available on Maven Central, so existing projects can keep using them, but no
> updates for new AWS CDK releases are planned. For new projects, use the
> [AWS CDK for Java](https://docs.aws.amazon.com/cdk/v2/guide/work-with-cdk-java.html)
> directly from Kotlin.

Provides a set of wrappers around the CDK that leverage the 
DSL capabilities of Kotlin.

#### TypeScript

```typescript
const commandFunction = new Function(this, "SomeFunction", {
    runtime: Runtime.JAVA_11,
    handler: "com.steamstreet.example.SomeClass::execute",
    code: Code.fromAsset("src.jar"),
    timeout: Duration.minutes(5),
    memorySize: 2048
})
```

#### CDK4KT

```kotlin
val commandFunction = Function("SomeFunction") {
    runtime(Runtime.JAVA_11)
    handler("com.steamstreet.example.SomeClass::execute")
    code(Code.fromAsset("src.jar"))
    timeout(Duration.minutes(5))
    memorySize(2048)
}
```

### Using CDK4KT

For the most part, the main part of CDK4KT simply allows you to use
a dsl for the builders. It also sets the Construct as the receiver for
most calls so that it isn't required to be passed in.

Using Kotlin with the standard Java CDK, you would write:

```kotlin
Function(this, "SomeFunction", FunctionProps.builder().apply {
    // configure your function
}.build())
```

and using CDK4KT, the same function:

```kotlin
Function("SomeFunction") {
    // configure your function
}
```
