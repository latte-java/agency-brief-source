---
paths:
  - "src/test/**/*.java"
---

# Testing

## What tests are for

Tests document the intended behavior of the code. A test with a clear use case tells the next reader what the code is meant to do, which the implementation alone often doesn't. Tests are also how we find bugs and vulnerabilities, so write them to probe the code, not just to confirm the path you had in mind.

For security-related code, trace each entry point back through all of its callers. Evaluate the whole call chain for risks, and test the paths an attacker could reach.

## Every change comes with a test

Any new feature, change to an existing feature, enhancement or bug fix includes a test that asserts the new behavior.

- Prove the test is necessary. Run it without the code change and confirm it fails, then with the change and confirm it passes. A test that passes without the change isn't testing what you intended.
- Expect existing tests to fail when you change or remove behavior. If none fail, that behavior had no coverage. Add the missing test before you finish.

## Shape of a test

Reuse the patterns already in the repository: its test harness, base classes, helpers, and setup and teardown. Don't build a parallel harness for one test.

Prefer acceptance-style tests that exercise the code as close to its public interface as possible. Keep unit tests for code where many inputs and variations are the point: edge cases in a parser, or utility and tool classes.

Keep tests readable and concise by reusing test logic. When the same steps run against many inputs, write one test fed by a `@DataProvider` (or the framework's equivalent) instead of copying the test once per input. Move setup that several tests repeat into a shared helper.

## Comments in tests

### Use case comment

Every test method starts with a `// Use case: <use case>` comment as the first line of its body. Keep it short: what the test exercises and the outcome it expects. One sentence is the target; two is the limit.

- Describe behavior. Do not paraphrase the method name.
- State the expected outcome: the value returned, the output written, the state change, or the exception.
- Do not repeat input or expected values from the test (names, strings, numbers, limits). They change with the test and the comment goes stale. Say "a repeated key is rejected by default", not "a second `sub` throws Duplicate JSON key [sub]".
- Continuation lines are ordinary `//` comment lines with no extra indent.
- A `@DataProvider` method needs no use case comment. The comment on the test it feeds covers every row.

### Step comments

When a test has several logical parts, put a single-line `//` comment above each part saying what it does: start the server, make the first request, parse the response, verify the stored state. Detail that does not fit the use case goes here, next to the code it describes.

- One line per comment. If it needs more, the step is doing too much.
- Only add them where they help. A short test with one call and one assertion needs none.
- The same rule about values applies: describe the step, not the literals in it.

### Example

```java
// Wrong: paraphrases the method name.
@Test
public void duplicateClaim_default_vs_configured() {
  // Use case: Duplicate claim default vs configured.
  ...
}

// Wrong: too long, and it repeats the test's values.
@Test
public void duplicateClaim_default_vs_configured() {
  // Use case: A payload of {"sub":"a","sub":"b"} throws JSONProcessingException from new JWTDecoder(), and a decoder
  // built with DuplicateKeyPolicy.KEEP_LAST returns a JWT whose subject is "b".
  ...
}

// Right
@Test
public void duplicateClaim_default_vs_configured() {
  // Use case: A repeated claim is rejected by default and resolves to its last value when the decoder allows it.
  String token = sign("""
      {
        "sub": "a",
        "sub": "b"
      }""");

  // The default decoder rejects the token.
  assertThrows(JSONProcessingException.class, () -> new JWTDecoder().decode(token, verifier));

  // A decoder configured to keep the last value accepts it.
  JWT jwt = keepLastDecoder.decode(token, verifier);
  assertEquals(jwt.subject(), "b");
}
```

### Why

The method name says which case a test covers. The use case says what correct behavior looks like, so a reader can judge a failing test without reverse-engineering its assertions. Step comments make a long test readable in parts. Keeping values out of both means the comments survive changes to the test data.

## JSON in tests

Write JSON documents as text blocks. Do not build them from escaped-quote strings (`"{\"a\":1}"`) or string concatenation.

- A document generated in a loop (a wide object, deep nesting) may be built in code, since a text block cannot express it.
- To vary a value, put a `{{name}}` placeholder in the text block and substitute it with `replace`. Do not assemble the document from several strings joined with `+`.
- A data-provider row holding a JSON object or array uses a text block. A bare string value, or one that needs a raw control character, may be an ordinary string literal.
- Assert on parsed values or on the whole document. Avoid `contains("\"key\"")` fragments.

```java
// Wrong
String json = "{\n" +
    "  \"name\": \"" + name + "\",\n" +
    "  \"active\": true\n" +
    "}";

// Right
String json = """
    {
      "name": "{{name}}",
      "active": true
    }""".replace("{{name}}", name);
```

## When something is fully tested

A feature is not done until its tests cover every decision it makes. Before calling an API, service or behavior fully tested, walk its implementation and check each of these.

### Validation

Find every validation and give each one a test that shows it accepts valid input and rejects invalid input with the expected error.

- Range checks: test the minimum, the maximum, one below the minimum and one above the maximum. For a configuration value, also test zero and negative.
- Length checks: test empty, the minimum length, the maximum length, and one past the maximum.
- Required values: test null or missing, and blank where blank is rejected.
- Format checks (URIs, names, encodings, grammars): test a valid value, each class of invalid value the code distinguishes, and any normalization it performs.
- A rule with several conditions needs a failing case for each condition. Otherwise the untested conditions can be deleted without a test failing.
- Assert the error itself: the exception type and the full message, or the status and error code. `assertThrows` alone isn't enough when two branches throw the same type, and a test that only checks "it failed" passes for the wrong reason too often.
- An exception that reaches a caller must be a public type the module exports or a documented JDK type, never a type from an unexported package.

### Business logic

Find every branch the code takes at runtime: conditionals, defaults, fallbacks, precedence between settings, error and retry paths, and state transitions. Each one should have a test that drives the code down that branch and asserts the result. If a branch can't be reached from a test, treat that as a design question: the branch may be dead or the code may need a seam.

- A setting is tested end to end at each entry point that reads it. Test each limit's boundary once through the main entry point, and give every other entry point one test showing the setting reaches it.
- A setting is tested in both directions: a non-default value that tightens the behavior and one that loosens it past the default.
- A feature that applies to several targets (types, modes, handler kinds) is tested on each target it supports.
- When the intended behavior is ambiguous, or a reviewer questions it, settle the question with a test that pins the behavior you decided on.
- Both directions of serialization count. Test reading, writing, and the round trip, including large numbers and non-ASCII strings.

### Real code over mocks

Test the real runtime code wherever you can. Start real servers and send real requests, use real keys, and read and write real files.

- Mock only what you can't run in a test: a third party that has no local instance, a clock, or a failure that can't be produced on demand.
- Assert inputs and outputs: what was given and what came back, including headers, status, each field, and the exact text written.
- Assert side effects when the code has them: requests a server received, state stored or replaced, callbacks invoked and with what, whether a connection stayed open or was closed, files written or deleted, and log output.
