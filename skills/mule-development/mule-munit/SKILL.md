---
name: mule-munit
description: Write, fix, run and review MUnit tests for Mule 4 applications — add the `munit-maven-plugin` to a project, write a suite with `munit:test`, mock and spy outbound processors (`http:request`, `db:*`, connectors) by `doc:id`, assert on payloads, status codes, bound parameters and call counts, run `mvn test` with coverage, compare results against a baseline, and troubleshoot secure-property, port and runtime-version failures. Use whenever the user mentions "MUnit", "munit test", "test suite", "mock-when", "spy", "verify-call", "munit-maven-plugin", "MUnit coverage", "failing MUnit tests", or asks "how do I test this flow", "add a test for this error", "why does my MUnit suite fail", "raise coverage". Not for black-box tests against a deployed API (use generate-bat-tests) and not for Scala's MUnit library.
license: Apache-2.0
compatibility: Mule 4 applications built with Maven and the Mule Maven Plugin; MUnit 3.x (`munit-runner`, `munit-tools`, `munit-maven-plugin`); Java 17 for Mule 4.6+ runtimes. Running suites downloads the Mule EE runtime, so Maven needs access to the MuleSoft Maven repository (the public one is usually enough, without credentials). Secure-property examples assume the Secure Configuration Properties module.
metadata:
  author: community
  version: "1.0.0"
allowed-tools: Bash Read Write Edit AskUserQuestion
---

# MUnit Tests for Mule 4

Create or fix MUnit suites that prove a flow's behaviour without touching any real system, run them with Maven,
and report the result against a baseline.

## When to Use This Skill

**Use this skill when the user asks to:**

- "Add MUnit tests for this flow" / "add a test for the 404 path"
- "Why does my MUnit suite fail?" / "fix the failing MUnit tests"
- "Raise MUnit coverage" / "wire the munit-maven-plugin in this project"
- "Review this test suite" / "is this suite mocking everything?"

**Trigger keywords:** write · fix · run · review · MUnit · `munit:test` · `mock-when` · `spy` · `verify-call` ·
`munit-maven-plugin` · coverage · `mvn test`.

**Do NOT use this skill when:**

- The user wants black-box tests against a deployed HTTP API or API Functional Monitoring → skill generate-bat-tests.
- The user wants to create or change the flows themselves → skill build-mule-integration (then come back here for
  the tests).
- The user means Scala's MUnit library.

## Prerequisites

```bash
mvn -v                                         # Maven, running on the JDK the runtime needs (Java 17 for Mule 4.6+)
grep -n "app.runtime\|munit.version" pom.xml   # runtime and MUnit versions the project pins
```

- MUnit downloads the Mule EE runtime on the first run. The public MuleSoft repository
  (`https://repository.mulesoft.org/nexus/content/repositories/public/`) usually serves it without credentials:
  check that the pom or `settings.xml` declares it, in `<repositories>` and `<pluginRepositories>`. Enterprise Nexus
  credentials (kept in `settings.xml`, never in the chat) are needed only if an artifact still fails with 401/403, or
  is found in no public repository.
- If the app uses `${secure::...}` values, the decryption key must be in an environment variable (Step 5). Do not
  ask the user to paste it into the chat.

## Workflow

### Rules that always apply

The project's own instructions (`AGENTS.md`, `CLAUDE.md`, README) win over the names, formats and layout suggested
here. Read them first: they hold the project's property names, environment variables and naming conventions.

1. **Record the baseline first** — many existing suites already fail; without a baseline you cannot tell a
   regression from an old failure.
2. **Mock every outbound processor by `doc:id`** — an unmocked suite runs with the application's real configuration
   and credentials and can write to real systems.
3. **Done only after `mvn clean test` ran** — show its result; never declare completion from reading the XML.

### Step 1: Record the baseline before changing anything

Many existing suites already fail. Run them on the untouched base branch and keep the list of failing tests:

```bash
mvn -B clean test > baseline.log 2>&1
grep -oE "(FAILURE|ERROR) - test: [^ ]+" baseline.log | sort -u > baseline.failing
```

After the change, run again into `after.log` / `after.failing` and compare:

```bash
comm -13 baseline.failing after.failing   # new failures: regressions to fix or explain
comm -23 baseline.failing after.failing   # failures the change fixed
```

For every baseline failure you touch, decide and write down which case it is: a **stale test** (flow renamed,
payload or contract shape changed, wrong expectation → fix the test) or a **real bug** (→ fix the flow).

Before running a suite you did not write, check that it mocks every outbound call (Step 3). An unmocked suite runs
with the application's real configuration and credentials and can write to whatever system that configuration
points to.

### Step 2: Wire the project

`pom.xml` — dependencies (`classifier mule-plugin`, `scope test`) and plugin, all on the same `munit.version`:

```xml
<dependency>
  <groupId>com.mulesoft.munit</groupId>
  <artifactId>munit-runner</artifactId>
  <version>${munit.version}</version>
  <classifier>mule-plugin</classifier>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>com.mulesoft.munit</groupId>
  <artifactId>munit-tools</artifactId>
  <version>${munit.version}</version>
  <classifier>mule-plugin</classifier>
  <scope>test</scope>
</dependency>
```

```xml
<plugin>
  <groupId>com.mulesoft.munit.tools</groupId>
  <artifactId>munit-maven-plugin</artifactId>
  <version>${munit.version}</version>
  <executions>
    <execution>
      <id>test</id>
      <phase>test</phase>
      <goals><goal>test</goal><goal>coverage-report</goal></goals>
    </execution>
  </executions>
  <configuration>
    <coverage>
      <runCoverage>true</runCoverage>
      <formats><format>html</format></formats>
    </coverage>
    <!-- free port per run, exposed as a system property the listener reads -->
    <dynamicPorts><dynamicPort>http.port</dynamicPort></dynamicPorts>
    <systemPropertyVariables>
      <!-- key for ${secure::...} values; see Step 5 -->
      <KEY_PROPERTY>${KEY_PROPERTY}</KEY_PROPERTY>
      <!-- no API Manager pairing during tests -->
      <anypoint.platform.gatekeeper>disabled</anypoint.platform.gatekeeper>
    </systemPropertyVariables>
  </configuration>
</plugin>
```

- `dynamicPorts` only helps when the listener reads that property (`port="${http.port}"`).
- MUnit starts the runtime version of the project (`app.runtime`). Keep `minMuleVersion` in `mule-artifact.json` at
  or below it, or the suite fails with a "requires Mule X" error.

### Step 3: Mock and spy outbound processors by `doc:id`

Every outbound processor on the tested path is mocked: `http:request`, `db:*`, SaaS and queue connectors, Object
Store when it is backed by a cloud service, and `flow-ref`s to sub-flows that call out.

Select the processor by `doc:id`, never by `doc:name`:

```xml
<munit-tools:mock-when doc:name="Mock orders select" processor="db:select">
  <munit-tools:with-attributes>
    <munit-tools:with-attribute attributeName="doc:id" whereValue="3f6c2a8e-1b4d-4c9a-9e21-7d5b0f4a6c13"/>
  </munit-tools:with-attributes>
  <munit-tools:then-return>
    <munit-tools:payload value='#[[{ORDER_ID: 1001, STATUS: "OPEN"}]]' mediaType="application/java"/>
  </munit-tools:then-return>
</munit-tools:mock-when>
```

- `doc:name` is a display label: renaming it to follow a naming convention silently breaks every selector that
  uses it. `doc:id` is stable.
- If the processor has no `doc:id`, add one to it in the application XML, in the format the project already uses: a
  UUID (Anypoint Studio) or six lowercase letters (Anypoint Code Builder, e.g. `kqzmva`). It must be unique in the
  project. Never copy one from another processor, and never change an existing `doc:id`.
- When fixing a suite that selects by `doc:name`, move those selectors to `doc:id` in the same change.
- To check what a processor **received**, add a `munit-tools:spy` with `before-call` assertions (SQL text, bound
  parameters, request body, headers).

### Step 4: Write the tests

Layout and naming:

- One suite per flow file: `src/test/munit/<same path as src/main/mule>/<file>-test-suite.xml`, with
  `<munit:config name="<file>-test-suite.xml"/>`.
- Test name: `<flow>-<scenario>-<expected result>`, e.g. `orders-get-db-timeout-returns-504`.
- `munit:behavior` holds mocks and spies; `munit:execution` holds the call (`flow-ref` to the flow, or an
  `http:request` to the listener when the HTTP status code is part of what you test); `munit:validation` holds
  the assertions.
- Variables created only by the test (mock payloads, captured values) use a `munit` prefix in camelCase
  (`munitBody`, `munitHttp`). Variables the flow sets keep the flow's names.
- Build the input event with `munit:set-event` (payload, attributes such as query/URI params and headers, vars)
  shaped like a real request, instead of relying on whatever the previous step left:

```xml
<munit:execution>
  <munit:set-event doc:name="GET /orders?status=OPEN">
    <munit:payload value="#[null]"/>
    <munit:attributes value='#[{queryParams: {status: "OPEN"}, headers: {"x-correlation-id": "munit-1"}}]'/>
  </munit:set-event>
  <flow-ref doc:name="FlowRef: get-orders" name="get-orders"/>
</munit:execution>
```

- For a negative path that ends in an error, declare it on the test so the test fails if the flow does **not**
  raise it: `<munit:test name="..." expectedErrorType="APP:NOT_FOUND">`. When the HTTP status is what matters,
  call the listener with `http:request` instead and assert `attributes.statusCode`.
- Keep tests deterministic: no real network (Step 3), no dependence on the current time or random ids. When a
  flow reads `now()` or `uuid()`, move that value into a variable or sub-flow that the test can mock, or assert
  only on the shape (`must beString()`), never on the value.

What to cover for each operation:

- Happy path: payload shape and key fields, not only "no error".
- Each mapped error: the HTTP status and body the consumer receives.
- Retry rules: a transient error is retried the configured number of times; a permanent error (validation, query,
  4xx) is called once. Use `munit-tools:verify-call` with `times`.
- Security-relevant inputs: request values that must reach a database or SaaS query only as bound parameters
  (spy the processor and assert the query text has no request data).

```xml
<munit-tools:verify-call doc:name="DB called once" processor="db:select" times="1">
  <munit-tools:with-attributes>
    <munit-tools:with-attribute attributeName="doc:id" whereValue="3f6c2a8e-1b4d-4c9a-9e21-7d5b0f4a6c13"/>
  </munit-tools:with-attributes>
</munit-tools:verify-call>
```

### Step 5: Secure properties in tests

The decryption key never lives in the application XML or in the pom. The pom reads it from an environment
variable and passes it to MUnit. `KEY_PROPERTY` and `KEY_ENV_VAR` below are placeholders. Replace them with the names
the project already uses: the property is in the `key` attribute of `secure-properties:config`, the variable in the pom
or in the project's instructions. If you find none, ask the user for the names, never for the value.

```xml
<properties>
  <KEY_PROPERTY>${env.KEY_ENV_VAR}</KEY_PROPERTY>
</properties>
```

- Variable unset → Maven passes the literal `${env.KEY_ENV_VAR}` and the app fails with
  `Couldn't find configuration property value for key ${KEY_PROPERTY}`.
- Wrong key → `BadPaddingException` / `Could not encrypt or decrypt the data` as soon as a `${secure::...}` value is
  resolved. Connector configurations that authenticate at startup fail every suite this way.
- For a run that must not be able to reach real systems (CI on forks, a quick smoke run), set a dummy key: tests
  that do not resolve secure values still pass, and nothing can authenticate.
- Never print, log or copy the key or any decrypted value.

### Step 6: Run and report

```bash
mvn -B clean test                                    # all suites + coverage (target/site/munit/coverage)
mvn -B clean test -Dmunit.test=<suite>.xml           # one suite
mvn -B clean test -Dmunit.test=<suite>.xml#<test>    # one test
```

- Use the Java version the runtime needs (`JAVA_HOME`), not whatever JDK is first on `PATH`.
- Run one Maven build at a time per machine: builds share `~/.m2`, and each MUnit run starts a full runtime.
- Read failures from `Message`, `Error type` and `Caused by` in the log, not only from the summary table.
- Report `Application Coverage` before and after. If the project sets thresholds (for example green ≥ 90%,
  yellow ≥ 85%), state where the result lands. A test without meaningful assertions does not count as coverage.

Done means all of the following are shown to the user:

- The `mvn clean test` result (BUILD SUCCESS, or the exact failing tests).
- New failures compared with the baseline: none, or each one explained.
- Every outbound call on the tested paths is mocked by `doc:id`.
- Application coverage before and after.

## Troubleshooting

### `Couldn't find configuration property value for key ${...}`

The property is not defined for the environment MUnit loads, or the key variable is unset (Step 5). Check which
`mule.env` the tests use and that every key referenced by the configuration exists in that environment's file.

### `Could not encrypt or decrypt the data` / `BadPaddingException`

The key does not match the encrypted values. Set the correct key in the environment variable, or mock the
processors whose configuration resolves the secure value.

### `Expression parsing failed` on a test attribute with quotes

An inline `#[...]` expression inside an XML attribute rejects raw single quotes in string literals. Use the
XML entity `&apos;`, or move the expression into a CDATA child element.

### DataWeave error on an object key such as `type`

Reserved words used as object keys must be quoted: `"type": "QUERY"`.

### `Address already in use: bind`

Another process uses the listener's fixed port. Configure `dynamicPorts` and make the listener read that property.

### Suite passes alone, fails with others

State leaks between tests: variables, Object Store entries (watermarks, pagination cursors) or static mocks. Reset
the state in `munit:before-test` or use distinct keys per test.

### A boot-only test passes but a flow still fails at runtime

Loading the configuration proves the XML, namespaces and properties resolve; it does not compile DataWeave scripts
that never run. Only a test that executes the script catches its errors.

## Quick Reference

```bash
# baseline on the base branch
mvn -B clean test > baseline.log 2>&1 && grep -oE "(FAILURE|ERROR) - test: [^ ]+" baseline.log | sort -u > baseline.failing
# after the change
mvn -B clean test > after.log 2>&1 && grep -oE "(FAILURE|ERROR) - test: [^ ]+" after.log | sort -u > after.failing
comm -13 baseline.failing after.failing     # new failures
# find suites without mocks
grep -rL --include="*.xml" "mock-when" src/test/munit
```

## Related Skills

- **skill generate-bat-tests**: black-box BAT tests against the deployed API; use it after the MUnit suite passes.
- **skill build-mule-integration**: create or change flows; come back to this skill to test them.
- **skill secure-mule-app**: set up the secure properties that Step 5 decrypts in tests.
