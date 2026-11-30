# JSpecify Proposal: Nullness Contracts

**Authors:** [David Baker](https://github.com/netdpb), [Sebastien Deleuze](https://github.com/sdeleuze), [Werner Dietl](https://github.com/wmdietl), …

**Status:** Draft as of 2026-11-30.

# Objective

JSpecify will add new annotations in order to allow library authors to annotate APIs such that users of compliant static analysis tools do not have to suppress false-positive nullness errors where the nullness of otherwise nullable expressions can be refined to non-null.

An illustrative example is callers of `Objects.requireNonNull(localVariable)`, whose parameter type is nullable. Static analysis tools should refine the type of `localVariable` to non-null in subsequent references (while provably unchanged), since that method throws if its argument is null.

Releasing these annotations should result in far fewer suppressions in analyzed code that uses libraries that use JSpecify, and therefore higher code quality and fewer runtime errors in user runtimes.

## Non-Goals of This Proposal

* **Other kinds of contract besides nullness.** JSpecify’s existing annotations focus on nullness analysis, so this proposal primarily considers use cases related to nullness analysis. We do not want to preclude future proposals for other, similar use cases, but we will not design in explicit anticipation of any.

* **Implementation validation.** JSpecify focuses on standardizing the semantics of annotations that are applied to libraries so that users of such libraries can rely on any conforming static analysis tool to interpret their code consistently and correctly with respect to those annotations, so this proposal is limited to static analysis of users of library APIs. We do not plan to require conforming static analysis tools to verify that an implementation of a method annotated with one of the proposed annotations behaves in a way that conforms to that specification, although they may of course do so.

* **Polynull.** Polynull simulates two method overloads whose signature differs only in the nullness of two or more type components, such that one overload marks each type component as nullable and the other as non-null. This use case is out of scope for *this* proposal despite being useful because *it is not refining an argument’s nullness based on the behavior of the method at runtime*. Using a polynull annotation as above, static analyzers would be inferring the nullness of the method call expression purely based on the static types of the arguments, just as they do for normal generic method calls.&nbsp;

# Background

The request for this support was originally made by [Sebastien Deleuze](https://github.com/sdeleuze) from the Spring Framework in [issue #757](https://github.com/jspecify/jspecify/issues/757).

## Problem

The four nullness annotations released in JSpecify 1.0 (`@Nullable`, `@NonNull`, `@NullMarked`, and `@NullUnmarked`) are sufficient to describe the nullness of the static types of every relevant type usage in a Java program. However, there are common cases where they do not encapsulate enough information to prevent local static nullness checkers[^1] from incorrectly flagging expressions that are null-safe. It is possible to define a small set of additional annotations that library authors could apply in order to enable local static nullness checkers to avoid a significant set of false positive diagnostics.

Specifically, there are common cases where the nullness of an argument’s type may be refined by a checker depending on what the method returns or whether it throws an exception. The classic example is [`Objects.requireNonNull(T)`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Objects.html#requireNonNull\(T\)), which is specified to throw if its argument is `null`. Using JSpecify annotations, its parameter would be typed `@Nullable T`, since it is intended to be passed values whose static type is nullable. However, even though the developer can assume the argument was not null in code that follows it, `@Nullable T` doesn’t let nullness analyzers make the same assumption, which leads them to report false positive diagnostics:

```java
void f(@Nullable String s) {
  Objects.requireNonNull(s);
  System.out.println(s.length()); // flagged: false positive
}
```

Even though the parameter is nullable, we know that it is not `null` if the first statement completes successfully, so its type can be refined to non-null `String` in subsequent statements. However, a checker cannot make that refinement without special-case code for `requireNonNull`. On the other hand, the following example, though functionally equivalent, doesn’t have the same problem because the checker can determine that `s.length()` is only evaluated when `s` is not `null`.

```java
void f(@Nullable String s) {
  if (s == null) throw new NullPointerException();
  System.out.println(s.length()); // not flagged: true negative
}
```

So developers using JSpecify-compliant checkers have to suppress the checker’s diagnostic unnecessarily, which is annoying and tends to limit the effectiveness of their nullness checking since the suppression is likely to be on an enclosing scope, which silences useful diagnostics as well as false positives.

JSpecify’s purpose is to publish annotations that all Java static analysis tools will interpret in the same way for common use cases encountered by third-party Java library users. This proposal is to add a small set of annotations to JSpecify that would allow library authors to indicate cases like the above example where any checker can refine the nullness of an argument type based on a method’s return value or whether it throws an exception so that library users do not encounter the most common problems described above no matter which Java nullness analysis tool they use.

## Existing Annotations and Mechanisms

JetBrains has a [`@Contract`](https://www.javadoc.io/doc/org.jetbrains/annotations/17.0.0/org/jetbrains/annotations/Contract.html) annotation that allows library authors to annotate methods and constructors. The contract value is a string in a specified grammar that allows a list of conditions to be expressed, with each condition indicating whether it throws or what the method returns, depending on the value of each of its arguments. Its scope is not just nullness, but it allows contracts that refine nullness.

The Checker Framework has annotations [`@EnsuresNonNull`](https://checkerframework.org/api/org/checkerframework/checker/nullness/qual/EnsuresNonNull.html) and [`@EnsuresNonNullIf`](https://checkerframework.org/api/org/checkerframework/checker/nullness/qual/EnsuresNonNullIf.html) that allow it to refine the nullness of expressions based on the behavior of annotated methods or constructors, but their scope is not limited to method parameters. It also offers [`@AssertMethod`](https://checkerframework.org/api/org/checkerframework/dataflow/qual/AssertMethod.html) for refining nullness (or types in its other type systems) based on calls like `assertTrue(x != null)` or `checkState(previous != null)`.

Kotlin has an [experimental contract DSL](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.contracts/) for user-defined functions, which the Kotlin compiler understands.

# Annotation Proposals

There are two alternatives being proposed for how to annotate methods for the nullness-related contracts. They are equivalent in functionality, but have different readability aspects.

The principal advantage of option 1 (parameter annotations) is their direct attachment to the parameter whose nullness is affected by the contract. That allows them to be named for their effect on the nullness of the argument value (“this argument is not null if the method returns”), and to be resilient to refactoring such as renaming or parameter order changes.

The principal advantage of option 2 (method/constructor annotations) is that it allows them to be named for the contractual behavior of the method that leads to the nullness refinement of parameters (“the method throws if argument 2 is null”), which is a much more natural way for programmers to think about these contracts.

The naming issue is significant. The best names we have come up with for the parameter annotations are still confusing, more so because they will have to be combined with `@Nullable` in most cases; whereas the name candidates for the method annotations are all reasonably clear. While name choices don’t really matter to tool implementors, they are very important for the library authors and human API readers who will have to make decisions based on those names.

A secondary advantage of option 2 is that it more naturally admits future support for nullness contracts that apply to expressions other than method arguments, such as postconditions on field values or other complex expressions. Note that this is not a requirement for this proposal; nevertheless there is some value in choosing an API option that doesn’t preclude such future work.

## Option 1: Parameter Annotations

JSpecify will define new annotations that apply to formal parameters of a method or constructor. Each can be applied to a parameter whose root type is marked as nullable (like `@Nullable Foo`) or is parametric (that is, an unannotated type variable whose upper bound is nullable). Each will be specified to signal to static analysis tools that the static type of the expression for the corresponding argument at the call site can be refined to not null exactly as if `expression == null` evaluated to `false`, depending on the behavior of the method.

```java
@Documented @Target(PARAMETER) @Retention(RUNTIME)
public @interface NonNullIfReturns {}

@Documented @Target(PARAMETER) @Retention(RUNTIME)
public @interface NonNullIfReturnsTrue {}

@Documented @Target(PARAMETER) @Retention(RUNTIME)
public @interface NonNullIfReturnsFalse {}
```

Any parameter annotated with one of these annotations must also be marked nullable or parametric.

Any parameter annotated with `@NonNullIfReturns` can be assumed to be non-null in code that static analysis can prove is reachable only in case the method call completes normally (doesn’t throw) and where static analysis can prove its value has not changed since the method call (for example, excluding non-final field references).

Any method with a parameter annotated with either `@NonNullIfReturnsTrue` or `@NonNullIfReturnsFalse` must have a boolean return type. The annotated parameter can be assumed to be non-null in code that static analysis can prove is reachable only in case the method returns the signalled value and where static analysis can prove its value has not changed since the method call (for example, excluding non-final field references).

### Examples

```java
@NullMarked
class Foo {
  static void requireNonNull(@NonNullIfReturns @Nullable Object obj) { ... }
  static boolean isNotNull(@NonNullIfReturnsTrue @Nullable Object obj) { ... }
  static boolean isNull(@NonNullIfReturnsFalse @Nullable Object obj) { ... }

  String testRequireNonNull(@Nullable Bar bar) {
    requireNonNull(bar);
    return bar.toString(); // no nullness error here
  }

  String testIsNotNull(@Nullable Bar bar) {
    return isNotNull(bar)
      ? bar.toString() // no nullness error here
      : "";
  }
}
```

## Option 2: Method Annotations

JSpecify will define new annotations that apply to methods and constructors. Each annotation will have a property that identifies one or more method/function parameters whose root type is marked as nullable (like `@Nullable Foo`) or is parametric (that is, an unannotated type variable whose upper bound is nullable). Each annotation will  be specified to signal to static analysis tools that the static type of the expression for the corresponding argument at the call site can be refined to not null exactly as if `expression == null` evaluated to `false`, depending on the behavior of the method.

```java
@Documented @Target(CONSTRUCTOR, METHOD) @Retention(RUNTIME)
public @interface ThrowsIfNull {
  String[] value();
}

@Documented @Target(METHOD) @Retention(RUNTIME)
public @interface ReturnsTrueIfNull {
  String[] value();
}

@Documented @Target(METHOD) @Retention(RUNTIME)
public @interface ReturnsFalseIfNull {
  String[] value();
}
```

The `value` parameter must have at least one element, and each element must identify a nullable or parametric formal parameter to the method or constructor. Naming schemes include ordinal position (“\#2”) or argument name in case the library is known to be compiled with `-g:vars` or `-parameters`.

Any parameter identified in a `@ThrowsIfNull` annotation on a method or constructor can be assumed to be non-null in code that static analysis can prove is reachable only in case the method call completes normally (doesn’t throw) and where static analysis can prove its value has not changed since the method call (for example, excluding non-final field references).

`@ReturnsTrueIfNull` or `@ReturnsFalseIfNull` annotations apply only to methods with a boolean return type. Any parameter identified in a `@ReturnsTrueIfNull` or `@ReturnsFalseIfNull` annotation can be assumed to be non-null in code that static analysis can prove is reachable only in case the method returns the signalled value and where static analysis can prove its value has not changed since the method call (for example, excluding non-final field references).

### Examples

```java
@NullMarked
class Foo {
  @ThrowsIfNull("obj")
  static void requireNonNull(@Nullable Object obj) { ... }

  @ReturnsFalseIfNull("#1")
  static boolean isNotNull(@Nullable Object obj) { ... }

  @ReturnsTrueIfNull("obj")
  static boolean isNull(@Nullable Object obj) { ... }

  String testRequireNonNull(@Nullable Bar bar) {
    requireNonNull(bar);
    return bar.toString(); // no nullness error here
  }

  String testIsNotNull(@Nullable Bar bar) {
    return isNotNull(bar)
      ? bar.toString() // no nullness error here
      : "";
  }
}
```

# Future Work

* **Postconditions.** In a future proposal we will add annotations to support refining the nullness of other expressions besides arguments, such as fields or nullary method return types.

* **Polynull.** Polynull simulates two method overloads whose signature differs only in the nullness of two or more type components, such that one overload marks each type component as nullable and the other as non-null. This use case is out of scope for *this* proposal despite being useful because *it is not refining an argument’s nullness based on the behavior of the method at runtime*. Using a polynull annotation as above, static analyzers would be inferring the nullness of the method call expression purely based on the static types of the arguments, just as they do for normal generic method calls.

[^1]: &nbsp;We focus on local analysis rather than whole-program analysis, and static analysis rather than dynamic analysis.
