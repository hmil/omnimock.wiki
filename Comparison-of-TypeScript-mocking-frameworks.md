This document compares different mocking libraries for TypeScript found on npm.

## Overview

| Library                          |[safe-mock][1]|[OmniMock][2]|[Substitute][3]|[ts-mockery][4]|
|----------------------------------|--------------|-------------|---------------|---------------|
| **Requirements** 
| TypeScript version               | >= 2.1       | >= 3.1      | >=3.0         | _unknown_     |
| [Requires Proxy](#proxy)         |  _Yes_       | _Yes_       | _Yes_         | **No**        |
| **Types of mock** 
| [Backed mocks](#backed)          | _No_         |  **Yes**    | _No_          | **Yes**       |
| [Virtual mocks](#virtual)        | **Yes**      |  **Yes**    | **Yes**       | **Yes**       |
| [Function mocks](#function)      | **Yes**      |  **Yes**    | _No_          | **Yes**       |
| **Stubbing features** 
| [Method/function return value](#return)| **Yes**|  **Yes**    | **Yes**       | **Yes**       |
| [Method/function throw](#throw)  | **Yes**      |  **Yes**    | _No_          | _No_          |
| [Stub members/getters](#getters) | _No_         |  **Yes**    | _No_          | **Yes**       |
| [Call forwarding](#forwarding)   | _No_         |  **Yes**    | _No_          | _No_          |
| [Call fake](#fake)               | _No_         |  **Yes**    | **Yes**       | **Yes**       |
| [Deep mocks](#deep)              | _No_         |  **Yes**    | _No_          | members only  |
| **Verification**
| [Unexpected calls](#unexpected)  | _partial_    |  **Yes**    | _No_          | **Yes**       |
| [Missing calls](#missing)        | **Yes**      |  **Yes**    | _No_          | **Yes**       |
| [Argument matchers](#matchers)   | _No_         |  **Yes**    | **Yes**       | partial<sup>2</sup>|
| [Verify setters](#verify-setters)| _No_         |  _No_       | **Yes**       | _No_          |
| **Type safety**
| [Return values](#type-return)    | **Yes**      |  **Yes**    |Somewhat<sup>1</sup>| **Yes**  |
| [Function arguments](#type-args) | _No_         |  **Yes**    | **Yes**       | **Yes**       |
| [Templated functions](#template) | **Yes**      |   _No_      |   _No_        | **Yes**       |
| **Developper experience**
| [Mock is the stub](#setter-is-stub)| Yes        |    No       |    Yes        | Yes           |
| [Error messages](#reporting)     |  -           |  -          |  -            |  -            |

<sup>1</sup>Because of the way it deals with the [setter-as-stub](#setter-is-stub) design, Substitute requires you turn off strict null checking, which some may consider an essential feature of TypeScript.  
<sup>2</sup>Matchers only available for verification, not for expectation setting. This can be worked around by writing some logic in a [fake](#fake).

[1]: https://www.npmjs.com/package/safe-mock
[2]: https://www.npmjs.com/package/omnimock
[3]: https://www.npmjs.com/package/@fluffy-spoon/substitute
[4]: https://www.npmjs.com/package/ts-mockery

## Features

This section explains the features presented in the main table.

### <a name="proxy"></a> Requires Proxy

The Proxy object is a key API for reflectivity in JavaScript. Virtual mocks cannot be achieved without the Proxy API, and the Proxy API can not be polyfilled. You will not be able to use a library relying on Proxy if your tests have to run in an environment which does not support it.

### <a name="backed"></a> Backed mocks

Backed mocks are constructed from an object which exists at runtime. That object becomes the backing instance of the mock and allows features which cannot be achieved with virtual mocks, such as call forwarding and enumerability of the object's property.

### <a name="virtual"></a> Virtual mocks

Virtual mocks are created from a type only. This lets you mock a class without calling its constructor, or even just an interface.  
Virtual mocks can exhibit strange behaviour at runtime because type information is lost at runtime. Besides, virtual mocks can only be implemented using the Proxy API.

### <a name="function"></a> Function mocks

The ability to create a mock of a standalone function.  
Some libraries may be limited to working with objects and methods of objects, but not functions which are not part of an object.

### <a name="return"></a> Return value

Mocking the value returned by a function or getter.

### <a name="throw"></a> Mocking an exception

Mocking a thrown exception upon invocation of the method or getter. Note that if the library supports [fakes](#fake), then to mock an exception you just create a fake which throws that exception. No big deal.

### <a name="getters"></a> Mocking a getters or members

Mocking the value of a member of an object or class, or the return value of a getter (these are equivalent in JavaScript).

### <a name="forwarding"></a> Call forwarding

Ability to delegate a call or member access to the backing instance of the mock.

### <a name="fake"></a> Call fake

Defining a custom function to call when the mocked method is called or the mocked member is accessed.

### <a name="deep"></a> Deep mocking

Ability to fake the result of a chain of calls or member accesses.

### <a name="unexpected"></a> Unexpected call verification

Verifying that no unexpected calls occurred.
Most libraries throw an exception if an unexpected call occurs.  
safe-mock returns an object which throws an exception when it is used. This unusual behaviour was most likely chose in order to preserve the [merged setter/mock](#setter-is-stub) design.  
A library which silently returns an undefined value upon unexpected calls violates type safety and fails this criterion.

### <a name="missing"></a> Missing call verification

Ability to verify that the method was called a given number of times.

### <a name="matchers"></a> Matchers

Argument matchers lets you define different expectations for different invocations of a method based on a set of acceptable parameter values. Similarly, matchers can be used to verify different calls to a method.

### <a name="verify-setters"></a> Verifying setters

Ability to verify that a member of a class or object has been set during the test execution.

### <a name="type-return"></a> Return value type checking

Type check the return value provided to a mock.

### <a name="type-args"></a> Arguments type checking

Checks the type of the arguments passed to the mock call and received by a fake. This includes the type-safety of argument matchers.

### <a name="template"></a> Templated functions

Preserve the type safety of functions which take type arguments. For instance:

```ts
interface MyVault {
    getSecretRecipe<T extends string>(s: T): T extends '5cr37' ? string : number;
}

const mock = createMock<MyVault>();

mock.getSecretReceipe('aaa'); // number

// Some frameworks may think the return value here is `number`, which is wrong.
mock.getSecretReceipe('5cr37'); // string
```

### <a name="setter-is-stub"></a> Mock is the stub

Whether the object you use to set expectations is the same object you pass to the tested code.  
There are conceptually two objects for each mock you create: One is a handler you use to describe the behaviour of the mock, the other is the actual object used by the code you want to test.

Some frameworks chose to merge these two entities into a single object. The result is a lighter syntax and less error prone library because you can't mistake the expectation setter with the mock. On the other hand, using the same symbol for two purposes means it is always ambiguous whether the object is currently being used to set an expectation or by the tested code.  
This ambiguity can lead to confusing type or runtime errors depending on how the framework is implemented. It also makes some features harder or impossible to implement.

Frameworks which chose to keep these two functionalities separated are more verbose and more confusing to beginners. However, they generally contain less black magic which makes them more predictable and less prone to edge cases.

### <a name="reporting"></a> Error reporting

A good mocking framework produces descriptive error messages to help the developer. This criteria is one of the most important. Unfortunately, an objective comparison of the quality of error reporting between the different frameworks would require a lot of time and energy. Therefore, this criteria has not been evaluated, but it is shown in the grid to remind the reader of the importance of error reporting. Anyone willing to contribute a review of error reporting in these frameworks would be very valuable.

## Other libraries

The following are additional mocking libraries not included in the main comparison. Any feedback would be appreciated.

- [ts-mockito](https://www.npmjs.com/package/ts-mockito) : _Does not allow mocking property access, some gaps in type checking_
- [ts-mock-imports](https://www.npmjs.com/package/ts-mock-imports) : _Seems to focus on patching imported modules._
- [ts-auto-mock](https://www.npmjs.com/package/ts-auto-mock)
- [ts-mocks](https://www.npmjs.com/package/ts-mocks) : _Specific to Jasmine.._
- [strong-mock](https://www.npmjs.com/package/strong-mock) : _States some limitations on getter and call forwarding_
- [typemoq](https://www.npmjs.com/package/typemoq)
