| GE-20260518-980ad7 | Maven SNAPSHOT rebuilt by subagent mid-session causes NoSuchMethodError at test runtime despite clean compile | gotcha | 11/15 |
| GE-20260518-6ed073 | mvn install silently skips recompile of SNAPSHOT dependency when ~/.m2 JAR is stale | gotcha | 11/15 |
| GE-20260518-896005 | In-memory test doubles are not rolled back when @Transactional rolls back — JTA and non-JTA writes diverge | gotcha | 12/15 |
| GE-20260518-da7e91 | em.flush() + JPQL bulk UPDATE + em.clear() for same-transaction save-then-update | technique | 11/15 |
| GE-20260518-a61d1b | @ConsumeEvent(blocking=true) and @Transactional on the same method work correctly in Quarkus | undocumented | 9/15 |
| GE-20260518-d1e4b2 | Python paren-counting scripts miscount Java constructor args containing JSON string literals with internal commas | gotcha | 11/15 |
| GE-20260518-d1e4b2 | Python paren-counting scripts miscount Java constructor args containing JSON string literals with internal commas | gotcha | 11/15 |
| GE-20260518-069f64 | Calling @Transactional method via `this` inside Mutiny lambda silently bypasses CDI proxy — use CDI self-injection | gotcha | 12/15 |
| GE-20260518-e4fa52 | RESTEasy Reactive endpoints that call .await() on the IO thread throw BlockingOperationNotAllowedException — add @Blocking | gotcha | 11/15 |
| GE-20260518-bee1b3 | Virtual-thread offload + CDI self-injection: pattern for safe blocking JPA in a reactive pipeline | technique | 11/15 |
| GE-20260519-290cfb | persistence-memory/ vs testing/ — in-memory impls belong in persistence-memory/ only when they have a production use case | technique | 9/15 |
| GE-20260519-b9719e | SmallRye Config throws NoSuchElementException for Map<String,String> @ConfigProperty when no keys match the prefix | undocumented | 8/15 |
| GE-20260519-3ffbc0 | Class.isAssignableFrom() direction is silently wrong in reflection-based SPI parity tests | gotcha | 11/15 |
| GE-20260519-f0967f | Quarkus reactive SPI test shim: resolve Uni injections in @QuarkusTest without a Vert.x datasource | technique | 12/15 |
| GE-20260519-e13b01 | @QuarkusTest in casehub harness app crashes with ClassSelector resolution failed when casehub-ledger runtime is on classpath | gotcha | 11/15 |
| GE-20260519-73820e | InstanceHandle.close() default calls Arc.requireContainer() — fails silently in plain-Java tests | gotcha | 8/15 |
| GE-20260519-eb8340 | Instance<T>.handles() returns Iterable<? extends Instance.Handle<T>> — incompatible with Iterable<InstanceHandle<T>> | gotcha | 9/15 |
| GE-20260519-c1ce15 | Flyway baselineOnMigrate(true) default baselineVersion=1 silently skips V1 migration | gotcha | 10/15 |
| GE-20260519-f88597 | TDD for Flyway schema migrations: plain-Java test using Flyway+H2 + JDBC metadata assertions | technique | 10/15 |
| GE-20260519-12efe9 | QuarkusTestProfile.getEnabledAlternatives() scopes a CDI @Alternative to a single @QuarkusTest class | technique | 11/15 |
| GE-20260519-114395 | Call @ConsumeEvent/@ObservesAsync handlers directly via injected CDI proxy — preserves @Transactional, eliminates async waiting in tests | technique | 12/15 |
| GE-20260519-28275c | @Transactional(REQUIRES_NEW) must return normally — a throw rolls back its own transaction too | gotcha | 12/15 |
| GE-20260519-23b704 | Lifecycle guard ordering: status check must precede policy check to prevent phantom audit entries | gotcha | 10/15 |
| GE-20260519-685b4b | DB UNIQUE constraint on a shared @QuarkusTest H2 instance forces @BeforeEach template cleanup across all test classes | gotcha | 9/15 |
| GE-20260519-28967d | ChannelGateway.receiveHumanMessage() rejects messages whose type isn't in the channel's allowedTypes | gotcha | 10/15 |
| GE-20260519-dcdac5 | @Transactional on a called method is silently dropped when invoked via self-call from an @ObservesAsync observer | gotcha | 11/15 |
| GE-20260519-e193d2 | Awaitility polling lambdas in @QuarkusTest have no JTA context — Panache reads throw ContextNotActiveException | gotcha | 9/15 |
| GE-20260519-4a42e6 | Panache.withTransaction() requires a duplicated Vert.x context — executeBlocking() root context still fails VertxContextSafetyToggle | gotcha | 11/15 |
| GE-20260519-f9624b | CDI @Alternative reactive wrapper with private new Impl() delegate is a separate instance from the CDI bean — @AfterEach clear() silently targets the wrong object | gotcha | 11/15 |
| GE-20260519-d32fc0 | RESTEasy Reactive silently serializes raw Uni<T> passed to Response.ok() — no compile error, 500 at runtime | gotcha | 12/15 |
| GE-20260519-f33c66 | 'Reactive' Quarkus service classes may use blocking services or Panache statics internally — CDI @Alternative in-memory stores don't intercept those paths | undocumented | 9/15 |
| GE-20260519-098413 | @ConfigRoot(BUILD_TIME) in deployment module does not suppress SRCFG00050 if a runtime @ConfigMapping owns the same prefix | gotcha | 10/15 |
| GE-20260519-244ad2 | Gate optional beans in a Quarkus extension with ExcludedTypeBuildItem + @ConfigRoot(BUILD_TIME) — not @IfBuildProperty on runtime beans | technique | 12/15 |
| GE-20260520-1e294c | jsonschema2pojo generates absent array/list fields as empty ArrayList, not null | gotcha | 10/15 |
| GE-20260520-48e1d4 | @BuildStep producing ExcludedTypeBuildItem silently not invoked during Quarkus test augmentation from workspace deployment module | gotcha | 12/15 |
| GE-20260520-c52767 | BUILD_TIME @ConfigRoot properties in application.properties cause SRCFG00050 SmallRye Config runtime validation error | gotcha | 10/15 |
| GE-20260520-ec2f39 | Use jakarta.ws.rs-api (provided) not quarkus-rest when you only need JAX-RS @Provider annotations | gotcha | 9/15 |
| GE-20260520-e15ff0 | Use @QuarkusTestProfile.getConfigOverrides() to isolate per-class @QuarkusTest config | technique | 9/15 |
| GE-20260520-45312d | @QuarkusTest enricher tests pass silently when no signing key is configured — @InjectMock the provider | gotcha | 9/15 |
| GE-20260520-c0e5b4 | Podman on macOS requires explicit DOCKER_HOST for Testcontainers — no /var/run/docker.sock without podman-mac-helper | gotcha | 13/15 |
| GE-20260521-0bd1e6 | @Alternative without @Priority silently disables @IfBuildProperty-gated beans — dependencies activate, service does not | gotcha | 11/15 |
| GE-20260521-d72294 | Blocking and reactive store interfaces have irreconcilable put() signatures — one class cannot implement both | gotcha | 10/15 |
| GE-20260521-2b82e7 | Panache.withTransaction() uses the default persistence unit — silently wrong in apps with only a named PU | gotcha | 11/15 |
| GE-20260521-49e7fd | CDI delegate pattern: reactive in-memory store wraps blocking store to share state across both interfaces in @QuarkusTest | technique | 11/15 |
| GE-20260521-6f257b | JAX-RS @QueryParam endpoint silently ignores JSON request body — body field name is irrelevant | gotcha | 11/15 |
| GE-20260521-6f257b | JAX-RS @QueryParam endpoint silently ignores JSON request body — body field name is irrelevant | gotcha | 11/15 |
| GE-20260521-effd2f | Flyway scans classpath:db/migration recursively — subdirectory db/migration/<module>/ is visible to any datasource scanning the parent path | gotcha | 11/15 |
| GE-20260521-effd2f | Flyway scans classpath:db/migration recursively — subdirectory db/migration/<module>/ is visible to any datasource scanning the parent path | gotcha | 11/15 |
| GE-20260521-aba9c9 | assertNotNull on a primitive boolean return silently passes — autoboxing defeats the null check | gotcha | 10/15 |
| GE-20260428-9571b8 | Bayesian Beta trust model may store confidence as a field but not use it in the update weight | gotcha | 10/15 |
| GE-20260429-a9bd85 | CaseInstanceRepository.updateStateAndAppendEvent() already appends the EventLog — calling append() first duplicates the write | undocumented | 9/15 |
| GE-20260512-59a501 | CaseContextImpl.snapshot() returns CaseContextImpl — subclasses lose their type on copy | gotcha | 11/15 |
| GE-20260512-5bcc7b | Preserve subclass type in CaseContextImpl.snapshot() without accessing private deepCopy | technique | 10/15 |
| GE-20260512-b0eea3 | CaseContextImpl.set(key, null) on an absent key is a no-op — the key is never inserted | gotcha | 10/15 |
| GE-20260501-11ce7f | MessageLedgerEntry.content is null for EVENT entries — LIKE content search silently returns nothing | gotcha | 11/15 |
| GE-20260501-b12416 | MessageLedgerEntry.sequenceNumber is per-channel, not global — wrong ORDER BY for cross-channel queries | gotcha | 10/15 |
| GE-20260423-3be346 | WorkerCandidate.of(id) creates empty capabilities — WorkBroker filters all candidates when requiredCapabilities is non-null | gotcha | 12/15 |
| GE-20260501-29e3b8 | QuarkusTest: notification rules persist across tests — dynamic WireMock port reuse causes false positives | gotcha | 8/15 |
| GE-20260502-c77725 | MultiInstanceSpawnService.onThresholdReached defaults to CANCEL — tests completing all children race with coordinator cancelling the surplus | gotcha | 12/15 |
| GE-20260513-74dc72 | casehub-work requires io.casehub.work.runtime.filter in Hibernate scan packages — omitting it causes FilterRule entity-not-found at startup | gotcha | 10/15 |
| GE-20260421-09d636 | EigenTrust: pre-trusted distribution as dangling-node fallback creates 3-cycle non-convergence | gotcha | 11/15 |
| GE-20260421-28c521 | Serializable functional interface enables SerializedLambda reflection to extract generic return type from method reference | technique | 13/15 |
| GE-20260421-473024 | Rebasing a branch onto upstream silently breaks downstream interface implementors in multi-module Maven — CI catches what local tests miss | gotcha | 11/15 |
| GE-20260421-efa107 | Maven -Dexcludes does not suppress Quarkus @QuarkusTest class-loader failures — use Maven profiles instead | gotcha | 11/15 |
| GE-20260422-0ed3e5 | CDI container wiring vs service-loader wiring in large JVM frameworks | architectural | 11/15 |
| GE-20260422-53d0f7 | JPA @EntityListeners can be @ApplicationScoped CDI beans in Quarkus — injection works | technique | 10/15 |
| GE-20260422-70b817 | Span.wrap(SpanContext).makeCurrent() creates OTel trace context in tests without SDK | technique | 10/15 |
| GE-20260422-e48245 | @DefaultBean lives in io.quarkus.arc, not jakarta.enterprise.inject | gotcha | 11/15 |
| GE-20260423-037747 | quarkus.flyway.out-of-order=true required when Testcontainers DB is reused across runs with RYUK disabled | undocumented | 10/15 |
| GE-20260423-29f45a | BeanManager.resolveObserverMethods() for zero-cost startup observer detection in CDI | technique | 11/15 |
| GE-20260423-878486 | quarkus-langchain4j-jlama fails at test bootstrap with 'Unsupported value type: [ALL-UNNAMED]' on Quarkus 3.32+ | gotcha | 10/15 |
| GE-20260423-bcb5b7 | quarkus-work-core registers both LeastLoadedStrategy and ClaimFirstStrategy as @ApplicationScoped CDI beans — injecting WorkerSelectionStrategy interface causes AmbiguousResolutionException | gotcha | 11/15 |
| GE-20260423-c8d8cb | ConcurrentHashMap.computeIfAbsent() + .add() is not atomic with concurrent remove() — futures can be permanently lost | gotcha | 13/15 |
| GE-20260423-daef97 | CDI event.fire() does not deliver to @ObservesAsync observers — fireAsync() required separately | gotcha | 13/15 |
| GE-20260423-fce720 | quarkus-work-core FilterRule JPA entity requires a datasource — modules using in-memory persistence fail startup | gotcha | 11/15 |
| GE-20260424-275fdc | Maven SNAPSHOT jar persists in ~/.m2 when source bumps version — stale annotations cause misleading CDI errors | gotcha | 13/15 |
| GE-20260424-318ef3 | Service unit tests can't go in runtime/src/test/ when service depends on a class in the testing/ module | gotcha | 9/15 |
| GE-20260424-439ccb | JPA unique constraint on a business key blocks delegation chains where multiple records share the same key | gotcha | 10/15 |
| GE-20260424-647a6d | Encode group membership in a string field to avoid a join table — deterministic scoping without schema changes | technique | 10/15 |
| GE-20260424-807b7e | assertj-core not on runtime test classpath in Quarkiverse multi-module — produces misleading compiler error | gotcha | 8/15 |
| GE-20260424-a02588 | CDI @Qualifier + AnnotationLiteral producer for configurable named resource in Quarkus extensions | technique | 12/15 |
| GE-20260424-a55003 | Adding a field to a Java record breaks every positional constructor call silently until compile time | gotcha | 9/15 |
| GE-20260424-e33d79 | Hardcoding a consumer-specific @PersistenceUnit in a generic Quarkus extension silently breaks all other consumers | gotcha | 13/15 |
| GE-20260427-0e7508 | Reactive scope evaluation (scopeGuard wrapping JoinRightInlet) loses left outer facts for 2-source rules | gotcha | 10/15 |
| GE-20260427-226217 | Wrap at store time to add ctx-optional API variants without changing the fire path | technique | 9/15 |
| GE-20260427-23f4a7 | Reflection-based predicate invocation must detect ctx-first vs no-ctx arity to avoid wrong-number-of-arguments | gotcha | 10/15 |
| GE-20260427-c94b12 | Java erasure conflict at specific arity boundaries when adding ctx-optional filter overloads | gotcha | 10/15 |
| GE-20260428-096e90 | JPA FK without CASCADE requires manual child deletion before parent deletion | gotcha | 10/15 |
| GE-20260428-29b30e | Reuse an already-required query to drive a second operation inside REQUIRES_NEW — avoids extra DB round-trips and transaction visibility issues | technique | 9/15 |
| GE-20260428-5c3e93 | REQUIRES_NEW suspends outer transaction — inner JPA queries see pre-commit state | gotcha | 12/15 |
| GE-20260428-6d75d7 | Panache/JPA count methods may return int rather than long — check the actual return type | undocumented | 8/15 |
| GE-20260428-7e57f9 | @QuarkusTest always runs in mock profile — Playwright tests pass while the real application (replay/emulated) is broken | gotcha | 12/15 |
| GE-20260428-b966bd | Vert.x pub/sub fan-out race: mutable completion index overwritten by re-triggered component | gotcha | 10/15 |
| GE-20260428-f075ef | Race-free CompletableFuture per-item pattern for CDI async event tests | technique | 10/15 |
| GE-20260429-101efe | H2 2.4.240 supports UNIQUE NULLS NOT DISTINCT — no sentinel value needed for nullable unique columns | undocumented | 11/15 |
| GE-20260429-177cbe | Map.of() / Map.ofEntries() throw NPE on get(null), not return null | gotcha | 10/15 |
| GE-20260429-21e6cf | Quarkus: JPA entity in a dependency artifact forces datasource config on ALL downstream consumers | gotcha | 11/15 |
| GE-20260429-42fb02 | Bayesian Beta trust score returns 0.5 for no evidence, not 1.0 | gotcha | 9/15 |
| GE-20260429-61810f | JPA findByActorIdAndTypeAndKey(nonGlobalType, null) silently queries GLOBAL rows | gotcha | 10/15 |
| GE-20260429-68ee24 | @ConsumeEvent handler silently deadlocks if .join() is called without blocking = true | gotcha | 11/15 |
| GE-20260429-a79d0e | @Alternative @Priority(N) in Quarkus CDI auto-activates without quarkus.arc.selected-alternatives config | technique | 9/15 |
| GE-20260429-ede58e | quarkus.flyway.migrate-at-start is build-time fixed — test application.properties cannot override a jar's microprofile-config.properties value | gotcha | 9/15 |
| GE-20260429-f17b24 | Recency decay tests silently pass wrong assertion when attestation.occurredAt is null | gotcha | 8/15 |
| GE-20260430-0042ff | Transitive SNAPSHOT dependencies unreliable on GitHub Packages — explicit dep required | gotcha | 11/15 |
| GE-20260430-3275b1 | GitHub Packages SNAPSHOT CI timing race — downstream fails before upstream publishes | gotcha | 12/15 |
| GE-20260430-84bef2 | serverlessworkflow sdk-java: WorkflowExecutionListener exceptions are silently swallowed as suppressed exceptions — listener appears not to have fired | gotcha | 9/15 |
| GE-20260430-b015f5 | quarkus-mcp-server silently drops @Tool on methods with public same-name overloads | undocumented | 13/15 |
| GE-20260501-56e179 | ThreadLocal set on calling thread is invisible inside CompletableFuture.supplyAsync() | gotcha | 12/15 |
| GE-20260501-697d3e | Quarkus identity-tokenised repository query returns empty when tokeniseForQuery omitted on new method | gotcha | 11/15 |
| GE-20260501-76cc3c | IntelliJ ide_refactor_rename with relatedRenamingStrategy:none renames one overload precisely — declaration and internal call sites updated, sibling overloads untouched | technique | 10/15 |
| GE-20260501-ab68c1 | Hibernate persistAndFlush() flushes ALL tracked entities — @Version entity loaded read-only causes OCC | gotcha | 10/15 |
| GE-20260501-b1874b | Test CDI @Inject fields in plain unit tests by making them package-private and setting directly | technique | 10/15 |
| GE-20260501-b88737 | Parallel SPI interfaces in api/ and runtime/ modules diverge silently — no compile error, no usage | gotcha | 10/15 |
| GE-20260501-b89a0d | Use '*' sentinel string instead of NULL for 'applies to all' in scoped fields | technique | 10/15 |
| GE-20260501-e13ed0 | Maven mvn test in a child module silently skips sibling example/integration modules — need mvn install from root | gotcha | 9/15 |
| GE-20260504-104371 | @ConfigProperty fields are null when @ApplicationScoped bean is instantiated with new outside CDI | gotcha | 10/15 |
| GE-20260504-5b9269 | Nested Collectors.groupingBy produces O(M) multi-key grouping without re-streaming | technique | 10/15 |
| GE-20260505-43a73b | Mockito `thenReturn(stream)` exhausts CDI Instance<T> mock on second providerFor() call | gotcha | 10/15 |
| GE-20260505-c07ffa | Testing fail-closed config in @QuarkusTest using @TestProfile with blank-string override | technique | 9/15 |
| GE-20260505-da346d | @ApplicationScoped CDI beans are always-active in Quarkus — safe to call from any thread | undocumented | 8/15 |
| GE-20260505-e89194 | PlayerState refactor leaves supply=0 — silently blocks all TrainIntent processing | gotcha | 10/15 |
| GE-20260508-3a77c5 | Quarkus multi-module: mvn compile fails with NoSuchFileException when api/ submodule has no sources yet | gotcha | 12/15 |
| GE-20260508-b4c9b4 | quarkus-rest does not include Bean Validation — @NotBlank/@Valid silently ignored without quarkus-hibernate-validator | gotcha | 11/15 |
| GE-20260508-ce2285 | UUID-suffix business keys in @QuarkusTest to prevent H2 in-memory shared-state conflicts | technique | 11/15 |
| GE-20260511-0b3fa2 | Quarkus BOM manages mockito-junit-jupiter — explicit version pin silently shadows it | undocumented | 9/15 |
| GE-20260511-2b3d3e | Express trust-phase logic as methods on the routing policy value object, not the router | technique | 9/15 |
| GE-20260511-5be2d2 | Maven -rf resume uses stale .m2 jar from failed earlier module — causes impossible compilation errors | gotcha | 12/15 |
| GE-20260511-ce1c9d | Java package move breaks wildcard imports and same-package implicit imports — two silent failures | gotcha | 10/15 |
| GE-20260512-0fe012 | CDI fireAsync() inside @Transactional dispatches immediately — observer can run before the triggering transaction commits | gotcha | 12/15 |
| GE-20260512-1fa51e | @Scheduled interval without $ prefix silently uses literal string as duration — fires at wrong frequency | gotcha | 11/15 |
| GE-20260512-2c2eff | Non-ANSI SQL types in Flyway migrations pass H2 tests silently but fail on PostgreSQL at deployment | gotcha | 13/15 |
| GE-20260512-47f92e | quarkus-junit5 is a relocation stub since Quarkus 3.31 — quarkus-junit is the real artifact | gotcha | 10/15 |
| GE-20260512-493c90 | @QuarkusTest classes named *IT.java silently report 0 tests — maven-failsafe collects them instead of surefire | gotcha | 12/15 |
| GE-20260512-50b394 | Use @TestTransaction + unique identifiers to prevent @Scheduled interference in Quarkus tests | technique | 11/15 |
| GE-20260512-523f68 | Quarkus dev mode hot-reload silently breaks WebSocket endpoint registration — full restart required | gotcha | 10/15 |
| GE-20260512-552405 | @ConfigMapping interface methods without Javadoc cause a compile error — not a runtime warning | gotcha | 11/15 |
| GE-20260512-66d997 | Panache static methods bypass CDI @Alternative stores — returns empty results silently | gotcha | 12/15 |
| GE-20260512-67b3b5 | Panache find() alias-prefixed field names return empty results silently — bare field names required | gotcha | 12/15 |
| GE-20260512-6887c9 | @ObservesAsync + @Transactional on the same method is unreliable — delegate transactional logic to a separate bean | gotcha | 11/15 |
| GE-20260512-6d0c2b | BroadcastProcessor.onNext() throws BackPressureFailure when no subscribers are registered | gotcha | 10/15 |
| GE-20260512-7720ab | H2-reserved words as column names pass PostgreSQL but fail silently in H2 test mode | gotcha | 11/15 |
| GE-20260512-9f4de6 | Java class implementing both factory and product interfaces causes NPE when null sentinel calls shared constructor | gotcha | 9/15 |
| GE-20260512-a09bd3 | Enforce blocking/reactive SPI method parity with a reflection test — silent drift causes downstream compile failures | technique | 10/15 |
| GE-20260512-a3838e | Transitive hibernate-reactive-panache on classpath causes H2 test startup failure — disable reactive datasource in test config | gotcha | 12/15 |
| GE-20260512-a9ad9f | Raw ExecutorService drops CDI context — @Transactional silently broken on background threads | gotcha | 11/15 |
| GE-20260512-b3f32a | @IfBuildProperty/@UnlessBuildProperty evaluated at augmentation only — QuarkusTestProfile properties have no effect on bean activation | gotcha | 13/15 |
| GE-20260512-c246b0 | Test Quarkus CDI SPI implementations with @Alternative static inner classes — Mockito cannot be injected as CDI beans | technique | 11/15 |
| GE-20260512-c30f52 | @QuarkusIntegrationTest in the runtime module causes class loading failures — separate integration-tests/ module required | gotcha | 11/15 |
| GE-20260512-e3e525 | OCC + policyTriggered flag for M-of-N threshold completion — prevents duplicate trigger under READ COMMITTED | technique | 12/15 |
| GE-20260512-e552f7 | @ApplicationScoped bean state persists across @QuarkusTest classes — tests pass in isolation but fail in suite | gotcha | 12/15 |
| GE-20260512-ea776c | Quarkus named persistence units silently skip schema generation — explicit config required per named PU | gotcha | 12/15 |
| GE-20260513-3c1a03 | @TestSecurity silently ignored on @QuarkusTest classes that never touch HTTP | gotcha | 11/15 |
| GE-20260513-4c4205 | Use AtomicInteger call counter in Supplier<String> to distinguish SSE events by content in tests | technique | 10/15 |
| GE-20260513-a49d06 | CDI this.method() call bypasses @Transactional proxy — annotation silently dead on delegating overloads | gotcha | 12/15 |
| GE-20260513-b15933 | @ObservesAsync CDI events are silently not delivered in @QuarkusTest — call observer directly | gotcha | 11/15 |
| GE-20260513-b9df01 | Prove a Java interface default method via anonymous implementation test — the compiler error is the RED state | technique | 10/15 |
| GE-20260513-e04f26 | Store configuration on the runtime entity to eliminate a parallel callback registry | architectural | 10/15 |
| GE-20260514-056bc5 | Java 21 switch expression over enum gives compiler-enforced exhaustiveness for type dispatch | technique | 9/15 |
| GE-20260514-36f3ef | Early-return overwrite branches must explicitly set every new entity field — the normal path won't run for them | gotcha | 10/15 |
| GE-20260514-421a6e | ConcurrentHashMap.newKeySet().add() provides atomic idempotent registration without explicit locks | technique | 10/15 |
| GE-20260514-477d2f | Hibernate 6 SessionFactoryObserverForNamedQueryValidation throws at boot for schema-drifted JARs — quarkus property overrides don't suppress it | gotcha | 11/15 |
| GE-20260514-636916 | Flyway migration numbering: always verify existing files before naming — prior sessions may have added higher-numbered migrations | gotcha | 9/15 |
| GE-20260514-83ee13 | @DefaultBean in Quarkus is io.quarkus.arc.DefaultBean, not jakarta.enterprise.inject | gotcha | 9/15 |
| GE-20260514-875f82 | Quarkus extension testing module creates circular Maven dependency — InMemory stores unavailable in runtime unit tests | gotcha | 9/15 |
| GE-20260514-e340ee | Evaluate a JQ template against an external map by constructing a temporary CaseContextImpl | technique | 9/15 |
| GE-20260514-e5797b | CHECK constraint tying discriminator to key column nullity makes schema self-enforcing | technique | 11/15 |
| GE-20260515-6e8205 | Three-tier Maven module structure — api/common/runtime | convention | 12/15 |
| GE-20260515-70021c | Always scope Maven commands to a specific module with -pl | technique | 9/15 |
| GE-20260515-99cf39 | Config-driven @Produces @DefaultBean for engine-internal strategy selection with consumer override | technique | 11/15 |
| GE-20260515-c272d2 | Quartz job store: RAM store for stateless scheduling | convention | 10/15 |
| GE-20260515-cd1653 | Testcontainers with Podman: set DOCKER_HOST to Podman socket — no docker binary needed | gotcha | 10/15 |
| GE-20260515-da8abd | Maven submodule folder names — short, no repo-name prefix | convention | 9/15 |
| GE-20260515-ed10ee | Awaitility untilAsserted gives weaker guarantee than during for exact async event counts | gotcha | 13/15 |
| GE-20260515-fd3156 | @DefaultBean on @Produces method makes the produced bean default — placing it on the class does not | gotcha | 13/15 |
| GE-20260515-ffde26 | Optional Quarkus features: Jandex library module pattern | convention | 12/15 |
| GE-20260516-2805b7 | Abstract superclasses indexed by Jandex are treated as CDI bean candidates and fail deployment | gotcha | 9/15 |
| GE-20260516-3a27dc | Maven surefire profile without combine.self="override" silently skips tagged tests — Tests run: 0, BUILD SUCCESS | gotcha | 13/15 |
| GE-20260516-4bf0dc | quarkus.arc.exclude-types does not gate JAX-RS @Path resources — REST scanner is independent of CDI | gotcha | 12/15 |
| GE-20260516-8375d5 | A jar with application.properties at its root causes Quarkus to scan all its classes as an application archive | gotcha | 12/15 |
| GE-20260516-e137f6 | QuarkusTestProfile.getConfigOverrides() replaces %test.-prefixed config entirely for that profile | technique | 10/15 |
| GE-20260517-0823c8 | Cross-repo TDD: downstream repo compiles against installed JAR, not source — mvn install required between repos | gotcha | 12/15 |
| GE-20260517-11dd6b | IllegalArgumentException catch around UUID.fromString + downstream call swallows unrelated errors | gotcha | 11/15 |
| GE-20260517-5879a9 | ChannelGateway.receiveHumanMessage() passes correlationId=null — Commitment auto-state-machine never fires for human responses | gotcha | 13/15 |
| GE-20260517-5b8e78 | casehub-qhorus core services (MessageService, CommitmentService, ChannelService, ChannelGateway) are CDI-injectable despite only being documented as MCP tools | undocumented | 12/15 |
| GE-20260517-5de55b | MessageService.send() auto-opens qhorus Commitment when type=COMMAND and correlationId is non-null | undocumented | 11/15 |
| GE-20260517-66d611 | Jackson ObjectMapperCustomizer mixin adds @JsonTypeInfo to sealed interface without polluting pure-Java api/ module | technique | 10/15 |
| GE-20260517-712fe5 | Use `@ApplicationScoped` capture bean with `CountDownLatch` to test `@ObservesAsync` CDI events in `@QuarkusTest` | technique | 11/15 |
| GE-20260517-7471c7 | Java HttpClient silently returns empty result for file:// URLs | gotcha | 11/15 |
| GE-20260517-8d62e3 | casehub-qhorus: tools.sendMessage("handoff") throws IllegalArgumentException when target is null | gotcha | 10/15 |
| GE-20260517-9006f7 | `@DefaultBean @ApplicationScoped` blocking bridge for reactive SPI in `@QuarkusTest` — no CDI ambiguity, no production impact | technique | 9/15 |
| GE-20260517-9181a6 | Per-entity qhorus channels as correlation mechanism when receiveHumanMessage() loses correlationId | technique | 11/15 |
| GE-20260517-92a95d | WorkItemCreateRequest record fields expanded in casehub-work 0.2-SNAPSHOT — parentId (UUID) and labels (List<String>) added | gotcha | 9/15 |
| GE-20260517-9e571a | @Typed required when CDI bean implements a framework-owned interface to prevent AmbiguousResolutionException | gotcha | 10/15 |
| GE-20260517-a6d608 | DefaultBean @ApplicationScoped + MicroProfile Config @ConfigProperty enables zero-config SPI with deployment-level overrides | technique | 11/15 |
| GE-20260517-aaf0a7 | List.getLast() — O(1) last-element access via Java 21 SequencedCollection | technique | 10/15 |
| GE-20260517-da2a42 | casehub-work IllegalStateExceptionMapper silently maps IllegalStateException to HTTP 409 | gotcha | 9/15 |
| GE-20260517-e10a0f | casehub-qhorus: after HANDOFF, findByCorrelationId returns the child OPEN commitment, not the parent DELEGATED | gotcha | 10/15 |
| GE-20260517-e78ae8 | JPA entity returned from @Transactional method is detached — field mutations silently lost | gotcha | 13/15 |
| GE-20260517-f28d15 | qhorus InboundNormaliser SPI is application-wide — domain-specific normaliser misclassifies messages on unrelated channels | gotcha | 10/15 |
| GE-20260517-f31786 | `event.fireAsync()` returns `CompletionStage<Event<T>>` not `CompletionStage<Void>` — Mutiny bridge needs `.replaceWith()` | gotcha | 9/15 |
| GE-20260521-3ce7ca | @Alternative @Priority(1) from an external JAR does not override a non-alternative bean in Quarkus — needs exclude-types + selected-alternatives | gotcha | 11/15 |
| GE-20260521-4de4f1 | QuarkusTestProfile.getEnabledAlternatives() replaces quarkus.arc.selected-alternatives entirely — does not append | gotcha | 9/15 |
| GE-20260420-1d1452 | @NamedQuery on entity classes validates JPQL at Hibernate startup — typos fail at boot not at query time | technique | 9/15 |
| GE-20260420-86180e | em.merge() + em.remove() on JOINED inheritance entity throws OptimisticLockException from wrong EntityManager context | gotcha | 12/15 |
| GE-20260420-d99177 | @QuarkusTest classes sharing the same H2 in-memory JDBC URL contaminate each other's data | gotcha | 10/15 |
| GE-20260424-883890 | Quarkus JAX-RS duplicate endpoint error when an interrupted agent leaves a stale resource file | gotcha | 8/15 |
| GE-20260427-543663 | @Produces @DefaultBean for library-level overridable CDI defaults without @Alternative | technique | 11/15 |
| GE-20260427-59ea5d | Flyway version collision when optional Quarkus module shares classpath with runtime module | gotcha | 12/15 |
| GE-20260427-893862 | @Observes(during = AFTER_SUCCESS) for post-commit side effects that must not fire on rollback | technique | 12/15 |
| GE-20260501-0586a4 | Awaitility during() asserts a count is stable — prevents false-pass when concurrent events arrive just after the condition is met | technique | 10/15 |
| GE-20260501-4c94b8 | Vert.x Mutiny PgPool.getConnection() returns SqlConnection wrapper — casting to PgConnection throws ClassCastException | gotcha | 13/15 |
| GE-20260501-884024 | @Observes(during = AFTER_SUCCESS) CDI observer silently does not fire when no JTA transaction is active | gotcha | 11/15 |
| GE-20260501-9de50b | @ObservesAsync events from one @QuarkusTest method leak into the next via @BeforeEach clear() | gotcha | 12/15 |
| GE-20260513-4f26a7 | @DefaultBean + plain @ApplicationScoped enables CDI layer displacement without config switches or @Alternative @Priority | technique | 10/15 |
| GE-20260521-3ce7ca | @Alternative @Priority(1) from an external JAR does not override a non-alternative bean in Quarkus — needs exclude-types + selected-alternatives | gotcha | 11/15 |
| GE-20260521-4de4f1 | QuarkusTestProfile.getEnabledAlternatives() replaces quarkus.arc.selected-alternatives entirely — does not append | gotcha | 9/15 |
| GE-20260521-3ce7ca | @Alternative @Priority(1) from an external JAR does not override a non-alternative bean in Quarkus — needs exclude-types + selected-alternatives | gotcha | 11/15 |
| GE-20260521-a5e71b | Panache.withTransaction(() -> ...) silently routes to default PU even when consumer has only a named datasource | gotcha | 11/15 |
| GE-20260521-3e030b | mvn test-compile -pl runtime succeeds but test runtime fails with NoClassDefFoundError after moving types to api module — installed jar is stale | gotcha | 10/15 |
| GE-20260521-981f62 | SC2 replay PlayerStats events fire every ~10 seconds, not every game tick — GT mineral readings are stale | gotcha | 9/15 |
| GE-20260521-f50602 | quarkus-oidc: discovery-disabled requires jwks-path or introspection-path | gotcha | 9/15 |
| GE-20260521-8b39bd | ArtifactResultBuildItem lives in io.quarkus.deployment.pkg.builditem, not io.quarkus.deployment.builditem | gotcha | 9/15 |
| GE-20260521-47ab45 | Plain-Java Flyway contract test picks up src/test/resources SQL files when scanning production classpath location | gotcha | 9/15 |
| GE-20260521-0278e2 | Stale target/test-classes from mid-session file moves cause spurious Flyway duplicate-version errors | gotcha | 8/15 |
| GE-20260521-977e3e | Void @BuildStep in Quarkus extension is silently elided unless anchored with @Produce(ArtifactResultBuildItem.class) | undocumented | 11/15 |
| GE-20260521-0278e2 | Stale target/test-classes from mid-session file moves cause spurious Flyway duplicate-version errors | gotcha | 8/15 |
| GE-20260521-debce2 | Test @RequestScoped CDI beans directly with @InjectMock + manual Arc request context — no HTTP layer needed | technique | 9/15 |
| GE-20260521-c04e27 | Java Map/Set class fields declared without initializer silently NPE on first use | gotcha | 11/15 |
| GE-20260521-537d58 | Flyway plain-Java schema test: specify all real locations instead of manually bootstrapping dependency tables | technique | 8/15 |
| GE-20260521-0e0122 | @Transactional(REQUIRES_NEW) retry inside same bean is a dead retry — poisoned transaction cannot restart | gotcha | 11/15 |
| GE-20260521-998034 | Multi-catch with exception subclass is a compile error — OptimisticLockException | PersistenceException is illegal | gotcha | 10/15 |
| GE-20260521-45e61c | casehub-connectors-core TwilioSmsConnector and WhatsAppConnector fail CDI validation in JDBC-only test environments | gotcha | 10/15 |
| GE-20260521-1e95dc | Static test capture list in @ObservesAsync @Mock bean is a data race with the test thread | gotcha | 9/15 |
| GE-20260521-a92d07 | Quarkus extensions using application.properties for defaults ARE overridable — microprofile-config.properties is not | undocumented | 10/15 |
| GE-20260521-a92d07 | Quarkus extensions using application.properties for defaults ARE overridable — microprofile-config.properties is not | undocumented | 10/15 |
| GE-20260521-4fa9cf | IntelliJ VFS refresh silently reverts working-tree file changes after git rebase -i | gotcha | 10/15 |
| GE-20260511-ce1c9d | Java package move breaks wildcard imports and same-package implicit imports — two silent failures | gotcha | 10/15 |
| GE-20260522-f0d1ec | SC2EGSet ToonPlayerDescMap userID is not playerID-1 — game event filter silently returns 0 results | gotcha | 10/15 |
| GE-20260522-eccbde | SC2 replay abilLink IDs are patch-specific — same binary protocol, different ability IDs across SC2 versions | gotcha | 12/15 |
| GE-20260522-a575c3 | Range-bounded modal algorithm for empirical calibration of simulation timing constants from paired event streams | technique | 11/15 |
| GE-20260522-27d097 | SC2 unit training times are integer game loops — the community formula (seconds × 22.4) gives wrong values | undocumented | 11/15 |
| GE-20260522-a69fa1 | Java String.matches() anchors the full string — not a substring search | gotcha | 9/15 |
| GE-20260522-1bc491 | Quarkus @Blocking SSE endpoint auto-wraps Multi<String> items — manual 'data: ' prefix produces double-frame | gotcha | 13/15 |
| GE-20260522-daca26 | Mutiny MultiEmitter.emit() from virtual thread does not flush SSE frames to browser in @Blocking Quarkus endpoint | gotcha | 12/15 |
| GE-20260522-2a4009 | onTermination() on inner Multi in Mutiny concatenation does not fire when outer Multi is cancelled during first stream | gotcha | 11/15 |
| GE-20260522-567cc5 | InMemoryChannelStore.put() auto-assigns UUID — test assertions against explicit channelUuid fail silently | gotcha | 8/15 |
| GE-20260522-adb5cd | Moving @ApplicationScoped bean from Quarkus app module to library JAR silently breaks CDI discovery | gotcha | 8/15 |
| GE-20260522-5685ba | Synchronous CDI Event.fire() in @Observes StartupEvent propagates observer exceptions — can abort Quarkus startup | gotcha | 10/15 |
| GE-20260522-831b53 | Unit test @Observes StartupEvent handlers via package-private method + mocks — avoids @QuarkusTest transaction visibility issues | technique | 10/15 |
| GE-20260522-945518 | JPQL LIKE prefix query treats _ as wildcard — byNamePrefix("case_123") matches "case-123/work" | gotcha | 11/15 |
| GE-20260522-945518 | JPQL LIKE prefix query treats _ as wildcard — byNamePrefix("case_123") matches "case-123/work" | gotcha | 11/15 |
| GE-20260522-5685ba | Synchronous CDI Event.fire() in @Observes StartupEvent propagates observer exceptions — can abort Quarkus startup | gotcha | 10/15 |
| GE-20260522-831b53 | Unit test @Observes StartupEvent handlers via package-private method + mocks — avoids @QuarkusTest transaction visibility issues | technique | 10/15 |
| GE-20260522-99b6a0 | @ApplicationScoped CDI proxy swallows field writes — use @Singleton for test doubles needing direct field access | gotcha | 12/15 |
| GE-20260522-bc642c | ArrayList unsafe for @ObservesAsync test captures — @ObservesAsync dispatches on managed executor thread, not test thread | gotcha | 10/15 |
| GE-20260522-2664b9 | @QuarkusComponentTest silently auto-stubs external beans — use value[] to wire real instances | undocumented | 10/15 |
| GE-20260522-3e2589 | LangChain4j ChatModel cannot be stubbed as a lambda — override doChat(ChatRequest) not chat(ChatRequest) | gotcha | 8/15 |
| GE-20260522-98b286 | ConcurrentHashMap.remove(key, value) uses equals() — reflexive equality on mutable list values creates TOCTOU window | gotcha | 11/15 |
| GE-20260522-6c22a3 | ConcurrentHashMap.computeIfPresent returning null atomically removes the map entry — eliminates TOCTOU in prune-if-empty patterns | technique | 12/15 |
| GE-20260522-1bc491 | Quarkus @Blocking SSE endpoint auto-wraps Multi<String> items — manual 'data: ' prefix produces double-frame | gotcha | 13/15 |
| GE-20260522-0d8d9e | JavaMethod.isSynthetic() does not exist in ArchUnit 1.4.1 — filter by PUBLIC modifier only | gotcha | 9/15 |
| GE-20260522-05f4f1 | ArchUnit rules pass silently when no classes match the that() predicate — vacuous green | gotcha | 10/15 |
| GE-20260522-aa4ff0 | ArchUnit cross-class ArchCondition: capture JavaClasses in outer scope to look up related classes inside check() | technique | 9/15 |
| GE-20260522-3fce33 | Fluent DSL builder using List.set() instead of List.add() silently discards all but the last chained call | gotcha | 9/15 |
| GE-20260522-5ff0b2 | Runnable switch expression pattern gives compile-time exhaustiveness for void dispatch over sealed interfaces in Java 21 | technique | 10/15 |
| GE-20260522-44bbf3 | Uncaught RuntimeException in @Transactional loop rolls back all iterations — silent infinite retry on scheduled jobs | gotcha | 11/15 |
| GE-20260522-e6eb70 | Maven 'cannot access' compile error from peer-repo deleted class — no direct import | gotcha | 10/15 |
| GE-20260522-8df6a6 | Panache MongoDB list() JPQL-style query string is unvalidated — use Filters.in() for $in queries | gotcha | 9/15 |
| GE-20260522-483b67 | Use a compound natural key string as @BsonId to eliminate the MongoDB unique index and get upsert-by-identity for free | technique | 8/15 |
| GE-20260522-e570ee | @Startup @ApplicationScoped + @PostConstruct is the correct pattern for idempotent MongoDB index creation in Quarkus | technique | 9/15 |
| GE-20260522-99d52d | Java 21 pattern-matching switch does not match null with default — NPE without explicit case null arm | gotcha | 11/15 |
| GE-20260522-a87fd7 | Path.parent() returns null for single-segment paths — root scope silently excluded from ancestor walk | gotcha | 12/15 |
| GE-20260522-ac6b1d | Removing a @ConfigMapping method — grep ALL application.properties including integration-tests/ or dead keys survive | gotcha | 10/15 |
| GE-20260522-f63c9f | REQUIRES_NEW commits persist across @TestTransaction rollback — cross-test correlationId contamination in cross-channel ledger queries | gotcha | 13/15 |
| GE-20260522-259812 | Pass a plain record (not JPA entities) across REQUIRES_NEW boundary to eliminate LazyInitializationException | technique | 12/15 |
| GE-20260522-672965 | @JsonInclude and @Nullable cannot annotate records in a framework-free api module — Jackson not on classpath | gotcha | 10/15 |
| GE-20260523-54f02a | quarkus.arc.exclude-types on a non-indexed JAR triggers full JAR scan — activating beans instead of suppressing them | gotcha | 13/15 |
| GE-20260523-afab1d | @ApplicationScoped bean present in JAR bytecode is invisible to Quarkus ARC without a Jandex index | undocumented | 10/15 |
| GE-20260523-c2cca8 | Quartz 'Unable to create Scheduler / Cron expression contains 5 parts' caused by dormant @Scheduled bean becoming active | gotcha | 13/15 |
| GE-20260523-20046c | %prod.quarkus.index-dependency limits JAR indexing to production augmentation — prevents @QuarkusTest CDI side-effects | technique | 10/15 |
| GE-20260523-60365e | Quarkus application module quarkus:build fails CDI validation even when all @QuarkusTests pass — test-scoped deps absent from production classpath | gotcha | 12/15 |
| GE-20260523-51620a | Removed SNAPSHOT API method compiles locally against stale cached jar but fails on CI where fresh SNAPSHOT is resolved | gotcha | 11/15 |
| GE-20260523-53430a | Quarkus Arc resolves CDI cycles between @ApplicationScoped beans via client proxies — even with constructor injection | gotcha | 12/15 |
| GE-20260523-fc50d0 | Unified lazy Supplier combines instance capability tags + synthetic role tag to make ACL checks work for both registered and external senders | technique | 11/15 |
| GE-20260523-fc29ea | Stale qhorus local snapshot causes TABLE NOT FOUND in consuming project @QuarkusTest — schema-generation-strategy mismatch hides root cause | gotcha | 10/15 |
| GE-20260523-7fcea7 | ArchUnit JavaParameterizedType is guaranteed to have ≥1 type argument — isEmpty() guard is dead code | gotcha | 9/15 |
| GE-20260523-0ecc24 | Detect JCA signing algorithm from raw X.509/PKCS8 key bytes via trial-load — no ASN.1 parsing needed | technique | 11/15 |
| GE-20260523-45d97e | @TestTransaction wraps each test in a rolled-back transaction — ledger/audit writes committed during the test become invisible to subsequent queries within the same test | gotcha | 10/15 |
| GE-20260523-722840 | Test that an ArchUnit rule catches a violation using rule.evaluate().hasViolation() — not rule.check() | technique | 9/15 |
| GE-20260523-5b90bf | Maven Surefire -Dtest=: '+' separator silently fails — error says 'No tests matching pattern' | gotcha | 10/15 |
| GE-20260523-80cc31 | Synchronous exceptions thrown inside Mutiny flatMap suppliers are wrapped as failed Uni — works correctly including from Optional.ifPresent() | technique | 10/15 |
| GE-20260523-bd68ba | @ObservesAsync CDI handlers run without the caller's OTel span — traceId silently null on async thread | gotcha | 8/15 |
| GE-20260523-06e8b6 | Panache PanacheEntity.list(query) ignores query limit — loads all rows into heap before Java-side truncation | gotcha | 12/15 |
| GE-20260523-fa7407 | CapabilityHealth probe SPI: ProbeContext.taskDomain ≠ capabilityTag — conflating them silently disables EpistemicallyWeak | gotcha | 8/15 |
| GE-20260523-de55e8 | @ApplicationScoped CDI proxy silently returns empty/null for direct field access — only method calls dispatch to the real bean | gotcha | 12/15 |
| GE-20260523-fc1fe7 | Quarkus bytecode enhancement changes @Entity public fields to protected in test classloader — direct access from non-subclass causes IllegalAccessError | gotcha | 12/15 |
| GE-20260524-cf232c | Quarkus CDI validation fails with reactive service beans from transitive deps unless quarkus.datasource.reactive=false is explicit | gotcha | 10/15 |
| GE-20260524-2b587e | quarkus.arc.selected-alternatives does not activate @Alternative beans during quarkus:build | gotcha | 13/15 |
| GE-20260524-baae14 | Maven BOM scope inheritance: omitting scope in child pom does NOT override parent BOM's test scope | gotcha | 9/15 |
| GE-20260524-122018 | Maven parent POM bootstrap in CI: project's own pom needs <repositories> to resolve the parent | gotcha | 11/15 |
| GE-20260524-d75218 | CDI @Alternative bypass for quarkus:build: non-@Alternative subclass in app module | technique | 13/15 |
| GE-20260524-c1e573 | quarkus.arc.exclude-types silently fails for beans registered by a Quarkus extension | gotcha | 10/15 |
| GE-20260525-a8c35a | SC2 building-type mapper that aliases addon names to parent type silently contaminates calibration modal values | gotcha | 12/15 |
| GE-20260525-1a1a7f | SC2 building construction time calibration requires no command matching — UnitInit/UnitDone tracker events give exact T_real directly | technique | 9/15 |
| GE-20260525-fd4868 | LangChain4j 1.x: ChatLanguageModel renamed to ChatModel; chat() replaced by doChat() as extension point | breaking | 12/15 |
| GE-20260525-80e370 | LangChain4j 1.x UserMessage: text accessor is singleText(), not text() | gotcha | 10/15 |
| GE-20260525-606069 | YAML string values with special chars produce invalid YAML unless single-quoted | gotcha | 9/15 |
| GE-20260525-c24dbe | Java records have deterministic toString() — use SHA-256(record.toString()) for cache-invalidation hashes | technique | 9/15 |
| GE-20260525-d5b5eb | JQ `to_entries | select(expr)` silently fails — select tests the whole array, not individual elements; use `to_entries[]` to iterate | gotcha | 12/15 |
| GE-20260525-6f8b88 | Calling startCase().toCompletableFuture().join() inside @Transactional while holding an Agroal connection causes connection-pool deadlock under JPA engine persistence | gotcha | 13/15 |
| GE-20260525-4e0b24 | Java method references from different call sites produce distinct JVM objects — IdentityHashMap keyed by accessor fails across rules | gotcha | 10/15 |
| GE-20260525-8c0ba2 | AtomicInteger refcount + record CTX re-application removes per-unit tracking for pub/sub adapter cleanup | technique | 9/15 |
| GE-20260525-531f36 | Google-style test method naming: subject_state with one underscore, lowerCamelCase components | convention | 8/15 |
| GE-20260525-65a5c1 | LOG.debugf on high-frequency CDI observer early-return paths floods logs and buries the events you care about | gotcha | 10/15 |
| GE-20260525-00cbde | Remove JAX-RS coupling from @ApplicationScoped service beans using inner static domain exception classes | technique | 9/15 |
| GE-20260525-c942c0 | @Transactional on a coordinator writing to two Quarkus datasources attempts XA — H2 rejects it with a misleading connection error | gotcha | 11/15 |
| GE-20260525-56c580 | Freezing simulation entities mid-test by setting movement target to current position only works if the movement system does not remove targets on arrival | technique | 9/15 |
| GE-20260525-c01bb4 | String.equals(null) is null-safe (returns false) — NPE comes from the receiver, not the argument | gotcha | 9/15 |
| GE-20260525-55d8f6 | Mutiny idiom for synchronous delegation: invoke(delegate::method).replaceWithVoid(), not call-then-return-voidItem | technique | 9/15 |
| GE-20260525-a8bd9a | quarkus-langchain4j AiServicesProcessor throws 'Duplicate key null' when -parameters javac flag is missing | gotcha | 12/15 |
| GE-20260525-99837c | PostgreSQL UNIQUE constraint creates an implicit B-tree index usable for prefix scans — no separate CREATE INDEX needed | undocumented | 11/15 |
| GE-20260526-fa0e3e | CasePlanModel.getPlanItemByBindingName() silently excludes terminal PlanItems — completed bindings always re-dispatch | undocumented | 10/15 |
| GE-20260526-a5bbd2 | LedgerEntry.attach() sets supplement.ledgerEntry = this — bidirectional back-reference handled automatically | undocumented | 9/15 |
| GE-20260526-5247f2 | ChannelService.create() does not register the channel in ChannelGateway — fanOut() silently does nothing | gotcha | 10/15 |
| GE-20260526-f8e3bf | MessageService.pollAfter(channelId, 0L, limit) returns all messages — afterId=0 matches all stored IDs | undocumented | 8/15 |
| GE-20260526-3c8553 | @WithSession CDI interceptor swallows synchronous throws — failures propagate via Uni, not caller stack | gotcha | 8/15 |
| GE-20260526-399a43 | quarkus-rest (RESTEasy Reactive) + JDBC Panache requires @Blocking on resource classes — tests pass without it, production degrades silently | gotcha | 12/15 |
| GE-20260526-cacddb | UniAsserter.assertFailedWith has a Consumer<Throwable> overload for message assertion | technique | 9/15 |
| GE-20260526-a08a81 | Quarkus MicroProfile REST Client throws WebApplicationException on non-2xx when return type is Response | gotcha | 14/15 |
| GE-20260526-5a7d46 | jakarta.ws.rs.core.Response does not implement AutoCloseable — try-with-resources fails to compile | gotcha | 10/15 |
| GE-20260526-286ac7 | Use QuarkusTestResourceLifecycleManager to inject WireMock dynamic port before REST client configuration | technique | 9/15 |
| GE-20260526-43a51d | Maven incremental compile silently passes after changing a record's component count in an installed jar | gotcha | 12/15 |
| GE-20260526-08e14c | JPQL atomic increment (UPDATE SET count = count + 1) is simpler than @Version OCC for single-counter atomicity | technique | 11/15 |
| GE-20260526-e21a7c | JPA @PrePersist enrichers can be made idempotent by null-guarding existing field values | undocumented | 9/15 |
| GE-20260526-bfc589 | REST Assured Instant equality fails intermittently — Jackson and Instant.toString() diverge on sub-second precision | technique | 11/15 |
| GE-20260526-1653dc | @All List<T> in Quarkus/ArC gives testable multi-bean injection without Instance<T> | technique | 12/15 |
| GE-20260527-714661 | PostgreSQL LISTEN/NOTIFY @QuarkusTest: subscribe to unfiltered stream to confirm channel active before asserting on filtered results | technique | 11/15 |
| GE-20260522-daca26 | Mutiny MultiEmitter.emit() from Vert.x I/O thread silently drops SSE frames in @Blocking Quarkus endpoint | gotcha | 12/15 |
| GE-20260527-8c3ff5 | Merging two transformToUniAndConcatenate Mutiny streams allows concurrent DB fetches — duplicate SSE frames delivered | gotcha | 12/15 |
| GE-20260527-cad5ba | Place fireAsync() before internal dispatch to decouple delivery paths in @Transactional methods | technique | 11/15 |
| GE-20260423-daef97 | CDI event.fire() does not deliver to @ObservesAsync observers — fireAsync() required separately | gotcha | 13/15 |
| GE-20260528-74914d | @Blocking rejected on @ApplicationScoped CDI bean methods returning Uni — only valid on framework entrypoints | gotcha | 13/15 |
| GE-20260528-f0a75c | @DefaultBean BlockingToReactiveBridge — wrap any blocking SPI as reactive, displaced by native async @Alternative | technique | 12/15 |
| GE-20260528-55a526 | Extract security enforcement to a static utility when it must be callable from both blocking and reactive-only SPI adapters | technique | 10/15 |
| GE-20260528-d4b81d | casehub-engine SNAPSHOT: internal package refactor breaks VertxProcessor augmentation — masked by cached augmentation | gotcha | 13/15 |
| GE-20260528-35a81c | WorkItemPriority has no NORMAL value — enum values are LOW, MEDIUM, HIGH, URGENT; NORMAL causes Hibernate IllegalArgumentException at read time | gotcha | 11/15 |
| GE-20260528-936918 | Response.Status.UNPROCESSABLE_ENTITY doesn't exist in Jakarta EE 9 JAX-RS — use raw integer 422 | gotcha | 9/15 |
| GE-20260528-3d3847 | @Transactional on @BeforeAll static methods in @QuarkusTest has no effect — CDI interceptors cannot intercept static methods; results in ContextNotActive at runtime | gotcha | 12/15 |
| GE-20260528-c968e2 | Inject ExpiryLifecycleService directly in @QuarkusTest to test SLA breach without scheduler interference | technique | 11/15 |
| GE-20260528-3b9ccb | Sc2ReplayShared.makeTag() uses r- prefix — breaks IEM10 JSON tag construction | gotcha | 9/15 |
| GE-20260528-6ebb38 | SC2EGSet JSON replays emit an extra UnitBorn at loop 0 in some games — breaks strict initial unit count check | gotcha | 8/15 |
| GE-20260528-f89f62 | SC2EGSet JSON training commands identified by data: {None: null} — not documented anywhere | undocumented | 9/15 |
| GE-20260528-ed3022 | Quarkus FlywayConfigurationCustomizer runtime location additions silently ignored by QuarkusPathLocationScanner | gotcha | 12/15 |
| GE-20260528-5e2fb5 | Stale target/classes/ from git mv of resource files causes false-positive test passes — migrations silently run from old path | gotcha | 10/15 |
| GE-20260528-8e51f1 | NativeImageResourcePatternsBuildItem constructor and includePatterns() are deprecated in Quarkus 3.x — use builder().includeGlob() | undocumented | 8/15 |
| GE-20260528-fa4655 | Quarkus FlywayConfigurationCustomizer without @FlywayDataSource applies to default datasource only — not all datasources | undocumented | 10/15 |
| GE-20260528-e9564b | LangChain4j Anthropic: ResponseFormat.JSON without schema throws UnsupportedFeatureException — not a degradation | undocumented | 14/15 |
| GE-20260528-e9ed9f | LLM renderer cache key must hash all output-affecting context, not just LLM input fields | gotcha | 12/15 |
| GE-20260528-1e92db | Capture @ConfigProperty field as final local before anonymous-class capture in @PostConstruct | technique | 10/15 |
| GE-20260529-c6ff44 | Math.abs(0.8 - 0.7) > 0.1 in Java IEEE 754 — exact decimal boundary tests fail silently | gotcha | 9/15 |
| GE-20260529-c4ed43 | Shared @ApplicationScoped CDI bean as algorithmic kernel across @Alternative @Priority strategy implementations | technique | 9/15 |
| GE-20260529-ff186e | emitOn(Infrastructure.getDefaultWorkerPool()) — correct way to shift blocking I/O off Vert.x IO thread in a reactive SPI | technique | 9/15 |
| GE-20260529-37764f | OptionalDouble over double+NaN sentinel for absent numeric primitives in records | technique | 8/15 |
| GE-20260529-9d2ad0 | Panache count(String, Object...) prepends FROM Entity WHERE — passing 'WHERE predicate' causes double-WHERE syntax error | gotcha | 10/15 |
| GE-20260529-18fc5f | Quarkus QuarkusTestProfile.getConfigProfile() REPLACES %test profile — production application.properties becomes active, Dev Services cannot inject URLs | gotcha | 9/15 |
| GE-20260529-010101 | @Transactional(REQUIRES_NEW) try-catch doesn't intercept commit-time exceptions — they escape as ArcUndeclaredThrowableException | gotcha | 12/15 |
| GE-20260529-78ecb9 | @QuarkusTest methods calling Panache.withTransaction() on JUnit thread fail with 'No current Vertx context' — use @RunOnVertxContext + UniAsserter | gotcha | 9/15 |
| GE-20260529-ab148d | Multiple CDI constructors without @Inject → UnsatisfiedResolutionException for the bean itself, not a constructor | gotcha | 12/15 |
| GE-20260529-c1e783 | Dual-constructor CDI pattern: @Inject CDI constructor delegates to package-private test constructor accepting Consumer<T> instead of Event<T> | technique | 11/15 |
| GE-20260529-709049 | Java 21 sealed interface with nested records requires no explicit permits clause | undocumented | 9/15 |
| GE-20260529-d57945 | JAX-RS HttpHeaders.getRequestHeaders() preserves original case — must normalise to lower-case at the boundary for HTTP header lookup | gotcha | 10/15 |
| GE-20260529-9f3557 | @TestTransaction + JPA auto-flush makes store-seam compliance tests pass before the fix is applied | gotcha | 11/15 |
| GE-20260529-fef800 | casehub-engine in-memory: CaseCompleted CDI event unreliable in @QuarkusTest — GoalReached fires first and is more reliable | gotcha | 9/15 |
| GE-20260529-b994c2 | Uni.createFrom().item(supplier) with emitOn() — supplier still runs on the subscription thread | gotcha | 12/15 |
| GE-20260529-a4dadf | Maven test-jar export for cross-module abstract contract test sharing | technique | 11/15 |
| GE-20260529-166347 | @TestTransaction at class level rolls back all inherited abstract test methods in @QuarkusTest | technique | 10/15 |
| GE-20260520-c0e5b4 | Podman on macOS requires explicit DOCKER_HOST for Testcontainers — no /var/run/docker.sock without podman-mac-helper | gotcha | 13/15 |
| GE-20260529-b510e4 | @Transactional on @ObservesAsync observer fires on every event, exhausting DB connections even when body returns early | gotcha | 12/15 |
| GE-20260529-586849 | io.casehub.qhorus.runtime.channel.Channel — entity is in runtime.channel not runtime.model | gotcha | 9/15 |
| GE-20260529-24cb03 | ChannelService.findByName(String) and findById(UUID) exist for exact-match channel lookup | undocumented | 9/15 |
| GE-20260529-d1397c | Observing ChannelInitialisedEvent gives Qhorus ChannelBackend free startup recovery | technique | 10/15 |
| GE-20260529-88b7b6 | ChannelService.create() is not idempotent — use findByName() before create() for idempotent openChannel() | gotcha | 9/15 |
| GE-20260529-8e127e | @Transactional on @QuarkusTest methods commits data — use @TestTransaction for rollback isolation | gotcha | 11/15 |
| GE-20260529-bc1eaa | TIMESTAMPTZ not recognised by H2 in MODE=PostgreSQL — use TIMESTAMP WITH TIME ZONE | gotcha | 10/15 |
| GE-20260529-7985ba | quarkus.flyway.migrate-at-start defaults to false — must be set explicitly in @QuarkusTest application.properties | gotcha | 10/15 |
| GE-20260529-a488bf | Jakarta Mail MimeMessage defaults to text/plain until saveChanges() is called — isMimeType() is wrong on freshly-constructed messages | gotcha | 13/15 |
| GE-20260529-636a36 | JAX-RS @Provider exception mapper bypassed when exception extends a type caught by a generic resource handler | gotcha | 9/15 |
| GE-20260529-6eccfe | Strict-on-write / lenient-on-read parse modes for deploying type constraints against existing data | technique | 9/15 |
| GE-20260529-5a8158 | Quarkus @ConfigMapping strict mode rejects @ConfigProperty keys under the same prefix from other CDI beans | gotcha | 9/15 |
| GE-20260529-bfa5d5 | WatchdogAlertEvent carries no correlationId — observer must query by notificationChannel | gotcha | 14/15 |
| GE-20260529-e32a4d | MessageDispatch.Builder.build() requires actorType — omitting it throws IllegalArgumentException | gotcha | 13/15 |
| GE-20260529-aa8445 | GreenMailExtension has no public deliver() method — MimeMessage delivery requires SMTP or internal MailFolder.appendMessage() | gotcha | 11/15 |
| GE-20260529-72f189 | Greenmail fixed ports (ServerSetupTest.SMTP_IMAP) conflict when @QuarkusTestResource and @RegisterExtension both run in the same Maven test execution | gotcha | 9/15 |
| GE-20260529-dbea23 | Greenmail SMTP server silently adds Message-ID header — tests asserting header absence must bypass SMTP | gotcha | 9/15 |
| GE-20260529-4691e8 | Deliver MimeMessage directly to Greenmail IMAP mailbox (bypassing SMTP) using MailFolder.appendMessage() | technique | 10/15 |
| GE-20260529-59d35a | GreenMailExtension.getGreenMail() is protected — inaccessible from test code without subclassing | undocumented | 8/15 |
| GE-20260529-baf565 | @ObservesAsync observers are silently skipped when the event source uses Event.fire() | gotcha | 12/15 |
| GE-20260529-d8156d | ConcurrentHashMap.computeIfAbsent blocks all same-bucket keys while mapping function runs — unusable for network calls | gotcha | 13/15 |
| GE-20260529-8eb96e | Java .properties colon is a key-value separator — actorId strings like 'claude:reviewer@v1' silently split at the colon | gotcha | 11/15 |
| GE-20260529-04a5a5 | WireMock 3.x wireMockServer.verify() takes RequestPatternBuilder not MappingBuilder — get() vs getRequestedFor() confusion | gotcha | 9/15 |
| GE-20260529-0b8284 | Uni.createFrom().emitter() is wrong for one-shot callback bridging — use completionStage() + CompletableFuture.orTimeout() | gotcha | 9/15 |
| GE-20260529-0c80ca | LangChain4j StreamingChatModel: mock doChat() not chat() — default chat() wraps handler in observingHandler before calling doChat() | undocumented | 8/15 |
| GE-20260529-d7b6f8 | TrustBootstrapSource SPI is never invoked on a fresh deployment | gotcha | 11/15 |
| GE-20260513-b15933 | @ObservesAsync CDI events are silently not delivered in @QuarkusTest — call observer directly | gotcha | 11/15 |
| GE-20260529-e43076 | Await CDI fireAsync() delivery in @ConsumeEvent reactive chain via Uni.createFrom().completionStage() | technique | 11/15 |
| GE-20260529-d3d4b6 | PLATFORM.md documents MessageDispatch.builder() as positional-args factory — actual API is no-arg builder with chained setters | gotcha | 10/15 |
| GE-20260526-e21a7c | JPA @PrePersist enrichers can be made idempotent by null-guarding existing field values | undocumented | 9/15 |
| GE-20260529-a2095c | quarkus-playwright shared BrowserContext + unclosed pages exhausts SSE connection pool by test 3 | gotcha | 12/15 |
| GE-20260530-3562b0 | ExceptionMapper<IllegalArgumentException> does not catch compact constructor violations during Jackson deserialization — Jackson wraps them as ValueInstantiationException | gotcha | 15/15 |
| GE-20260530-29545c | Quarkiverse WireMock 1.4.1 incompatible with Quarkus 3.32.2 — TypeNotPresentException on GlobalDevServicesConfig$Enabled | gotcha | 12/15 |
| GE-20260530-b68c00 | Maven caches GitHub Packages 401 failure in *.lastUpdated markers — fixing auth alone doesn't unblock resolution | gotcha | 10/15 |
| GE-20260530-0178fd | Quarkus @QuarkusTest augmentation requires extension deployment JARs in ~/.m2 — mvn compile/test-compile is insufficient | gotcha | 11/15 |
| GE-20260530-385dbb | @Provider @ApplicationScoped on ClientRequestFilter bypasses CDI injection in Quarkus @RegisterRestClient | gotcha | 12/15 |
| GE-20260530-01bcfe | JPA @Column(nullable=false) NOT NULL violation fires at REQUIRES_NEW commit (flush), not at save() | gotcha | 12/15 |
| GE-20260530-7426b7 | Use a naturally-nullable column to distinguish failure modes instead of making a NOT NULL column nullable | technique | 9/15 |
| GE-20260530-da427e | Quarkus multi-PU sub-package matching assigns LedgerEntry subclass entities to the wrong persistence unit | gotcha | 12/15 |
| GE-20260530-5e5c67 | runSubscriptionOn(workerPool) in a reactive adapter deadlocks when callers are already on the worker pool | gotcha | 14/15 |
| GE-20260530-0dc6de | casehub-ledger LedgerProcessor doesn't self-register db/ledger/migration/*.sql for native image | gotcha | 11/15 |
| GE-20260518-bee1b3 | Virtual-thread offload + CDI self-injection: pattern for safe blocking JPA in a reactive pipeline | technique | 11/15 |
| GE-20260530-1ce875 | Set.of().contains(null) throws NullPointerException — unlike HashSet which returns false | gotcha | 11/15 |
| GE-20260530-4359ee | AbstractMethodError at runtime after mvn -U pulls newer SNAPSHOT — testing artifact compiled against old interface | gotcha | 11/15 |
| GE-20260530-1a7e84 | casehub-qhorus MessageDispatch.builder() requires inReplyTo + correlationId for response-type messages (DONE, DECLINE, RESPONSE, FAILURE) | gotcha | 9/15 |
| GE-20260530-4387cb | casehub-qhorus MessageService methods using Panache static calls bypass InMemory store in @QuarkusTest — @InjectSpy required | gotcha | 8/15 |
| GE-20260530-3cc195 | String.format("%.4f") uses JVM default locale — use Locale.ROOT for canonical decimal formatting | gotcha | 12/15 |
| GE-20260530-02ef50 | Breaking API changes in multi-module Java projects require updating test files across ALL modules, not just the changed module | gotcha | 9/15 |
| GE-20260530-5400f3 | Hibernate 6 supports List<String> parameters in native SQL IN clauses via setParameter(name, Collection) | undocumented | 12/15 |
| GE-20260530-a14b49 | Narayana JTA: registerInterposedSynchronization throws on ROLLBACK_ONLY — 'state 1' is not STATUS_ACTIVE | gotcha | 11/15 |
| GE-20260530-c13942 | CDI event observers in @QuarkusTest test classpath do not reliably receive synchronous Event.fire() from production code — use Mockito unit tests instead | gotcha | 9/15 |
| GE-20260521-3e030b | mvn test-compile -pl runtime succeeds but test runtime fails with NoClassDefFoundError after moving types to api module — installed jar is stale | gotcha | 10/15 |
| GE-20260530-9cdfb5 | MapPreferences.get() returns null when key absent — PreferenceKey.defaultValue is never used as fallback | gotcha | 10/15 |
| GE-20260530-0bee65 | Plain JAR (non-Quarkus extension) does not auto-register Flyway migrations — consumers must configure locations explicitly | gotcha | 9/15 |
| GE-20260530-9b5bbe | Per-field PreferenceKey<T> pattern for YAML-backed structured config avoids opaque single-string encoding | technique | 9/15 |
| GE-20260531-dd44a2 | @Path("/") root resource captures all paths in Quarkus RESTEasy Reactive — specific endpoints return 404 | gotcha | 9/15 |
| GE-20260531-70e07c | Quarkus test-profile arc.exclude-types does not apply to production augmentation — mvn test passes, mvn install fails | gotcha | 10/15 |
| GE-20260531-c41c7f | Part.getInputStream() throws UnsupportedDataTypeException for binary MIME parts constructed in-memory — use getContent() and dispatch on type | gotcha | 10/15 |
| GE-20260531-ed2f7a | @Transactional @ObservesAsync try/catch: caught exception enables outer TX commit — REQUIRES_NEW fallback also commits, double-recording the event | gotcha | 12/15 |
| GE-20260531-5137f7 | mvn install reports BUILD SUCCESS on wrong git branch — installed jar silently missing new class | gotcha | 11/15 |
| GE-20260531-9118e7 | runtime Maven scope on a shared mock library silently expands CDI scan, breaking @DefaultBean suppression | gotcha | 11/15 |
| GE-20260531-1ec900 | Quarkus ARC registers non-CDI abstract class as @Dependent bean when it declares @Observes and implements a CDI SPI interface | gotcha | 12/15 |
| GE-20260531-a6bd23 | SmallRye Config rejects @WithDefault("") for plain String @ConfigMapping methods — use Optional<String> instead | gotcha | 10/15 |
| GE-20260531-e1ce47 | CDI @Observes and @ObservesAsync are separate delivery channels — @Observes never receives fireAsync() events | gotcha | 11/15 |
| GE-20260531-0f0688 | Strengthen cache-eviction integration tests: change the stub, assert the new value — not just call count | technique | 9/15 |
| GE-20260531-2ec49a | IMAPFolder.idle(boolean once) — once=false blocks indefinitely; once=true returns after first notification | gotcha | 9/15 |
| GE-20260531-6298f4 | RESTEasy Reactive Multi<String> with text/event-stream auto-wraps each item as 'data: <string>\n\n' | undocumented | 10/15 |
| GE-20260531-18fa72 | Package-private members in a JAR are accessible from the same package name in a different JAR on a flat classpath | technique | 9/15 |
| GE-20260531-6298f4 | RESTEasy Reactive Multi<String> with text/event-stream auto-wraps each item as 'data: <string>\n\n' | undocumented | 10/15 |
| GE-20260531-6298f4 | RESTEasy Reactive Multi<String> with text/event-stream auto-wraps each item as 'data: <string>\n\n' | undocumented | 10/15 |
| GE-20260531-4354e3 | JSON substring completeness check silently always-passes for JSON output formats | gotcha | 11/15 |
| GE-20260531-686150 | Adding a member to an enum dimension set breaks evaluators that iterate EvalDimension.values() | gotcha | 11/15 |
| GE-20260531-5e6553 | Put format-to-dimension mapping on the enum as a static factory method shared by all consumers | technique | 9/15 |
| GE-20260531-afc422 | Name output format enums after structure (MARKDOWN, PROSE, JSON), not LLM provider | convention | 9/15 |
| GE-20260531-2ca323 | HikariCP addDataSourceProperty cannot set a Properties object on SQLiteDataSource — PropertyElf reflection coercion fails | gotcha | 10/15 |
| GE-20260531-db10ab | SQLite TEXT timestamp ordering breaks with variable ISO-8601 fractional-second digits — Instant.toString() is not safe for lexicographic sort | gotcha | 11/15 |
| GE-20260531-20d80a | Correct HikariCP + xerial SQLite PRAGMA configuration — SQLiteConfig as pre-built DataSource, not addDataSourceProperty | technique | 10/15 |
| GE-20260531-df79cb | SQLite FTS5 content-table pattern — live full-text index maintained by triggers, ranked by built-in BM25 column | technique | 10/15 |
| GE-20260531-ac2489 | quarkus-mcp-server @ToolArg is rejected on @ResourceTemplate methods — IllegalStateException at augmentation | gotcha | 11/15 |
| GE-20260531-769f9c | casehub-ledger updateGlobalTrustScore() is a silent no-op for new actors — use upsert() to seed trust scores in tests | gotcha | 10/15 |
| GE-20260531-bd4b53 | quarkus-langchain4j-anthropic 0.26.1 fails with 'Run time configuration cannot be consumed in Build Steps' on Quarkus 3.33+ | gotcha | 9/15 |
| GE-20260508-3a77c5 | Quarkus multi-module: mvn compile fails with NoSuchFileException when api/ submodule has no sources yet | gotcha | 12/15 |
| GE-20260601-8ff52b | Surefire rerunFailingTestsCount + JUnit 5 assumeTrue — skip on retry does not override initial failure | gotcha | 8/15 |
| GE-20260601-17fa50 | PSQLException extends java.sql.SQLException — not SQLIntegrityConstraintViolationException — so instanceof catches miss in production PostgreSQL | gotcha | 14/15 |
| GE-20260601-13fc26 | JAX-RS §4.2.4: IOException from message body reader bypasses all exception mappers | gotcha | 12/15 |
| GE-20260601-0eb1b6 | Quarkus augmentation cache masks @DefaultBean CDI conflicts — only surfaces on clean builds or targeted test runs | gotcha | 9/15 |
| GE-20260601-3dbc80 | quarkus.arc.exclude-types resolves @DefaultBean ambiguity between two Jandex-indexed framework JARs | technique | 9/15 |
| GE-20260601-a35fb3 | InMemoryCaseInstanceRepository.findByUuid(UUID, String) silently returns null when stored tenancyId is null — NPE buried as Suppressed in ConditionTimeoutException | gotcha | 11/15 |
| GE-20260601-b76fba | QuarkusTestResourceLifecycleManager.start() silently ignores build-time fixed properties | gotcha | 11/15 |
| GE-20260601-7a3b38 | @DefaultBean implementations invisible to CDI when their supertype JAR has no Jandex index | gotcha | 12/15 |
| GE-20260601-b9a489 | Quarkus extension descriptor validation reads installed .m2 deployment JAR, not source pom — stale cache causes false 'missing dependencies' failure | gotcha | 9/15 |
| GE-20260601-7a3b38 | @DefaultBean implementations invisible to CDI when their supertype JAR has no Jandex index | gotcha | 12/15 |
| GE-20260601-ad6203 | Quarkus ARC validates disabled-feature bean dep chains at augmentation time — quarkus.arc.exclude-types must cover the whole chain | gotcha | 10/15 |
| GE-20260601-33dd8e | @Alternative @Priority(N) from external library JAR does not auto-win over @ApplicationScoped default in Quarkus ARC 3.x — needs selected-alternatives | gotcha | 9/15 |
| GE-20260601-aa7b04 | TDD for constant renames — write a PASS test first to pin existing behaviour | technique | 11/15 |
| GE-20260601-848232 | quarkus.arc.exclude-types silently does nothing for beans from Jandex-indexed JARs | gotcha | 12/15 |
| GE-20260601-cee623 | QuarkusTestProfile.getEnabledAlternatives() replaces quarkus.arc.selected-alternatives — does not merge | gotcha | 12/15 |
| GE-20260601-81be07 | Resolve CDI ambiguity between two competing @DefaultBean implementations by introducing a concrete non-default bean | technique | 9/15 |
| GE-20260601-08a351 | quarkus-oidc-client on the classpath triggers Keycloak DevServices even when tests use static token auth | gotcha | 10/15 |
| GE-20260529-5a8158 | Quarkus @ConfigMapping strict mode rejects @ConfigProperty keys under the same prefix from other CDI beans | gotcha | 9/15 |
| GE-20260601-fcf0d9 | Two @DefaultBean beans for the same type → Quarkus AmbiguousResolutionException, not Unsatisfied | gotcha | 12/15 |
| GE-20260601-6170a6 | Java record: inserting a field in the middle shifts all subsequent positional arguments — callers compile but pass wrong values | gotcha | 12/15 |
| GE-20260530-4387cb | casehub-qhorus MessageService methods using Panache static calls bypass InMemory store in @QuarkusTest | gotcha | 8/15 |
| GE-20260602-e7824c | Convert sealed interface to enum when all variants become stateless after refactoring | technique | 8/15 |
| GE-20260601-85afd0 | Three-check quality sweep for ARC42STORIES.MD after generation from LAYER-LOG | technique | 13/15 |
| GE-20260601-b0eabf | ARC42STORIES.MD Key files class names may not exist in production — verify with find | gotcha | 12/15 |
| GE-20260601-c09f71 | ARC42STORIES.MD §12 issue references stale at migration time — verify before publishing | gotcha | 11/15 |
| GE-20260601-b0eabf | ARC42STORIES.MD Key files class names may not exist in production — verify with find | gotcha | 12/15 |
| GE-20260601-c09f71 | ARC42STORIES.MD §12 issue references stale at migration time — verify before publishing | gotcha | 11/15 |
| GE-20260601-85afd0 | Three-check quality sweep for ARC42STORIES.MD after generation from LAYER-LOG | technique | 13/15 |
| GE-20260602-2cff5e | Jackson cannot set absent YAML key into primitive boolean record field — MismatchedInputException misdirects to field type | gotcha | 11/15 |
| GE-20260602-a4d290 | new ObjectMapper(new YAMLFactory()) silently produces null record fields — findAndRegisterModules() required | undocumented | 11/15 |
| GE-20260602-f2ca07 | Pass rendered.content() not the eval case to a blind judge — prevents descriptor from leaking into LLM payload | technique | 10/15 |
| GE-20260602-286f16 | Mutiny Infrastructure.getDefaultBlockingExecutor() does not exist — use getDefaultExecutor() | gotcha | 9/15 |
| GE-20260602-793302 | Checkstyle AvoidStarImport applies to static imports — test assertion methods caught | gotcha | 8/15 |
| GE-20260602-bacaf2 | Cross-repo Maven multi-module: modifying a SPI in repo A requires mvn install before repo B compiles | gotcha | 9/15 |
| GE-20260602-047ac4 | Visitor/accumulator pattern for thread-safe multi-backend aggregation — typed methods replace shared response objects | technique | 10/15 |
| GE-20260602-c4a68a | Dual-constructor aggregator: CDI constructor with ManagedExecutor + package-private test constructor for plain JUnit | technique | 9/15 |
| GE-20260602-6cfbdb | ConcurrentHashMap.put() rejects null values — breaks fault-tolerance catch blocks that use e.getMessage() | gotcha | 12/15 |
| GE-20260602-c38360 | PanacheQuery.stream() does not exist in Quarkus Hibernate Reactive Panache | gotcha | 10/15 |
| GE-20260602-488fa9 | Mutiny collect().in() takes BiConsumer (void mutation), not BiFunction — functional fold functions don't compose directly | gotcha | 9/15 |
| GE-20260602-6941d6 | Separate @ApplicationScoped @Transactional delegate controls commit timing — ensures writes are visible before outer method returns | technique | 11/15 |
| GE-20260602-298736 | Uni.createFrom().item(supplier) with null-returning lambda infers Uni<Object> — use .<Void>item(...) type witness | gotcha | 8/15 |
| GE-20260602-fd91cb | jakarta.ws.rs.@Path conflicts with custom Path type in JAX-RS resources — must use fully qualified name | gotcha | 10/15 |
| GE-20260602-9eb73f | Java record toString() in REST response maps returns type representation, not value — silently corrupts output | gotcha | 11/15 |
| GE-20260602-63b535 | JPA @Converter(autoApply = true) globally converts all fields of that type — use autoApply = false for value types shared with non-entity contexts | gotcha | 9/15 |
| GE-20260602-dfc29a | Awaitility failMessage() does not exist in 4.3.0 — embed message via assertThat().as() inside untilAsserted() | gotcha | 9/15 |
| GE-20260529-4691e8 | Deliver MimeMessage directly to Greenmail IMAP mailbox (bypassing SMTP) using MailFolder.appendMessage() | technique | 10/15 |
| GE-20260602-093fea | @Blocking on plain CDI @ApplicationScoped service methods is invalid in Quarkus 3 — only framework entrypoints support it | gotcha | 10/15 |
| GE-20260602-f8c7db | claude-agent-sdk-java (spring-ai-community) is not published to Maven Central — JitPack required | gotcha | 9/15 |
| GE-20260602-093fea | @Blocking on plain CDI @ApplicationScoped service methods is invalid in Quarkus 3 — only framework entrypoints support it | gotcha | 10/15 |
| GE-20260602-f8c7db | claude-agent-sdk-java (spring-ai-community) is not published to Maven Central — JitPack required | gotcha | 9/15 |
| GE-20260602-9ae24a | @ObservesAsync REQUIRES_NEW write added to a listener causes intermittent findBySubjectId count failure in unrelated @QuarkusTest | gotcha | 10/15 |
| GE-20260603-d67333 | PostgreSQL SET LOCAL rejects JDBC bind parameters — string interpolation required | gotcha | 13/15 |
| GE-20260603-268164 | quarkus:build on a library JAR module forces CDI validation on compile-scope classpath only — spurious 'Unsatisfied dependency' errors | gotcha | 11/15 |
| GE-20260603-1559a3 | Quarkus Dev Services PostgreSQL creates a superuser — FORCE ROW LEVEL SECURITY is silently bypassed in integration tests | gotcha | 12/15 |
| GE-20260603-4b1d1b | quarkus.datasource.devservices.init-script-path pre-creates PostgreSQL roles before tests run | technique | 9/15 |
| GE-20260603-d7aa80 | Mutiny Multi.createBy().merging() waits for ALL upstreams — wrong for wall-clock timeout | gotcha | 15/15 |
| GE-20260603-b17e57 | Scheduled subprocess closure for wall-clock timeout in subprocess-backed reactive streams | technique | 14/15 |
| GE-20260603-fdc6d5 | @Startup @ApplicationScoped prevents blocking @PostConstruct from running on Vert.x IO thread | technique | 13/15 |
| GE-20260603-1c03a1 | Mutiny Multi.createFrom().publisher() requires Flow.Publisher — JdkFlowAdapter needed for Reactor Flux | gotcha | 11/15 |
| GE-20260603-301b80 | langchain4j-agentic DeclarativeUtil has a single CDI resolver hook for @ChatModelSupplier only — no equivalent for other supplier types | undocumented | 12/15 |
| GE-20260603-8f582a | Java nested wildcard inference: List.of() with wildcards fails assignment to List<? extends Foo<?>> | gotcha | 11/15 |
| GE-20260603-f32ff2 | @Transactional catch block cannot prevent TransactionalException from propagating to the caller | gotcha | 10/15 |
| GE-20260603-dfcecc | Fail-open + @Transactional atomicity: extract write pair to a separate CDI bean | technique | 9/15 |
| GE-20260603-7ea359 | Qhorus ChannelProjection<S> implementations need no CDI annotations — discovered by Qhorus via SPI at startup | undocumented | 9/15 |
| GE-20260603-86f2a9 | H2 2.4.x in MODE=PostgreSQL does not support INSERT ... ON CONFLICT DO NOTHING | gotcha | 9/15 |
| GE-20260603-83883c | JBoss LogManager handler chain reset during Quarkus test bootstrap — startup event logs not captured | gotcha | 11/15 |
| GE-20260603-753526 | Binary else on multi-value enum silently misclassifies — CREATED events produced FLAGGED attestations | gotcha | 13/15 |
| GE-20260603-5a5cc0 | ConfigFilePreferenceProvider returns empty Preferences when YAML file is missing from classpath — no error | gotcha | 9/15 |
| GE-20260603-ed5e47 | Package-private concurrent-state accessor enables deterministic Awaitility polling instead of Thread.sleep | technique | 9/15 |
| GE-20260604-942686 | Prometheus counter fires on both paths of a find-or-create method | gotcha | 11/15 |
| GE-20260604-b3afd6 | Java record compact constructor as single invariant enforcement gate | technique | 10/15 |
| GE-20260604-18b28f | Drools Rule Unit: eval() + accumulate() in same rule fails to compile — generated lambda loses field scope | gotcha | 14/15 |
| GE-20260604-098217 | serverlessworkflow-types: CallFunction and FunctionArguments are in io.serverlessworkflow.api.types — not the .func experimental subpackage | gotcha | 10/15 |
| GE-20260604-b3d2ef | quarkus-flow CDI extension already registers WorkflowApplication — adding @Produces causes ambiguous dependency | gotcha | 9/15 |
| GE-20260604-ed1b02 | quarkus-flow task executor threads use Executors.newCachedThreadPool() — blocking is safe | undocumented | 9/15 |
| GE-20260604-c1ce51 | ThreadLocal<T> for passing state between ServiceLoader-cached SPI init() and build() — avoids instance-field race | technique | 10/15 |
| GE-20260604-043617 | Double.NaN silently passes < 0.0 || > 1.0 range guard — IEEE 754 comparisons with NaN always return false | gotcha | 12/15 |
| GE-20260604-4bfd2c | Adding a package-private test constructor to a CDI field-injected bean removes the implicit no-arg — Weld cannot instantiate it | gotcha | 11/15 |
| GE-20260604-81a6a6 | @DefaultBean @Unremovable required when injection point lives in a different Maven module | gotcha | 10/15 |
| GE-20260604-917790 | Single-pass StringBuilder loop handles all ASCII control chars and truncation simultaneously | technique | 9/15 |
| GE-20260604-2f0889 | @Alternative @Priority(N) stubs in @QuarkusTest appear in @All List<T> alongside the original bean — not as replacements | gotcha | 11/15 |
| GE-20260604-b38ae2 | Quarkus dual-path services: reactive path silently bypasses Java record compact constructor validation | gotcha | 10/15 |
| GE-20260604-f449db | Mechanical anchor comment: make future maintenance obligations traceable to the exact code location | technique | 8/15 |
| GE-20260604-b561df | @ApplicationScoped CDI bean captures immutable-record snapshot at construction — registry updates are invisible | gotcha | 11/15 |
| GE-20260604-0bb3e7 | casehub-qhorus ChannelService.delete() auto-closes all registered backends via ChannelGateway.cleanupForDeletion() | undocumented | 9/15 |
| GE-20260604-5bb2e7 | CircuitBreakerOpenException escapes AgentInvocationException wrapper in Quarkus langchain4j agents | gotcha | 10/15 |
| GE-20260518-6ed073 | mvn install silently skips recompile of SNAPSHOT dependency when ~/.m2 JAR is stale | gotcha | 11/15 |
| GE-20260519-e193d2 | Awaitility polling lambdas in @QuarkusTest have no JTA context — Panache reads throw ContextNotActiveException | gotcha | 9/15 |
| GE-20260604-4298f9 | @InjectMock in @QuarkusTest replaces CDI bean class-wide — unstubbed methods return null and silently trigger unexpected code paths | gotcha | 10/15 |
| GE-20260604-96d82a | Reactive @Tool calling resolveChannel() blocks Vert.x I/O thread — @Blocking required even when method body looks non-blocking | gotcha | 11/15 |
| GE-20260604-96d82a | Reactive @Tool calling resolveChannel() blocks Vert.x I/O thread — @Blocking required even when method body looks non-blocking | gotcha | 11/15 |
| GE-20260604-d08c9f | @Transactional and @Tool can coexist on the same method in a Quarkus CDI bean | technique | 11/15 |
| GE-20260604-851f40 | Mem0 OSS REST API deviates from cloud docs in five critical ways | undocumented | 13/15 |
| GE-20260604-21b1fa | Mem0 /search scores are not comparable across separate calls | gotcha | 11/15 |
| GE-20260604-cf25cd | InMemoryCaseFile.get() uses Optional.of() — NPE when stored value is null | gotcha | 13/15 |
| GE-20260604-a6f008 | Multi-module extension: optional module types often live in the core module, not the feature module | gotcha | 8/15 |
| GE-20260604-3ae124 | ConfigPhase.RUN_TIME config cannot be injected as a @BuildStep parameter — use RuntimeValue<T> in recorder | gotcha | 11/15 |
| GE-20260604-709d74 | AnnotationInstance.target() carries stale parent ClassInfo when propagated to child via AnnotationsTransformerBuildItem | gotcha | 9/15 |
| GE-20260604-9d91f9 | Propagate inherited interceptor bindings to synthetic CDI beans via AnnotationsTransformerBuildItem | technique | 13/15 |
| GE-20260604-76c3f9 | String DotNames for optional library annotations in Quarkus deployment modules | convention | 8/15 |
| GE-20260604-8b199c | Hardcoded MCP tool-count assertion breaks silently when embedded library adds new tools | gotcha | 10/15 |
| GE-20260604-d8c0c1 | Thread user JWT through quarkus-flow workflow input for authenticated downstream HTTP calls | technique | 9/15 |
| GE-20260605-97cd1e | Surefire stdout pipe buffer fills on high-volume test output — masks actual hang location in CI | gotcha | 13/15 |
| GE-20260605-e91aa0 | Quarkus @QuarkusTest without quarkus-maven-plugin hangs on resource-constrained CI — augmentation inside forked JVM | gotcha | 14/15 |
| GE-20260605-6aa860 | GitHub Actions GITHUB_TOKEN for fork PRs gets packages:read regardless of workflow permissions declaration | gotcha | 10/15 |
| GE-20260605-035a79 | Surefire reports artifact definitively shows which modules completed testing vs which hung | technique | 9/15 |
| GE-20260605-fc9ae7 | Surefire forkedProcessTimeoutInSeconds does not cover Quarkus augmentation phase in forked JVM | undocumented | 8/15 |
| GE-20260605-494ed0 | ChannelGateway.fanOut() delivers to backends on virtual threads — @QuarkusTest assertions fail before backend fires | gotcha | 12/15 |
| GE-20260605-73c9d6 | CommitmentState.DECLINED not CANCELLED for DECLINE speech-act commitment outcome | gotcha | 9/15 |
| GE-20260605-e202fd | H2 MODE=PostgreSQL rejects INSERT ON CONFLICT DO UPDATE RETURNING despite claiming PostgreSQL compatibility | gotcha | 10/15 |
| GE-20260605-159a96 | H2 MERGE INTO KEY replaces the entire row on match — silently resets counter columns | gotcha | 11/15 |
| GE-20260605-b0b14c | JPA em.persist() on a managed entity is a no-op but field mutations are dirty-flushed — calling save() twice silently overwrites fields | gotcha | 9/15 |
| GE-20260605-b734b3 | SQL-standard MERGE INTO USING WHEN MATCHED/NOT MATCHED for portable H2 + PostgreSQL atomic upsert | technique | 10/15 |
| GE-20260605-5d0034 | JPA JOINED inheritance subclass with its own repository bypasses base-class save() invariants — invisible until a constraint surfaces it | gotcha | 11/15 |
| GE-20260605-16a8fc | WorkItemLifecycleEvent.of() lowercases the event name — CDI observer lookup table must use the normalized suffix | gotcha | 10/15 |
| GE-20260605-8b9118 | Jackson readValue() silently accepts trailing content unless FAIL_ON_TRAILING_TOKENS is enabled | gotcha | 10/15 |
| GE-20260605-2d7f7a | Mockito thenAnswer lambda is invoked during when() stub registration — null invocation NPEs without null guard | gotcha | 9/15 |
| GE-20260605-9636fd | throw inside try-catch(SameException) is silently swallowed — the thrown exception is caught by its own catch | gotcha | 13/15 |
| GE-20260605-0ffc19 | H2 MODE=PostgreSQL does not support SIMILAR TO in ALTER TABLE ADD CONSTRAINT CHECK — use REGEXP_LIKE instead | gotcha | 12/15 |
| GE-20260605-29323a | Maven Surefire -Dtest=ClassName injects test into ALL named executions — overrides execution-level <includes> | gotcha | 10/15 |
| GE-20260605-ff8729 | Panache PanacheEntityBase.persist(Iterable<T>) batch-persists in one Hibernate session flush — enables JDBC batch mode | technique | 9/15 |
| GE-20260605-e42cc5 | @Blocking on plain @ApplicationScoped bean method causes Quarkus test classloader failure | gotcha | 11/15 |
| GE-20260605-385d36 | @InjectMock cannot mock @Singleton-scoped CDI beans — fails with 'not a normal scope' at test instantiation | gotcha | 10/15 |
| GE-20260605-4ed3bd | H2 Merkle frontier constraint violation cascades @QuarkusTest suite — CaseDefinition not found | gotcha | 13/15 |
| GE-20260605-059dd0 | Merged OR YAML binding in casehub-engine dispatches same worker twice via async contextChange race | gotcha | 12/15 |
| GE-20260605-c91317 | Poll Layer6 status endpoint for 'completed' to drain Quartz jobs between @QuarkusTest investigation tests | technique | 11/15 |
| GE-20260605-373190 | @ObservesAsync observer cannot inject @RequestScoped beans — ContextNotActiveException before any business logic fires | gotcha | 10/15 |
| GE-20260605-e7c2e9 | Trust routing mixed-pool gap: BOOTSTRAP candidate wins when BORDERLINE is present, bypassing all-BOOTSTRAP guard | gotcha | 12/15 |
| GE-20260605-58f57c | Mutiny emitOn: guards and pre-computations must be placed before emitOn(workerPool) to avoid paying the compute cost when they short-circuit | technique | 12/15 |
| GE-20260605-58f57c | Mutiny emitOn: guards and pre-computations must be placed before emitOn(workerPool) to avoid paying the compute cost when they short-circuit | technique | 12/15 |
| GE-20260605-9e09d9 | InMemoryMemoryStore.assertTenant() fails silently in @ObservesAsync threads — no CurrentPrincipal in async CDI context | gotcha | 11/15 |
| GE-20260605-822b7d | OpenHAB GET /rest/items/{groupName} returns all member item states in one call — undocumented assembly endpoint | undocumented | 10/15 |
| GE-20260605-e4d5c3 | Standalone agentic agent invocation skips RAG pipeline — ContentRetriever.retrieve() never called outside agentic system | gotcha | 10/15 |
| GE-20260606-0718fd | @Any Instance<ConcreteType> + isUnsatisfied() for profile-conditional infrastructure in Quarkus CDI | technique | 8/15 |
| GE-20260606-096df3 | LangChain4j EmbeddingSearchRequest.filter() pushes domain/metadata filters into Qdrant pre-scoring | technique | 11/15 |
| GE-20260606-668cee | Mockito: stubbing a nested @ConfigMapping sub-interface method NPEs during setUp, not at test execution | gotcha | 10/15 |
| GE-20260606-0c9216 | @QuarkusTest @Transactional test methods defer AFTER_SUCCESS CDI observers until after the test returns — assertions on observer side effects always fail | gotcha | 9/15 |
| GE-20260606-cd1c61 | MCP ToolProvider CDI bean collides with user ToolProvider — auto-wiring causes double-wire or AmbiguousResolutionException | gotcha | 10/15 |
| GE-20260606-e5f0ab | Migrate a stored JSON column format without Flyway by detecting format on read | technique | 11/15 |
| GE-20260606-1954f5 | mvn test -pl <module> uses installed jars of peers, not reactor output — changed api/ modules not visible until installed | gotcha | 10/15 |
| GE-20260606-527f94 | JEXL silent(true) + null map value silently returns false — broken condition expressions produce identical symptom to false conditions | undocumented | 9/15 |
| GE-20260606-1c0f7d | Mutiny Uni chain: variable from outer flatMap is out of scope after the flatMap when stream type changes | gotcha | 10/15 |
| GE-20260606-1c0f7d | Mutiny Uni chain: variable from outer flatMap is out of scope after the flatMap when stream type changes | gotcha | 10/15 |
| GE-20260606-e924c0 | Java can't unify Class<? extends Enum<? extends I>> with Class<T extends Enum<T> & I> | gotcha | 11/15 |
| GE-20260606-4c69a8 | Local enum inside a static @Test method preserves @Retention(RUNTIME) annotations | undocumented | 8/15 |
| GE-20260606-d3cd87 | @QuarkusMain(name) silently prevents command-mode invocation in native image | gotcha | 12/15 |
| GE-20260606-7bf5dd | DJL CharSpan JNI callback causes Rust panic with zero diagnostic in GraalVM native image | gotcha | 13/15 |
| GE-20260606-025601 | ONNX Runtime --initialize-at-run-time must be package-level for GraalVM native image | gotcha | 11/15 |
| GE-20260606-fc0556 | GraalVM tracing agent as sole discovery path for ONNX Runtime + DJL native-image config | technique | 10/15 |
| GE-20260606-aab62a | DJL 0.36.0 ships partial native-image metadata — insufficient for tokenizers module | undocumented | 9/15 |
| GE-20260606-dc4293 | InMemoryMemoryStore.query() uses full-substring match for question field — test data must contain entire question text verbatim | gotcha | 9/15 |
| GE-20260607-b6478d | casehub-engine pendingActionGate is in-memory only — CrossTenantRepo returns null for it | gotcha | 15/15 |
| GE-20260607-cedf69 | @Startup @ApplicationScoped does not auto-invoke arbitrary methods — requires @PostConstruct | gotcha | 12/15 |
| GE-20260607-245588 | WorkerRetriesExhaustedEvent transitions CaseInstance to FAULTED — cannot reuse for PlanItem-only faults | gotcha | 11/15 |
| GE-20260607-115619 | Lambda migration scripts can't distinguish Worker.Builder.function() from Serverless Workflow function(lambda, Map.class) | gotcha | 13/15 |
| GE-20260607-66daf2 | Re-fire WorkflowExecutionCompleted(plannedAction=null) from approval handler to reuse entire completion path | technique | 12/15 |
| GE-20260607-4bb9a7 | Await on specific caseId state, not shared static list, to prevent cross-test contamination in shared Quarkus CDI session | technique | 10/15 |
| GE-20260607-0bfc83 | Post-commit DELIVERED→FAILED regression when deviation ledger write is inside connector try-catch | gotcha | 14/15 |
| GE-20260607-ad3d62 | ledger_subject_sequence missing in H2 tests after casehub-ledger snapshot introduced LedgerSequenceAllocator | gotcha | 13/15 |
| GE-20260607-3611a2 | Preferences is not a CDI bean — inject PreferenceProvider and call .resolve(SettingsScope) | gotcha | 12/15 |
| GE-20260607-97e543 | WireMock: omitting the happy-path stub makes the wrong exception type the pre-flight test signal | technique | 11/15 |
| GE-20260607-f2f604 | Use MessageView.actorType() not sender string matching to classify actors in ChannelProjection.apply() | technique | 10/15 |
| GE-20260607-06ef99 | ProjectionResult manual construction is safe for full-scan overload despite Javadoc warning | undocumented | 9/15 |
| GE-20260607-813a95 | ConcurrentHashMap.computeIfAbsent() null return from mapping function — use sentinel pattern | gotcha | 9/15 |
| GE-20260607-e0798c | CaseHub actorId format contains colons — cache key separator must use null char | gotcha | 10/15 |
| GE-20260607-3defda | Per-actor computation cache with event-driven invalidation — zero-staleness on-read pattern | technique | 9/15 |
| GE-20260607-1ebb9c | @Transactional on @PostConstruct is silently ignored — Arc proxy not created yet | gotcha | 14/15 |
| GE-20260607-3ded98 | ConcurrentHashMap.getOrDefault(key, List.of()) loses type parameter when value type is a parameterized List subclass | gotcha | 9/15 |
| GE-20260607-3ded98 | ConcurrentHashMap.getOrDefault(key, List.of()) loses type parameter when value type is a parameterized List subclass | gotcha | 9/15 |
| GE-20260607-bcb5d5 | validateOptional silently passes null map values — Map.copyOf then NPEs with no field context | gotcha | 9/15 |
| GE-20260607-716b67 | Jackson serialises enum Map keys by name — renaming an enum constant breaks existing JSON column data | gotcha | 10/15 |
| GE-20260607-db04c6 | Objects.requireNonNull throws NPE — wrong exception for SPI contracts that specify IAE | gotcha | 9/15 |
| GE-20260607-9cef08 | Sequential try-catch for must-not-throw close() with multiple resources | technique | 9/15 |
| GE-20260607-d689c9 | Class shadowing in Quarkus extensions is unreliable — use BytecodeTransformerBuildItem with ASM visitorFunction instead | gotcha | 12/15 |
| GE-20260607-7d0aa8 | Mockito when() stubs with N any() matchers silently fail to match an N+1-param overload — returns null, NPE attributed to production code | gotcha | 12/15 |
| GE-20260607-b63e95 | @QuarkusTest @InjectSpy + doCallRealMethod().doThrow(): stub configuration order relative to clearInvocations determines which call throws | technique | 10/15 |
| GE-20260607-876d7e | JBoss LogManager Level.WARN is not java.util.logging.Level.WARNING — object identity comparison fails in Quarkus test log capture | gotcha | 11/15 |
| GE-20260607-876d7e | JBoss LogManager Level.WARN is not java.util.logging.Level.WARNING — object identity comparison fails in Quarkus test log capture | gotcha | 11/15 |
| GE-20260607-3747a1 | Maven Central 403 from GitHub Actions resolved by forcing BOM download before GitHub Packages auth | gotcha | 11/15 |
| GE-20260607-1c0a05 | JPA subclass JPQL query in LedgerEntryRepository silently hides domain entries from consuming apps — IDX_LEDGER_ENTRY_SUBJECT_SEQ violation | gotcha | 13/15 |
| GE-20260607-f0c53e | ARJUNA016053 RollbackException from @ObservesAsync REQUIRES_NEW propagates into Quartz worker transaction — surfaces as misleading 'entity not found' error | gotcha | 13/15 |
| GE-20260607-b6d999 | Dedicated per-concern ledger subject isolates sequence timelines when multiple writers share a caseId | technique | 11/15 |
| GE-20260607-067ace | Lock-outside-transaction pattern for safe concurrent sequence assignment in CDI/JTA | technique | 12/15 |
| GE-20260607-200500 | H2 unique constraint check sees flushed-but-uncommitted rows from other transactions — causes phantom constraint violations | undocumented | 11/15 |
| GE-20260607-3a83d8 | OptionalDouble.orElse(null) fails — primitive double cannot be null | gotcha | 9/15 |
| GE-20260607-c39651 | Quarkus CDI: custom @Qualifier on a bean must also appear on direct type-safe injection points | gotcha | 9/15 |
| GE-20260607-ab9f37 | Mockito strict: UnnecessaryStubbingException from @BeforeEach shared stubs not consumed by all tests — fix with lenient() | gotcha | 8/15 |
| GE-20260607-3b6711 | casehub-engine: ActionRiskClassifier implementations are auto-composed via @RiskClassifier CDI qualifier — multiple impls coexist | undocumented | 10/15 |
| GE-20260607-326c7e | casehub-engine: GateRequired with fewer candidateGroups is MORE restrictive in classifier chain resolution | undocumented | 11/15 |
| GE-20260607-285229 | casehub-engine 0.2 (#402): three breaking API changes — WorkerResult, TrustRoutingPolicy.bootstrapEscalationRequired, TrustGateService.allDimensionScores | breaking | 11/15 |
| GE-20260515-ed10ee | Awaitility untilAsserted gives weaker guarantee than during for exact async event counts | gotcha | 13/15 |
| GE-20260608-401287 | @Readiness annotation is both a MicroProfile Health classifier and a CDI qualifier — @Inject HealthCheck fails without the qualifier | gotcha | 9/15 |
| GE-20260608-fc4733 | AssertJ doesNotContainAnyElementsOf(List<String>) is vacuously true against List<? extends TypedElement> | gotcha | 10/15 |
| GE-20260608-a1daf1 | casehub-engine YAML contextChange: bare null form causes UnsupportedOperationException — use empty map {} | gotcha | 11/15 |
| GE-20260608-1a56c3 | ChoreographyLoopControl has no binding dedup — null-filter binding re-fires on every context change including exit signal | gotcha | 12/15 |
| GE-20260608-bde9a4 | RESTEasy Reactive: return CompletionStage<Response> to chain async engine calls without @Blocking | technique | 10/15 |
| GE-20260608-cb442b | casehub-engine DefaultExpressionEngineRegistry.evaluate(null, ctx) returns true — null evaluator = unconditional fire | undocumented | 10/15 |
| GE-20260608-1a56c3 | ChoreographyLoopControl has no binding dedup — null-filter binding re-fires on every context change including exit signal | gotcha | 12/15 |
| GE-20260608-a1daf1 | casehub-engine YAML contextChange: bare null form causes UnsupportedOperationException — use empty map {} | gotcha | 11/15 |
| GE-20260601-b76fba | QuarkusTestResourceLifecycleManager.start() silently ignores build-time fixed properties | gotcha | 11/15 |
| GE-20260608-564065 | @QuarkusTest + plain JUnit JNI tests in same module cause 'Native Library already loaded in another classloader' | gotcha | 8/15 |
| GE-20260608-038af4 | JTA post-commit observer dispatch via TransactionSynchronizationRegistry silently skips @TestTransaction tests — use QuarkusTransaction.requiringNew() | gotcha | 9/15 |
| GE-20260608-2c8739 | CDI proxy does not expose package-private methods to callers in other packages — compile error in @QuarkusTest | gotcha | 11/15 |
| GE-20260608-983041 | CDI @Alternative @Priority on a subclass of a framework-internal @ApplicationScoped bean causes Quarkus augmentation failure | gotcha | 9/15 |
| GE-20260608-e1eff5 | Qhorus MessageDispatch.Builder.build() rejects .content() on EVENT messages — tests written before this rule silently break | gotcha | 8/15 |
| GE-20260608-c1f27f | CaseDefinition.Builder populates def.getGoals() and setCompletion() independently — goal registration in one place leaves the other empty | gotcha | 11/15 |
| GE-20260608-8f6b5b | Use JQ strings verbatim in CaseHub DSL companions to enable JQExpressionEvaluator record equality in equivalence tests | technique | 10/15 |
| GE-20260608-d223af | REST Assured GPath $.findAll returns null (not []) — Hamcrest not(empty()) silently passes on null | gotcha | 11/15 |
| GE-20260608-4c8108 | AnnotationsImpliesAiServiceBuildItem transitively enables guardrails, build-time validation, and unremovable marking on agent interfaces | technique | 11/15 |
| GE-20260608-ff7e97 | langchain4j OutputGuardrails maxRetries counts total attempts, not retries-after-first | undocumented | 9/15 |
| GE-20260608-1cb2a4 | @JsonFormat(shape=STRING) required on Instant fields in Quarkus library-module REST client DTOs | gotcha | 9/15 |
| GE-20260608-c44f9f | Per-entity REST calls preserve entityId attribution when the response type carries no entity key | technique | 9/15 |
| GE-20260608-4a1057 | Graphiti REST server has DELETE /episode/{uuid} but it only deletes the EpisodicNode — derived facts persist | undocumented | 9/15 |
| GE-20260608-8e85f6 | Graphiti EpisodicNode.episode_metadata exists in graphiti-core but the REST Message DTO doesn't expose it | undocumented | 8/15 |
| GE-20260608-5087c8 | @QuarkusTest @InjectSpy MessageService: COMMAND with correlationId does not trigger ChannelBackend.post() | gotcha | 13/15 |
| GE-20260608-c28c00 | Qhorus MessageService.dispatch(): STATUS without correlationId bypasses commitment state machine entirely — purely archival | undocumented | 12/15 |
| GE-20260609-453804 | Making an enclosing class public does not promote its package-private members | gotcha | 10/15 |
| GE-20260609-8f14bb | Java records auto-generate scale-sensitive BigDecimal equality — 21 != 21.0 by default | gotcha | 13/15 |
| GE-20260609-2308ed | wireMock.verify(0, anyRequestedFor(anyUrl())) is required to prove a fast-fail guard fired — return value alone is insufficient | technique | 10/15 |
| GE-20260609-432b2f | ocraft getBaseBuildFromGameExePath() splits on Windows backslash separator on all platforms — returns null on Mac | gotcha | 15/15 |
| GE-20260609-12a3d7 | ocraft 0.4.21 has 5 broken Vert.x 4.x API calls — requires bytecode patching to run on Quarkus 3.x | gotcha | 14/15 |
| GE-20260609-0b703b | SC2 API mode accepts only one WebSocket connection at a time — ocraft's retry loop silently reuses a stale connection | gotcha | 13/15 |
| GE-20260609-6ae928 | ocraft S2Coordinator.tryDiscoverDefaultSettings() calls System.exit(0) on Mac — bypasses catch(Exception) and @Retry | gotcha | 12/15 |
| GE-20260609-d24a97 | Vert.x 4.x rx-java2 binding WebSocket.writeBinaryMessage(Buffer) exists but core WebSocket version requires Handler | undocumented | 11/15 |
| GE-20260609-9dc2f9 | Java annotation attributes with default empty string return "" not null — null-checking helpers silently emit blank JSON fields | gotcha | 9/15 |
| GE-20260609-4d8cc4 | assertThat(content).doesNotContain("formatted-string") proves the old format is gone, not that the raw value is absent | gotcha | 8/15 |
| GE-20260609-90b6e4 | OptionalDouble has no filter() or mapToObj() — use Optional<Double> for functional chains | gotcha | 11/15 |
| GE-20260609-1134ae | Protected hook methods for unit-testing Panache Active Record calls without @QuarkusTest | technique | 12/15 |
| GE-20260609-521cca | Qdrant Java client Filter type is Common.Filter not Points.Filter | gotcha | 9/15 |
| GE-20260609-26ffa5 | @ApplicationScoped POJO + @Produces for same type causes CDI ambiguous bean resolution | gotcha | 10/15 |
| GE-20260609-c1998e | Qdrant QueryFactory.rrf(Rrf) vs fusion(Fusion.RRF) — configurable k only through rrf() | undocumented | 9/15 |
| GE-20260609-2a92d9 | langchain4j-document-parser-apache-tika artifact doesn't exist for LangChain4j 1.14.1 | gotcha | 8/15 |
| GE-20260609-2abdfd | Qdrant Java client 1.9.x lacks Query API — prefetch + fusion requires client ≥1.10.0 | gotcha | 9/15 |
| GE-20260609-58e5d9 | JPA JOINED inheritance: child entity redeclaring parent field shadows the parent mapping — setting child field leaves parent nullable=false column null | gotcha | 12/15 |
| GE-20260609-e53d82 | Oversight gate opens with commandMessageId=-1L when no COMMAND exists — agent commitment never closes on approval | gotcha | 11/15 |
| GE-20260609-a5dcbc | Java Properties format for restart-safe struct persistence in Qhorus COMMAND message content | technique | 10/15 |
| GE-20260609-616994 | Graphiti REST POST /search exposes only group_ids/query/max_facts — temporal and entity-type params from the Python library are not in the REST router | undocumented | 9/15 |
| GE-20260609-2254cc | MemoryQuery default 20-item CHRONOLOGICAL limit silently truncates time-window post-filters | gotcha | 9/15 |
| GE-20260609-e3878f | JUL Handler add/remove captures log output in pure-Java tests without test frameworks | technique | 11/15 |
| GE-20260609-02c68a | CDI StartupEvent @Priority ordering: no-priority observer fires at 2500, after @Priority(10) — not before | gotcha | 11/15 |
| GE-20260609-eee30f | Backward-compatible SPI extension: default-throw create() + supportsStringCreation() boolean flag probe | technique | 9/15 |
| GE-20260609-d1feba | CDI qualifier annotations belong in the injection-point module, not the producer module | convention | 8/15 |
| GE-20260609-28e952 | Quarkus @QuarkusTest ClassSelector resolution failed = CDI UnsatisfiedResolutionException, not a classloader bug | gotcha | 12/15 |
| GE-20260609-8d6961 | @Alternative @Qualifier on the bean class restricts CDI injection to qualifier-scoped points — prevents ambiguity with plain interface injection | technique | 9/15 |
| GE-20260531-446fea | Quartz job data map is the correct mechanism for threading execution context through job listeners without CDI request scope | technique | 11/15 |
| GE-20260609-ef7dbe | Flyway NOT NULL + DEFAULT column not reflected in Hibernate drop-and-create — test fixtures must set the field explicitly | gotcha | 9/15 |
| GE-20260609-d93a6d | @ObservesAsync is a PARAMETER annotation — method-level placement silently has no effect | gotcha | 12/15 |
| GE-20260609-0bf5b9 | reduce((a, b) -> b) finds the last Stream element matching a filter without reversing the stream | technique | 10/15 |
| GE-20260609-75e00d | Package-private test constructor + @PostConstruct null guard enables CDI bean unit testing without a container | technique | 11/15 |
| GE-20260609-7600aa | Fixing a shared resolution method misses non-focal rendering paths | gotcha | 9/15 |
| GE-20260609-630b35 | Uni.createFrom().runnable() does not exist in Mutiny — use Uni.createFrom().<Void>item(Supplier) instead | gotcha | 9/15 |
| GE-20260609-9ee2ad | Qhorus ChannelService.create() does not fire ChannelInitialisedEvent — callers must call gateway.initChannel() explicitly | gotcha | 13/15 |
| GE-20260609-78dc3a | Mutiny memoize failure eviction must be chained BEFORE memoize().indefinitely(), not after | technique | 12/15 |
| GE-20260609-d6cabc | TCP probe in test server consumes ServerSocket.accept() before real WebSocket client connects | gotcha | 13/15 |
| GE-20260609-54d3c7 | BufferedReader on raw ServerSocket reads ahead past HTTP headers into WebSocket frame data | gotcha | 12/15 |
| GE-20260609-878c41 | JDK HttpClient.newWebSocketBuilder() silently hangs against plain HTTP/1.1 ServerSocket — HTTP/2 negotiation never completes | gotcha | 11/15 |
| GE-20260609-f0d149 | ocraft ImageData.from() requires data ByteString with exact byte count — appears optional but throws if wrong size | undocumented | 10/15 |
| GE-20260609-f14f75 | SynchronousQueue enforces depth-0 send/receive pairing for strict request/response protocols | technique | 10/15 |
| GE-20260609-a8aa64 | Fluent chain escape in decorator pattern — wrapper's build() override silently never fires | gotcha | 11/15 |
| GE-20260609-4c6577 | Separate @ConfigRoot at sub-prefix creates ghost entries in @WithParentName map | gotcha | 9/15 |
| GE-20260609-49e48c | SupervisorAgentService bypasses WorkflowAgentsBuilder SPI — setWorkflowAgentsBuilder cannot intercept it | gotcha | 8/15 |
| GE-20260609-23438e | Upstream SPI wrapping for config override — intercept without bypassing declarative flow | technique | 10/15 |
| GE-20260609-1ba140 | @Produce(ServiceStartBuildItem.class) forces execution of BuildSteps with unconsumed MultiBuildItems | undocumented | 9/15 |
| GE-20260609-dac1a3 | @CacheResult cache key omits tenancyId — cached data leaks across tenants | gotcha | 12/15 |
| GE-20260609-49bd08 | Static Panache entity calls bypass injected store tenant filtering | gotcha | 12/15 |
| GE-20260609-a23a8b | TenantContextRunner must save/restore TenantHolder when CDI request context already active | gotcha | 11/15 |
| GE-20260609-086833 | quarkus-vertx does NOT include Vert.x WebClient — need smallrye-mutiny-vertx-web-client separately | gotcha | 9/15 |
| GE-20260609-62a1a7 | H2 MERGE WHEN NOT MATCHED races under concurrent transactions — synchronized + separate REQUIRES_NEW CDI bean prevents PK violation | gotcha | 11/15 |
| GE-20260607-ad3d62 | ledger_subject_sequence missing in H2 tests after casehub-ledger snapshot introduced LedgerSequenceAllocator | gotcha | 13/15 |
| GE-20260609-77a6f9 | casehub-work SNAPSHOT @RequestScoped CurrentPrincipal displaces @DefaultBean test mock — null tenancyId on Vert.x threads | gotcha | 13/15 |
| GE-20260609-77a6f9 | casehub-work SNAPSHOT @RequestScoped CurrentPrincipal displaces @DefaultBean test mock — null tenancyId on Vert.x threads | gotcha | 13/15 |
| GE-20260609-18a0b1 | quarkus.index-dependency for a JAR that ships META-INF/jandex.idx double-scans it — breaks CDI bean resolution | gotcha | 10/15 |
| GE-20260609-bc9bab | ConcurrentHashMap.put() happens-before only covers future get() calls — not code that obtained the value reference before the put() | gotcha | 13/15 |
| GE-20260609-0e178e | ProjectionResult.isEmpty() is cursor-based, not state-based — filtering projections produce isEmpty()==false even when no messages matched | gotcha | 10/15 |
| GE-20260610-583563 | Fail-closed classifier paths must derive all gate metadata from the domain type — never hardcode defaults | technique | 9/15 |
| GE-20260609-78dc3a | Mutiny memoize failure eviction must be chained BEFORE memoize().indefinitely(), not after | technique | 12/15 |
| GE-20260610-aef021 | Java type migration: streaming filter comparing migrated enum to un-migrated String silently always returns false | gotcha | 10/15 |
| GE-20260610-9f38b0 | JsonObject.getJsonObject() returns null for missing keys — no default overload | gotcha | 13/15 |
| GE-20260610-7b4955 | Quarkus @ConsumeEvent is compile-time — cannot dynamically subscribe to named Vert.x addresses | gotcha | 12/15 |
| GE-20260610-2f5604 | Recursive deep copy of Map<String,Object> stops at List values — nested maps inside lists are aliased | gotcha | 11/15 |
| GE-20260610-98066a | Read-modify-write on thread-safe store is not atomic — concurrent writers lose updates | gotcha | 11/15 |
| GE-20260610-2c47fb | Querying a store with a brand-new entity ID always returns empty — filter on existing IDs only | gotcha | 10/15 |
| GE-20260610-3e094b | volatile boolean freeze flag — post-init immutability without a separate read-only type | technique | 9/15 |
| GE-20260610-e6929a | Hibernate 7 @Filter is not applied to EntityManager.find() / Panache findById() — SQL pre-compiled at startup | gotcha | 14/15 |
| GE-20260610-711f61 | Panache Active Record per-request tenant isolation via static entity helper when system-actor contexts need cross-tenant access | technique | 12/15 |
| GE-20260610-952c8d | Two-assertion write-invariant test for child-entity tenant inheritance in multi-tenant systems | technique | 10/15 |
| GE-20260610-f1982c | @ApplicationScoped outer bean required for ContextNotActiveException catch to be reachable — @RequestScoped proxy throws before method entry | gotcha | 11/15 |
| GE-20260610-204ddb | Stale core module jar breaks CDI resolution — symptom mimics missing @DefaultBean but root cause is outdated Jandex index in .m2 | gotcha | 11/15 |
| GE-20260610-f990b2 | @Transactional(REQUIRES_NEW) on stores makes test fixture data invisible — tests must commit separately | gotcha | 10/15 |
| GE-20260610-09f7bd | Collections.unmodifiableMap() is a live view — computeIfAbsent() on the view throws UnsupportedOperationException | gotcha | 13/15 |
| GE-20260610-99d39c | jlama-core 0.8.4 PanamaTensorOperations.batchDotProduct throws UnsupportedOperationException: ARM_128 on Apple Silicon | gotcha | 10/15 |
| GE-20260610-1c73c1 | SNAPSHOT library update silently adds DB dependency — tests pass on feature branch CI, fail on main after merge | gotcha | 12/15 |
| GE-20260610-c003ba | Surefire 3.5.x rerunFailingTestsCount + Quarkus produces misleading 'ClassSelector [classLoader=null]' hiding real CDI boot failure | gotcha | 12/15 |
| GE-20260610-6297ce | Synchronous @Observes CDI bean silently clears in-memory state before @ObservesAsync observers can write, capping accumulation permanently | gotcha | 9/15 |
| GE-20260611-a42c0b | Quarkus JPA subclass @Inject EntityManager omits parent qualifier — silently uses wrong PU in multi-datasource | gotcha | 9/15 |
| GE-20260521-977e3e | Void @BuildStep in Quarkus extension is silently elided unless anchored with @Produce(ArtifactResultBuildItem.class) | undocumented | 11/15 |
| GE-20260611-622b3f | CDI @Priority values documented in interface javadoc but never added to implementations — enricher ordering silently wrong | gotcha | 9/15 |
| GE-20260611-d34557 | JPA @PrePersist vs explicit enricher call — dual-persistence implementations silently diverge on hash coverage | gotcha | 11/15 |
| GE-20260611-dedf69 | Two-phase signing pattern — prepareKey then sign — separates key material from cryptographic seal for enricher dependencies | technique | 10/15 |
| GE-20260612-171776 | Quarkus @Entity subclass validation needs ValidationPhaseBuildItem — JPA hierarchy not resolved at AdditionalBean phase | gotcha | 9/15 |
| GE-20260612-ed9ff0 | @ConfigProperty on a prefix already owned by @ConfigMapping causes SRCFG00014 at startup | gotcha | 12/15 |
| GE-20260612-af3c19 | WireMock no-stubs-404 test needs a positive getRequestedFor verify — negative assertions alone are insufficient | technique | 9/15 |
| GE-20260610-99d39c | jlama-core 0.8.4 PanamaTensorOperations.batchDotProduct throws UnsupportedOperationException: ARM_128 on Apple Silicon | gotcha | 10/15 |
| GE-20260612-fa0894 | Mutiny Multi.createFrom().emitter() is lazy — subscribe-first catch-up-then-live SSE pattern has a message gap | gotcha | 14/15 |
| GE-20260612-ce4271 | MutableCurrentPrincipal @ApplicationScoped state leaks between @QuarkusTest classes — silent empty results | gotcha | 12/15 |
| GE-20260612-40ee33 | quarkus.scheduler.enabled=false removes the Scheduler CDI bean — use start-mode=halted for programmatic scheduling | gotcha | 10/15 |
| GE-20260612-c24e9d | Ledger save pipeline re-computes Merkle hash after modifying entry fields — caller hash silently overwritten | gotcha | 11/15 |
| GE-20260612-79d73b | Ollama format=json enforces structurally valid JSON at sampling level — bypasses small model instruction-following failures | technique | 9/15 |
| GE-20260612-9ff1c6 | Programmatic worker binding added to existing YamlCaseHub fires on the initial empty-context event — plan item goes RUNNING before full context arrives | gotcha | 13/15 |
| GE-20260612-bd3b4d | Degenerate CBR: trust-scored routing is Retain+Reuse only — Retrieve and Revise are missing | technique | 13/15 |
| GE-20260612-1100fe | mvn test -pl <child> passes while installed runtime jar hides a cross-module API break | gotcha | 10/15 |
| GE-20260612-f6362e | ConcurrentHashMap.computeIfAbsent does not cache null — mapping function re-invoked on every call when absent | gotcha | 9/15 |
| GE-20260612-d335ce | @InjectMock ManagedExecutor works in @QuarkusTest — MicroProfile interface is fully replaceable via Quarkus mock machinery | undocumented | 9/15 |
| GE-20260612-c3b611 | SmallRye Config 'Unrecognized configuration key... will be ignored' warning is cosmetic — @ConfigProperty injection still succeeds | undocumented | 9/15 |
| GE-20260612-87d173 | ZIP content hash must be computed after all entries are appended — hash-before-final-entry silently produces wrong integrity value | gotcha | 8/15 |
| GE-20260612-279b44 | CDI bean ordering non-determinism causes silent registry key collision — symptoms mimic scheduler contamination | gotcha | 14/15 |
| GE-20260609-78dc3a | Mutiny memoize failure eviction must be chained BEFORE memoize().indefinitely(), not after | technique | 12/15 |
| GE-20260612-889bd4 | Using configurable-separator Path record as a HashMap key silently misses lookups — use path.value() instead | technique | 10/15 |
| GE-20260609-9ee2ad | Qhorus ChannelService.create() does not fire ChannelInitialisedEvent — callers must call gateway.initChannel() explicitly | gotcha | 13/15 |
| GE-20260612-8e925b | Quarkus quarkus.hibernate-orm.<pu-name>.sql-load-script for named PU — import.sql only runs for the default PU | gotcha | 10/15 |
| GE-20260612-4f9a47 | Quarkus REST client interface with @Path at class level silently registers as a server resource — shadows the real endpoint | gotcha | 12/15 |
| GE-20260612-c67513 | CDI @Produces @ApplicationScoped fails for Java records — records are final and cannot be proxied | gotcha | 9/15 |
| GE-20260529-b994c2 | Uni.createFrom().item(supplier) with emitOn() — supplier still runs on the subscription thread | gotcha | 12/15 |
| GE-20260612-1f4ed8 | JPA JOINED inheritance field shadowing + Hibernate bytecode enhancement: base class NOT NULL fails despite subclass field being set | gotcha | 12/15 |
| GE-20260613-3ff4bb | @DefaultBean extending @Alternative silently provides parent-type injection points — removing inheritance causes runtime UnsatisfiedResolutionException | gotcha | 11/15 |
| GE-20260613-8845fa | flyway_scan.py returns globally-safe V-number, not per-module — must cross-check FLYWAY.md for module ranges | gotcha | 8/15 |
| GE-20260613-3fa95a | Two-path renderer: structural assembly reads source record directly, bypassing the LLM payload hash | gotcha | 12/15 |
| GE-20260613-53e590 | TEMPLATE_HASH covers only PROMPT_TEMPLATE — RESPONSE_FORMAT schema descriptions are not cache-invalidating | gotcha | 10/15 |
| GE-20260613-718a57 | Format-discriminated descriptor payload: make the hash input format-aware rather than stripping at the LLM call boundary | technique | 10/15 |
| GE-20260613-3fa95a | Two-path renderer: structural assembly reads source record directly, bypassing the LLM payload hash | gotcha | 12/15 |
| GE-20260613-095ce5 | Jandex AnnotationInstance.value() returns null for defaulted attributes — use valueWithDefault() | gotcha | 14/15 |
| GE-20260613-1e5ba4 | LangChain4j EmbeddingModel does not implement TokenCountEstimator — use character-based DocumentSplitters.recursive(int, int) | gotcha | 11/15 |
| GE-20260613-9e0a5b | Two @DefaultBean implementations of the same CDI type cause ambiguity at Quarkus augmentation | gotcha | 9/15 |
| GE-20260613-c29bb8 | SseEventSink.send() is async — synchronous sink.close() immediately after throws 'Response already written' | gotcha | 8/15 |
| GE-20260613-6527d0 | ChannelGateway.fanOut() fires backend.post() on a virtual thread INSIDE @Transactional — SSE/push events precede DB commit | gotcha | 9/15 |
| GE-20260613-a5983e | @Transactional on a void JAX-RS SSE method commits when the method body returns — before the sink stays open | undocumented | 8/15 |
| GE-20260613-ba9e19 | Generic bound on protected nested class causes cross-package compilation failure — error misdirects toward field access | gotcha | 9/15 |
| GE-20260614-4ec509 | Mutiny Uni.join().all() has no partial-success mode — andCollectFailures still throws | gotcha | 12/15 |
| GE-20260614-94c366 | quarkus-langchain4j-ollama added via Maven test-scope profile requires mvn clean to invalidate augmentation cache | gotcha | 12/15 |
| GE-20260614-1ece0f | quarkus-langchain4j Ollama REST client default timeout is 10s — too short for local LLMs | undocumented | 10/15 |
| GE-20260614-337397 | quarkus-langchain4j Ollama extension registers @Default ChatModel — clashes with @DefaultBean fallback | gotcha | 12/15 |
| GE-20260614-21317a | Optional.ifPresent() inside try/catch silently reclassifies lambda exceptions as the catch-block's subject | gotcha | 11/15 |
| GE-20260614-efee3b | SyntheticBeanBuildItem without addInjectionPoint compiles and deploys but fails at runtime | gotcha | 11/15 |
| GE-20260614-b97659 | Java function workers silently never execute in @QuarkusTest — NoOpWorkerExecutionManager wins when casehub-engine-scheduler-quartz is not Jandex-indexed | gotcha | 11/15 |
| GE-20260614-669531 | Testcontainers custom networks on Podman macOS return 'Invalid Upgrade header' for host HTTP calls | gotcha | 13/15 |
| GE-20260614-92bd9e | Testcontainers withCopyFileToContainer bypasses Podman virtiofs path restrictions | technique | 10/15 |
| GE-20260520-c0e5b4 | Podman on macOS requires explicit DOCKER_HOST for Testcontainers — no /var/run/docker.sock without podman-mac-helper | gotcha | 13/15 |
| GE-20260614-b94048 | SPLADE cocondenser-ensembledistil is CC NonCommercial — permissive alternative at equivalent quality | gotcha | 9/15 |
| GE-20260614-d9a38f | Xenova HuggingFace ONNX exports return 401 even when source model is public | undocumented | 8/15 |
| GE-20260614-eaa3e7 | @BeforeAll System.setProperty() arrives after @Startup @PostConstruct in @QuarkusTest | gotcha | 11/15 |
| GE-20260614-42f5ca | getClass().getSimpleName() on @ApplicationScoped CDI bean returns proxy class name | gotcha | 9/15 |
| GE-20260615-6c4767 | Adding a custom CDI qualifier to @ApplicationScoped removes @Default — unqualified @Inject on the concrete type fails | gotcha | 10/15 |
| GE-20260615-0d2eda | langchain4j-embeddings uses independent versioning from main langchain4j — version 1.14.1 does not exist | gotcha | 12/15 |
| GE-20260615-0d2eda | langchain4j-embeddings uses independent versioning from main langchain4j — version 1.14.1 does not exist | gotcha | 12/15 |
| GE-20260615-d065bf | Two @Startup @ApplicationScoped Quarkus beans have no guaranteed initialization order — @PostConstruct side effects are unreliable across beans | gotcha | 11/15 |
| GE-20260615-d065bf | Two @Startup @ApplicationScoped Quarkus beans have no guaranteed initialization order — @PostConstruct side effects are unreliable across beans | gotcha | 11/15 |
| GE-20260615-c234fc | @DefaultBean in a module without quarkus-arc dependency is silently ignored — no-op bean never suppressed | gotcha | 10/15 |
| GE-20260615-c5340d | Reproduce engine bugs in the consumer app, not the engine — engine CI green does not mean consumer apps work | technique | 9/15 |
| GE-20260615-514e8b | casehub-engine-blackboard as test-scope dep brings CDI beans with unsatisfied engine SPI deps — 34 deployment failures | gotcha | 11/15 |
| GE-20260615-83f6cb | Default interface method as bridge consolidator — combine two-step activation checks across many implementors | technique | 8/15 |
| GE-20260615-537b99 | Worker.Builder.function() takes Function<Map,WorkerResult> — NOT Function<CaseContext,Map>; use constructor for full context access | undocumented | 9/15 |
| GE-20260615-d008ea | EndpointPropertyKeys.URL does not apply to KAFKA — only HTTP, GRPC, MCP, CAMEL, QHORUS | gotcha | 9/15 |
| GE-20260615-388a35 | EndpointCapability.RECEIVE is wrong for poll streams — use QUERY | gotcha | 10/15 |
| GE-20260615-00ff7a | Fire CDI Event<T> from registry writes to decouple provisioners from transport implementations | technique | 12/15 |
| GE-20260615-00ff7a | Fire CDI Event<T> from registry writes to decouple provisioners from transport implementations | technique | 12/15 |
| GE-20260531-70e07c | Quarkus test-profile arc.exclude-types does not apply to production augmentation — mvn test passes, mvn install fails | gotcha | 10/15 |
| GE-20260616-d70e7e | quarkus.arc.selected-alternatives silently accepts non-@Alternative beans, leaving CDI ambiguity unresolved | gotcha | 12/15 |
| GE-20260616-716524 | mvn quarkus:build CLI goal uses stale target/classes resources — config changes not picked up | gotcha | 9/15 |
| GE-20260616-a67eec | quarkus-mcp-server @Tool methods return domain objects directly — @JsonInclude handles serialization; no Map construction needed | gotcha | 9/15 |
| GE-20260616-6f1743 | AtomicReference to capture values across Mutiny Uni chain when chain switches threads via runSubscriptionOn | technique | 10/15 |
| GE-20260616-8b9da9 | Quarkus service classes don't inherit Logger — each class needs its own static Logger field | gotcha | 8/15 |
| GE-20260616-aaf9b8 | H2 MERGE USING subquery: column aliases matching PostgreSQL type names are parsed as type casts | gotcha | 8/15 |
| GE-20260616-e04575 | Detect live JDBC dialect via DatabaseMetaData instead of @ConfigProperty(db-kind) for named-datasource compatibility | technique | 8/15 |
| GE-20260520-c0e5b4 | Podman on macOS requires explicit DOCKER_HOST for Testcontainers — no /var/run/docker.sock without podman-mac-helper | gotcha | 13/15 |
| GE-20260616-bb1a1b | @QuarkusTest benchmark silently loads MockEngine — EmulatedGame throughput invisible from GameLoopBenchmarkTest | gotcha | 11/15 |
| GE-20260616-bc7911 | Millisecond resolution is too coarse for sub-millisecond JVM benchmarks — use nanoseconds with µs display | technique | 9/15 |
| GE-20260529-b994c2 | Uni.createFrom().item(supplier) with emitOn() — supplier still runs on the subscription thread | gotcha | 12/15 |
| GE-20260616-028d43 | Mutiny Multi.createFrom().empty() completes synchronously on subscribe — no ACTIVE-state window in tests | gotcha | 9/15 |
| GE-20260616-57201e | Write volatile field BEFORE AtomicReference CAS to guarantee cross-thread visibility without additional synchronisation | technique | 10/15 |
| GE-20260616-de0e0c | DefaultClaudeAsyncClient.cleanup() calls turnSink.tryEmitComplete() — timeout-triggered close() causes stream COMPLETION not FAILURE | undocumented | 11/15 |
| GE-20260616-3d2605 | ReconciliationLoop CAS race silently drops fault mutations when multiple nodes fail in same cycle | gotcha | 12/15 |
| GE-20260616-780f2e | ImmutableDesiredStateGraph.withoutNode() destroys all dependency edges — RemoveNode + AddNode does not restore graph topology | gotcha | 12/15 |
| GE-20260616-312ba1 | @WithSession (Quarkus Hibernate Reactive Panache) requires a Vert.x safe (duplicated) sub-context — worker pool threads fail even with a Vert.x context | gotcha | 13/15 |
| GE-20260616-eb98d8 | ProvisioningException from ReactiveWorkerProvisioner.provision() marks the binding 'remains eligible' — triggers a ~3s retry loop that starves signal processing | gotcha | 10/15 |
| GE-20260616-240c04 | ReactiveMessageLedgerEntryRepository.findLatestByCorrelationId queries LedgerEntry.subjectId, not MessageLedgerEntry.channelId — seeds with only channelId set return silently empty | gotcha | 11/15 |
| GE-20260616-99484f | Uni.combine() runs blocking IO (worker pool) and reactive DB lookup (event loop) concurrently without Vert.x context violations | technique | 12/15 |
| GE-20260616-036128 | casehub-ledger JpaActorTrustScoreRepository is @Alternative — NoOpActorTrustScoreRepository silently swallows all trust score reads and writes | gotcha | 12/15 |
| GE-20260616-17187e | casehub-ledger TrustGateService delegates via TrustScoreSource SPI — not directly to ActorTrustScoreRepository | undocumented | 9/15 |
| GE-20260616-101fc0 | casehub-ledger plain-SQL table ledger_subject_sequence gains tenancy_id column in SNAPSHOT — import-qhorus.sql DDL must be updated manually | gotcha | 12/15 |
| GE-20260616-e15321 | JAX-RS @Path annotation shadows io.casehub.platform.api.path.Path — cannot import both in a REST resource | gotcha | 9/15 |
| GE-20260501-0586a4 | Awaitility during() asserts a count is stable — prevents false-pass when concurrent events arrive just after the condition is met | technique | 10/15 |
| GE-20260616-0175da | ReactiveUtils.runOnSafeVertxContext silently no-ops with mock Vertx | gotcha | 11/15 |
| GE-20260616-fd338a | macOS FSEvents delivers catch-up events when DirectoryWatcher starts | gotcha | 10/15 |
| GE-20260616-bb6aac | directory-watcher fileHashing(false) misclassifies DELETE as MODIFY on macOS | gotcha | 8/15 |
| GE-20260616-bb45d5 | Testcontainers 2.x ignores docker.host property — Podman socket requires DOCKER_HOST env var | gotcha | 9/15 |
| GE-20260616-bdde66 | Qdrant Java client async methods return Guava ListenableFuture — not CompletableFuture | gotcha | 10/15 |
| GE-20260617-9b21f8 | SmallRye Config SRCFG00040: empty string property value is treated as null for non-Optional<String> fields | gotcha | 11/15 |
| GE-20260617-36c6b5 | @Blocking required on quarkus-rest JAX-RS handlers that contain polling loops — omitting it starves the event loop and blocks concurrent requests | technique | 11/15 |
| GE-20260617-cb0731 | RESTEasy SseEventSource fires event handlers for SSE comment-only frames — violates SSE spec | gotcha | 11/15 |
| GE-20260617-c2ceb3 | @Transactional on RESTEasy Reactive void SSE method is load-bearing for virtual-thread dispatch — removing it freezes the event loop | gotcha | 11/15 |
| GE-20260617-b45911 | BlockingQueue.poll(timeout) as unified SSE keepalive, orphan detection, and max-duration primitive on virtual threads | technique | 10/15 |
| GE-20260617-397d41 | quarkus-rest-client-reactive does not exist in Quarkus 3.x — correct artifact is quarkus-rest-client | gotcha | 9/15 |
| GE-20260617-0c1498 | SseEventSource.reconnectingEvery(Long.MAX_VALUE, MILLISECONDS) — disable auto-reconnect in SSE integration tests | technique | 8/15 |
| GE-20260617-b5372b | Maven sub-module test run doesn't recompile siblings — stale bytecode causes NoSuchMethodError diagnosed as API mismatch | gotcha | 12/15 |
| GE-20260617-0fa804 | Reflection-based compat shim for Java binary method return type change across dependency versions | technique | 11/15 |
| GE-20260617-0fa804 | Reflection-based compat shim for Java binary method return type change across dependency versions | technique | 11/15 |
| GE-20260617-e3bedc | DeserializationProblemHandler.handleUnknownTypeId() has no access to sibling JSON fields | gotcha | 10/15 |
| GE-20260617-13de83 | context.registerSubtypes() does not feed a custom @JsonTypeIdResolver — silent type fidelity loss | gotcha | 11/15 |
| GE-20260617-92fdd9 | Compound type ID with embedded fallback for extensible polymorphic hierarchies | technique | 10/15 |
| GE-20260617-6c1e8e | Jackson tree copy as polymorphic copy mechanism — avoids builder type-slicing | technique | 9/15 |
| GE-20260617-d18081 | LangChain4j 1.x: implementing both ChatModel and StreamingChatModel requires explicit overrides for all four shared default methods | gotcha | 10/15 |
| GE-20260617-54b75b | Hibernate Reactive Panache repo.update() converts positional ?N params to named params based on field names — unbound at runtime | gotcha | 13/15 |
| GE-20260609-77a6f9 | casehub-work SNAPSHOT @RequestScoped CurrentPrincipal displaces @DefaultBean test mock — null tenancyId on Vert.x threads | gotcha | 13/15 |
| GE-20260617-6d8baf | QuarkMind: PluginOutcomeAuditor (per-tick C3) and GameOutcomeRecorder (per-game C5) are distinct ledger paths — confusing them corrupts architecture docs | gotcha | 8/15 |
| GE-20260617-6b01c4 | H2 2.x MVStore MERGE INTO is not concurrent-safe for first-inserts | gotcha | 12/15 |
| GE-20260617-03c1a3 | H2 MODE=PostgreSQL supports ON CONFLICT DO NOTHING but not ON CONFLICT (columns) DO NOTHING | undocumented | 12/15 |
| GE-20260617-daa4cb | MongoDB $setOnInsert and $inc on the same field in findOneAndUpdate — ambiguous behavior, use $inc alone with arithmetic offset | gotcha | 10/15 |
| GE-20260617-127601 | WorkerResult convenience factories erase outcome field — applyOutputSchema silently replaces Declined/Failed with Success | gotcha | 11/15 |
| GE-20260618-73a023 | H2 JDBC getMetaData().getURL() drops connection properties — MODE=PostgreSQL not detectable from URL | gotcha | 13/15 |
| GE-20260618-174019 | H2 MVStore MERGE INTO lacks index-entry locking — concurrent first-inserts race; plain INSERT does not | gotcha | 11/15 |
| GE-20260605-e202fd | H2 MODE=PostgreSQL rejects INSERT ON CONFLICT DO UPDATE RETURNING despite claiming PostgreSQL compatibility | gotcha | 10/15 |
| GE-20260605-e202fd | H2 MODE=PostgreSQL rejects INSERT ON CONFLICT DO UPDATE RETURNING despite claiming PostgreSQL compatibility | gotcha | 10/15 |
| GE-20260618-0ed34c | H2 LOCK_MODE=1 has no effect with MVStore — concurrent MERGE races persist | gotcha | 13/15 |
| GE-20260618-03a482 | ControlMessageParser.parse() returns null for unrecognised types — unguarded switch NPEs | gotcha | 11/15 |
| GE-20260618-a0f1e0 | --verbose is required for incremental AssistantMessage streaming in --output-format stream-json | undocumented | 12/15 |
| GE-20260618-c4f95a | ClaudeAsyncClient.close() blocks a Reactor bounded-elastic thread for up to 5 seconds per call | gotcha | 13/15 |
| GE-20260618-268aab | Use /bin/cat subprocess to test blocking readLine() loops without a real binary | technique | 10/15 |
| GE-20260618-451d25 | Panache MongoDB mongoCollection() returns PanacheMongoEntityBase at compile time — findOneAndUpdate needs downcast | gotcha | 10/15 |
| GE-20260618-fcb51b | Vert.x registerDefaultCodec throws in @QuarkusTest when event bus is shared across restarts | gotcha | 11/15 |
| GE-20260618-451d25 | Panache MongoDB mongoCollection() returns PanacheMongoEntityBase at compile time — findOneAndUpdate needs downcast | gotcha | 10/15 |
| GE-20260618-a50133 | Upstream SNAPSHOT record deletion breaks downstream on different event bus addresses — type used as payload on addresses unrelated to the one removed | gotcha | 10/15 |
| GE-20260618-af5596 | Write correlation cache BEFORE dispatching to message handlers — prevents response-arrives-before-cache race | technique | 11/15 |
| GE-20260618-303fa2 | QuarkusTest: CaseEngine worker thread updates CDI singletons after gameTick() returns — @BeforeEach clear races async plugin execution | gotcha | 11/15 |
| GE-20260618-2f7442 | All @QuarkusTest broken by Hibernate SemanticException in casehub-engine-scheduler-quartz StatusEmitterInvoker | gotcha | 12/15 |
| GE-20260618-248ce7 | Agent.build() bakes ChatModel once — @InjectMock on ChatModelProvider is silently ignored after first augment() | gotcha | 11/15 |
| GE-20260618-c552c3 | @InjectMock on @ApplicationScoped bean triggers Quarkus CDI restart → BlackboardEventCodecRegistrar double-registers Vert.x codecs → all subsequent @QuarkusTest classes fail | gotcha | 13/15 |
| GE-20260618-a7a383 | LangChain4J 1.14.1 AiMessage and ChatResponse cannot be Mockito-mocked — use real constructors/builders | gotcha | 9/15 |
| GE-20260618-5008f5 | @Alternative @Priority(10) CDI test bean avoids Quarkus CDI restart caused by @InjectMock | technique | 12/15 |
| GE-20260618-8526c8 | ChatModel.doChat(ChatRequest) is the override point for test doubles — not chat(ChatRequest) | technique | 9/15 |
| GE-20260618-fe7c8e | WorkerFunction.AgentExec and WorkerProvisioner are completely different engine execution paths — cannot substitute | undocumented | 10/15 |
| GE-20260618-d244e2 | Hibernate 6 JPQL arithmetic on MIN/MAX aggregates in HAVING is silently accepted by H2 but rejected by PostgreSQL | gotcha | 12/15 |
| GE-20260518-069f64 | Calling @Transactional method via `this` inside Mutiny lambda silently bypasses CDI proxy — use CDI self-injection | gotcha | 12/15 |
| GE-20260618-d244e2 | Hibernate 6 JPQL arithmetic on MIN/MAX aggregates in HAVING is silently accepted by H2 but rejected by PostgreSQL | gotcha | 12/15 |
| GE-20260618-f48e9b | Mutiny .ifNoItem().after().fail() throws io.smallrye.mutiny.TimeoutException, not java.util.concurrent.TimeoutException | gotcha | 13/15 |
| GE-20260618-d81cef | Hibernate dirty-check flushes PanacheEntity field writes inside Panache.withSession() — even for in-memory test stores | gotcha | 12/15 |
| GE-20260618-08cb96 | Named Hibernate ORM persistence unit requires both @PersistenceUnit qualifier AND packages config for entity discovery | gotcha | 11/15 |
| GE-20260618-979c68 | @ConfigMapping strict validation rejects properties consumed only by @IfBuildProperty under the same prefix | gotcha | 9/15 |
| GE-20260618-9b08e4 | quarkus-messaging-kafka — Quarkus 3.x artifact renamed from quarkus-smallrye-reactive-messaging-kafka | gotcha | 9/15 |
| GE-20260618-2a7b8a | quarkus-camel-bom at root pom forces Jetty 12 across the entire build — breaks WireMock 3.x | gotcha | 9/15 |
| GE-20260618-a677f1 | java.net.http.HttpClient.send() does NOT throw for 4xx/5xx — returns HttpResponse with statusCode() | gotcha | 10/15 |
| GE-20260618-220afe | HttpClient.send() throws InterruptedException — cannot propagate through Consumer<T>.accept() in forEach lambda | gotcha | 9/15 |
| GE-20260618-11677d | @QuarkusTest in library modules needs quarkus-arc compile dep — generate-code goals alone are insufficient | gotcha | 8/15 |
| GE-20260618-11251a | byte[] + EventFormatProvider.deserialize() — correct CloudEvents deserialization in JAX-RS (not auto-binding) | technique | 9/15 |
| GE-20260618-397bf7 | CDI @Nonbinding qualifier prevents multiple @Produces methods — must use InjectionPoint dispatch | gotcha | 11/15 |
| GE-20260618-fe1853 | Float-to-double threshold comparison silently fails at boundary values | gotcha | 9/15 |
| GE-20260618-d84391 | CDI @Decorator with constructor injection enables pure Java unit tests via Event<T> stub | technique | 9/15 |
| GE-20260618-2bc371 | OkHttp MockWebServer silent timeout with Quarkus/Vert.x REST client | gotcha | 13/15 |
| GE-20260618-c5d2d8 | JDK HttpServer as zero-dependency mock server for Quarkus REST client testing | technique | 10/15 |
| GE-20260601-fcf0d9 | Two @DefaultBean beans for the same type → Quarkus AmbiguousResolutionException, not Unsatisfied | gotcha | 12/15 |
| GE-20260601-fcf0d9 | Two @DefaultBean beans for the same type → Quarkus AmbiguousResolutionException, not Unsatisfied | gotcha | 12/15 |
| GE-20260619-fe34fc | Hibernate named query gains a parameter in one repo — sibling repo call site silently unbound until runtime | gotcha | 12/15 |
| GE-20260619-479b69 | Static entity factory creates JPA child entities without multi-tenancy fields — NOT NULL INSERT fails | gotcha | 10/15 |
| GE-20260619-c99452 | Broken pipe on subprocess stdin when process exits before write completes | gotcha | 9/15 |
| GE-20260619-f8b50c | Install engine module from specific git commit to match published SNAPSHOT | technique | 8/15 |
| GE-20260620-29b8fc | Quarkus eagerly starts @QuarkusTestResource from @Disabled test classes — breaks other tests | gotcha | 11/15 |
| GE-20260620-768950 | WebSocket buildAsync().join() completes client-side before Quarkus @OnOpen fires — causes silent broadcast drop on slow CI | gotcha | 11/15 |
| GE-20260620-04450c | waitForSession() barrier pattern — eliminate @OnOpen registration races in WebSocket integration tests | technique | 9/15 |
| GE-20260620-9d043b | CDI @Decorator double-application through blocking-to-reactive bridge — idempotency guard via domain enum | gotcha | 12/15 |
| GE-20260620-66bce6 | Java record field inserted mid-position breaks positional callers across SNAPSHOT boundary — NoSuchMethodError only on CI | gotcha | 11/15 |
| GE-20260621-8f3c3a | CaseHub engine WritablePanelImpl shallow-copies initial context — Map.of() sub-maps throw UnsupportedOperationException on sub-path signals | gotcha | 11/15 |
| GE-20260621-629712 | Canonical CloudEvent adapter pattern — 6 rules for CDI async adapters | technique | 12/15 |
| GE-20260621-cb4492 | drools-engine artifact does not exist at Drools 10.1.0 — use drools-model-codegen instead | gotcha | 9/15 |
| GE-20260621-069194 | KieHelper removed from Drools 10 — no replacement utility class | gotcha | 8/15 |
| GE-20260621-629712 | Canonical CloudEvent adapter pattern — 6 rules for CDI async adapters | technique | 12/15 |
| GE-20260622-e779f1 | casehub-qhorus StoredMessageTypePolicy enforces COMMAND/QUERY only — all other types get advisory-only treatment | gotcha | 11/15 |
| GE-20260622-580d45 | quarkus.security.auth.enabled-in-dev-mode=false disables @RolesAllowed enforcement in dev without a real OIDC server | technique | 12/15 |
| GE-20260622-71d4de | Share ExecutorService at @ApplicationScoped bean level with @PreDestroy — per-call Executors.newSingleThreadExecutor() leaks thread pools | gotcha | 10/15 |
| GE-20260623-02d4f4 | CI failure blamed on stale SNAPSHOT — actual cause is 401 on secondary Maven repository entry | gotcha | 9/15 |
| GE-20260621-629712 | Canonical CloudEvent adapter pattern — 7 rules for CDI async adapters | technique | 12/15 |
| GE-20260621-629712 | Canonical CloudEvent adapter pattern — 7 rules for CDI async adapters | technique | 12/15 |
| GE-20260623-c651a1 | Removing @Alternative from one bean in a multi-implementation CDI chain silently changes resolution — no AmbiguousResolutionException | gotcha | 12/15 |
| GE-20260623-22f1f7 | casehub-qhorus QhorusInboundCurrentPrincipal Javadoc claims OidcCurrentPrincipal has @Priority(100) — it doesn't; two unqualified beans → AmbiguousResolutionException | gotcha | 11/15 |
| GE-20260623-24ab25 | %dev.quarkus.oidc.enabled=false does not apply in @QuarkusTest — tests use %test profile, OIDC starts and attempts discovery | gotcha | 10/15 |
| GE-20260623-e9ac8d | Use @PermitAll (not unannotated) for intentionally public endpoints when adding a security framework to an existing app | technique | 9/15 |
| GE-20260623-22f1f7 | casehub-qhorus QhorusInboundCurrentPrincipal Javadoc claims OidcCurrentPrincipal has @Priority(100) — it doesn't; two unqualified beans → AmbiguousResolutionException | gotcha | 11/15 |
| GE-20260623-9c5d06 | Inferred lambda parameter type does not create a needed import — impsort rejects unused import | gotcha | 8/15 |
| GE-20260623-eb19c0 | mvn -U with GitHub Packages 401 silently corrupts local SNAPSHOT jars | gotcha | 11/15 |
| GE-20260623-3ecb0f | AgentDescriptorValidator.isBanned() bans newlines in briefing — YAML literal block scalar fails validation | gotcha | 9/15 |
| GE-20260623-4072ce | jackson-databind alone causes @QuarkusTest class-loading failure in downstream modules — quarkus-jackson provides the CDI ObjectMapper producer | gotcha | 11/15 |
| GE-20260623-4613f4 | quarkus.security.jaxrs.deny-unannotated-endpoints does not exist — correct property is quarkus.security.deny-unannotated-members | gotcha | 12/15 |
| GE-20260623-941ade | quarkus.http.auth.permission.*.policy=deny on /* blocks ALL requests — @RolesAllowed becomes unreachable dead code | gotcha | 12/15 |
| GE-20260623-5b192f | DenyUnannotatedPredicate only covers classes with at least one annotated method — new resource classes with zero annotations are not protected | technique | 9/15 |
| GE-20260623-18f8c0 | @TestSecurity method-level annotation applies to entire test lifecycle including @BeforeEach — use direct Panache persistence for RBAC boundary test setup | technique | 9/15 |
| GE-20260624-3324b6 | Worker.Builder.function(lambda) is ambiguous when Builder has both function(WorkerFunction) and function(Function) overloads | gotcha | 9/15 |
| GE-20260624-0b931d | casehub-worker-api Capability record rejects null inputSchema/outputSchema — old engine Capability allowed null | gotcha | 8/15 |
| GE-20260624-c86d12 | casehub-platform-api RetryPolicy(0, ...) throws IllegalArgumentException — use ExecutionPolicy.noRetry() for no-retry semantics | gotcha | 9/15 |
| GE-20260624-e3ffa7 | Local mvn install from feature branch silently overrides published SNAPSHOT — mvn -U cannot restore when GitHub Packages 401s | gotcha | 11/15 |
| GE-20260625-891c48 | quarkus.datasource.active=false is runtime-only — Hibernate build step still demands a configured datasource | gotcha | 13/15 |
| GE-20260625-97d014 | Composed Capabilities with Auto-Degrading Builder — SPI for variable-capability platforms | architectural | 10/15 |
| GE-20260625-5287ac | WEIGHTED_MAJORITY attestation aggregation silently masks contradicting verdicts on the same entry | gotcha | 12/15 |
| GE-20260625-85a3aa | Uni.combine().all().unis(emptyList) throws IllegalArgumentException — blocking equivalent silently returns empty | gotcha | 11/15 |
| GE-20260625-88c860 | casehub-iot DeviceEntity.capabilities() returns null values for Optional fields — Map.copyOf() throws NPE | gotcha | 10/15 |
| GE-20260625-d09c57 | Worker migration requires three-module dependency split — worker-api + engine-flow + engine-api | gotcha | 9/15 |
| GE-20260625-83ed54 | @Nested inner classes fail with @QuarkusTest — QuarkusClassLoader not propagated to nested test classes | gotcha | 11/15 |
| GE-20260625-a6bc3b | ReactiveWorkerProvisioner.provision() receives ALL capabilities, not the required set — SPI name misleads implementers | gotcha | 12/15 |
| GE-20260625-aaf3d4 | QuarkusTransaction.requiringNew() write + ambient CDI read = stale trust score — JPA L1 cache serves old entity | gotcha | 12/15 |
| GE-20260626-aa69fa | JTA REQUIRED propagation marks outer TX rollback-only on RuntimeException before caller can catch | gotcha | 12/15 |
| GE-20260626-25963a | Integer.MAX_VALUE ceiling division overflow — (size + batchSize - 1) / batchSize goes negative when batchSize is MAX_VALUE | gotcha | 11/15 |
| GE-20260626-9fba46 | No pure Java IRC server library exists on Maven Central — embedded test server is the only path | gotcha | 9/15 |
| GE-20260626-019b2d | CompletableFuture collector pattern for line-based protocol request/response coordination | technique | 10/15 |
| GE-20260626-323b4c | RFC 1459 AWAY has no passive notification — other clients only learn via RPL_AWAY on PRIVMSG or WHOIS | gotcha | 9/15 |
| GE-20260624-3324b6 | Worker.Builder.function(lambda) is ambiguous when Builder has both function(WorkerFunction) and function(Function) overloads | gotcha | 9/15 |
| GE-20260626-a37306 | Library jar with @ApplicationScoped beans silently overrides @DefaultBean alternatives in consuming app | gotcha | 10/15 |
| GE-20260626-0e976f | Test factory canned responses must match stub behavioral intent — not just field names | gotcha | 9/15 |
| GE-20260626-c21b02 | @DefaultBean silently suppressed by any Instance<T> peer — breaks multi-implementation SPI patterns | gotcha | 12/15 |
| GE-20260626-f0b274 | Guard record-field comparators with RecordComponent reflection count tests | technique | 9/15 |
| GE-20260626-dd667c | @QuarkusMain on a library class hijacks every consuming application's entry point | gotcha | 13/15 |
| GE-20260626-773613 | Ollama /api/embed returns 400 when input text exceeds model context length — no truncation, no partial result | gotcha | 9/15 |
| GE-20260626-15a2e1 | CorpusIngestionService checkpointCursors overwrites failed-scan cursor — corpus appears fully indexed when nothing was ingested | gotcha | 10/15 |
| GE-20260626-5074cf | CompletableFuture.orTimeout() silently fires immediately when Duration.toSeconds() truncates sub-second values to 0 | gotcha | 9/15 |
| GE-20260626-e0ecaf | SmallRye Config property expressions in application.properties resolve before @ConfigMapping — Optional<String> on the interface does NOT prevent startup failure | gotcha | 13/15 |
| GE-20260626-fce458 | ClientHeadersFactory silently ignored by RestClientBuilder.register() — requests go out without auth header, API returns 401 | gotcha | 15/15 |
| GE-20260626-c94109 | @LookupIfProperty for conditional CDI bean activation via Instance<> — cleaner than inert-bean pattern | technique | 11/15 |
| GE-20260627-8b0fb8 | Qdrant PrefetchQuery supports per-leg SearchParams — oversampling can target dense prefetch only in RRF hybrid queries | undocumented | 9/15 |
| GE-20260627-51e402 | @Alternative on a CDI bean silently suppresses all @DefaultBean beans of the same type — they vanish from the container entirely | gotcha | 13/15 |
| GE-20260627-8d321f | Template WorkItem creation fires lifecycle events with stale field values — post-creation entity mutation corrupts the audit trail | gotcha | 11/15 |
| GE-20260609-f0d149 | ocraft ImageData.from() requires data ByteString with exact byte count — appears optional but throws if wrong size | undocumented | 10/15 |
| GE-20260627-584787 | ocraft StartRaw.from() requires all 5 sub-fields — including StartRaw makes them all mandatory | gotcha | 10/15 |
| GE-20260627-4712de | nomic-embed-text treats Java class names and CDI annotations as generic tokens — keyword embedding search is catastrophically worse than substring matching | gotcha | 12/15 |
| GE-20260627-47c1eb | @RequestScoped CDI bean silently fails in Quarkus @ConsumeEvent handlers — no error, no WorkItem | gotcha | 10/15 |
| GE-20260627-f3476f | Arc.container().requestContext().isActive() for scope-safe CurrentPrincipal delegation in @ApplicationScoped beans | technique | 9/15 |
| GE-20260628-bc10ae | SC2 protocol server emulation — GameInfo request arrives before JoinGame, race-dependent fields unconfigured | gotcha | 9/15 |
| GE-20260628-a741a4 | Ocraft StartRaw.from() requires 8×1 placement grid minimum — 1×1 triggers integer division edge case | gotcha | 10/15 |
| GE-20260628-9159ce | Include library parsing layer in protobuf round-trip tests — schema-valid messages can fail library validation | technique | 10/15 |
| GE-20260628-75502d | Surefire retry errors mask the real root cause — retry runs show a different error than Run 1 | gotcha | 10/15 |
| GE-20260628-9159ce | Include library parsing layer in protobuf round-trip tests — schema-valid messages can fail library validation | technique | 10/15 |
| GE-20260628-3ea24f | Uni.createFrom().completionStage(() -> fireAsync(...)) couples Mutiny pipeline to CDI observer delivery — use .invoke() for fire-and-forget | gotcha | 11/15 |
| GE-20260628-1cdd26 | Instant.MAX overflows Hibernate TIMESTAMP conversion — ArithmeticException in JPQL parameters | gotcha | 9/15 |
| GE-20260628-e82f4b | JMM volatile acquire-release: reading data before flag permits stale data + fresh flag — permanent state corruption | gotcha | 8/15 |
| GE-20260628-c25bcb | QhorusMessageSignalBridge silently drops STATUS messages — only commitment-resolving types (RESPONSE/DONE/DECLINE/FAILURE) reach case context | gotcha | 11/15 |
| GE-20260628-e19735 | Engine never calls ReactiveWorkerProvisioner.terminate() — provisioner implementers must handle termination themselves via CaseLifecycleEvent | undocumented | 10/15 |
| GE-20260628-cabe4f | @IfBuildProfile + @Alternative + @Priority resolves CDI without selected-alternatives in indexed JARs | technique | 14/15 |
| GE-20260628-f5c99f | Functional interface abstraction masks required query parameters — tenancy-scoped lookup silently ignored | gotcha | 11/15 |
| GE-20260628-04a38c | Quarkus auth-mechanism config overrides @TestSecurity — mechanism routes before test mechanism intercepts | gotcha | 12/15 |
| GE-20260628-f4177d | Quarkus getCredentialTransport() declaring Bearer transport conflicts with OIDC mechanism — breaks @TestSecurity and causes mechanism ambiguity | gotcha | 10/15 |
| GE-20260628-919f9f | Non-OIDC SecurityIdentity triggers MissingTenancyException from OidcCurrentPrincipal — production-only regression invisible to tests | gotcha | 13/15 |
| GE-20260601-ad6203 | Quarkus ARC validates disabled-feature bean dep chains at augmentation time — quarkus.arc.exclude-types must cover the whole chain | gotcha | 10/15 |
| GE-20260629-554db2 | Maven child dependencyManagement BOM re-import silently overrides parent's version pins | gotcha | 13/15 |
| GE-20260629-59082a | InMemoryWorkItemStore.scan() filters by currentPrincipal.tenancyId() — explicit tenancyId on request makes WorkItems invisible | gotcha | 10/15 |
| GE-20260629-83784a | Pipe-separated keyword embedding queries are unstable — 1.2% corpus growth causes 76% result set replacement | gotcha | 11/15 |
| GE-20260629-10e3dc | HuggingFace ONNX exports use original BERT input names (input_mask/segment_ids) — OnnxInferenceModel rejects them | gotcha | 10/15 |
| GE-20260629-63d619 | SPLADE (MS MARCO) has zero Java domain vocabulary — expands ChatModel to hotel/beauty/renovation | gotcha | 12/15 |
| GE-20260629-b049bb | Java null string concatenation in template produces literal 'null' — latent bug surfaces when dead output path becomes live | gotcha | 12/15 |
| GE-20260629-0a321f | Qdrant createCollectionAsync is NOT idempotent but createPayloadIndexAsync IS — concurrent setup race | gotcha | 10/15 |
| GE-20260629-500611 | H2 MODE=PostgreSQL returns UUID columns as byte[] in native queries — not java.util.UUID | gotcha | 11/15 |
| GE-20260629-c6172a | JDK Corretto 22 WebSocket OpeningHandshake uses non-standard GUID — all connections to RFC-compliant servers fail | gotcha | 12/15 |
| GE-20260629-74fc65 | Mockito mockStatic cannot intercept inherited static methods on Panache Active Record entities | gotcha | 8/15 |
| GE-20260629-5d23ca | Maven -pl incremental build skips test-compile on non-targeted submodules — sealed interface switch errors stay hidden | gotcha | 9/15 |
| GE-20260521-3e030b | mvn test-compile -pl runtime succeeds but test runtime fails with NoClassDefFoundError after moving types to api module — installed jar is stale | gotcha | 10/15 |
| GE-20260629-d6deca | JPA test fixtures break silently when API migrates from direct object pass to store lookup | gotcha | 8/15 |
| GE-20260629-16e329 | hibernate-jpamodelgen relocated to hibernate-processor — silent no-op on Hibernate 7.x + Java 21+ | gotcha | 10/15 |
| GE-20260629-e6460e | quarkus.arc.selected-alternatives silently ignores %dev. profile overrides — use exclude-types instead | gotcha | 12/15 |
| GE-20260629-59c7e6 | esbuild minifies TypeScript constants inside template literal html strings — fetch URLs silently 404 | gotcha | 10/15 |
| GE-20260629-6f1d64 | Maven parent POM dependencyManagement silently overrides child scope removal — explicit scope=compile required | gotcha | 8/15 |
| GE-20260629-bb1440 | Post-commit consumer signaling via TSR prevents READ COMMITTED visibility race | technique | 10/15 |
| GE-20260629-670471 | casehub-engine writes two CASE_FAULTED EventLog entries for non-goal-triggered faults — consumers must disambiguate | undocumented | 10/15 |
| GE-20260629-31db3a | Mockito mocks don't inherit Java interface default methods | gotcha | 9/15 |
| GE-20260629-114162 | Qdrant Java client BM25 API underdocumented — VectorFactory.vector(Document) and Modifier.Idf | undocumented | 10/15 |
| GE-20260629-114162 | Qdrant Java client BM25 API underdocumented — VectorFactory.vector(Document) and Modifier.Idf | undocumented | 10/15 |
| GE-20260630-647cff | CamelCase compound preservation in BM25 tokenization — exact identifier matches outrank partial via IDF | technique | 9/15 |
| GE-20260630-7d7113 | BM25 corpus isolation tests fail when test documents share common tokens with the query across corpuses | gotcha | 8/15 |
| GE-20260630-95eb64 | CDI qualifier addition on a bean silently breaks all @Inject/@InjectMock sites in downstream repos | gotcha | 10/15 |
| GE-20260630-9d8cbe | @Priority is NOT @Inherited — CDI proxy classes silently drop it from reflection, making bean ordering undefined | gotcha | 11/15 |
| GE-20260630-6c2515 | CDI Instance<T> makes injection optional but not classloading — provided scope breaks transitive dependents | gotcha | 9/15 |
| GE-20260630-e18bed | BodyHandlers.ofByteArray() silently materializes entire HTTP response — use ofInputStream() for size-limited downloads | gotcha | 15/15 |
| GE-20260630-676593 | Qdrant collection delete without cursor reset leaves engine unable to re-ingest | gotcha | 11/15 |
| GE-20260630-a4fc8b | FileCursorStore cursor path defaults to java.io.tmpdir — undiscoverable without bytecode inspection | undocumented | 9/15 |
| GE-20260630-773d44 | Entity-based distributed lock removal after trigger is unsafe — GC pause creates duplicate-fire window | gotcha | 10/15 |
| GE-20260630-e3275a | JPQL bulk UPDATE does not increment Hibernate @Version — enables atomic flag+metadata stamping without OCC conflict | undocumented | 9/15 |
| GE-20260630-e9370e | DER SEQUENCE single-byte length encoding silently corrupts P-521 EC signatures | gotcha | 13/15 |
| GE-20260630-a1bc9a | Maven SNAPSHOT dependency breaks mid-branch — DIDResolver.resolve() signature changed without warning | gotcha | 9/15 |
| GE-20260630-ff06bf | Wrapper interface pattern for testing concrete SDK clients without WireMock | technique | 9/15 |
| GE-20260630-dd2a52 | Java 26 returns 'EdDSA' not 'Ed25519' from KeyPairGenerator.getInstance('Ed25519').generateKeyPair() | undocumented | 8/15 |
| GE-20260630-69e447 | qhorus persistence-memory module creates three-way CDI ambiguity — reactive wrappers must also be excluded | gotcha | 11/15 |
| GE-20260630-4aa4f9 | YamlCaseHub.getDefinition() now final — use augment(CaseDefinition) override instead | undocumented | 9/15 |
| GE-20260630-989449 | Worker.Builder.capabilities(List<Capability>) removed — use capabilityName(String) or capabilityNames(String...) | undocumented | 9/15 |
| GE-20260630-815259 | Cross-repo SPI extends creates CDI bean displacement — standalone composition required | gotcha | 11/15 |
| GE-20260630-d5cad9 | Quinoa convention template omits quarkus-quinoa extension version — 2.5.2 does not exist | gotcha | 8/15 |
| GE-20260630-bf0055 | Quinoa 2.8.x requires explicit node-version property — startup fails without it | undocumented | 8/15 |
| GE-20260630-52827b | GitHub Packages 401 blocks Maven fallback to Central for third-party deps | gotcha | 10/15 |
| GE-20260630-db5dce | BGE-M3 sparse post-processing differs from SPLADE — ReLU threshold, not log-saturation | gotcha | 10/15 |
| GE-20260630-73d3c2 | Java records with float[][] fields leak mutable state via auto-generated accessors | gotcha | 10/15 |
| GE-20260630-1594e0 | JDK 15+ removed secp256k1 from SunEC — ECGenParameterSpec throws misleading InvalidAlgorithmParameterException | gotcha | 9/15 |
| GE-20260630-4b89c2 | Mockito @InjectMocks silently nulls CDI Event<T> generic fields — NPE at fireAsync, not at injection | gotcha | 10/15 |
| GE-20260701-280819 | Slack conversations.list does not return num_members without explicit parameter | gotcha | 11/15 |
| GE-20260701-c000c7 | Quinoa extension disabled in @QuarkusTest mode — hardcoded LaunchMode.TEST skip ignores all config | gotcha | 12/15 |
| GE-20260701-fec712 | ConcurrentHashMap get-check-put is not atomic — state machine transitions can race | gotcha | 8/15 |
| GE-20260701-5b2584 | MongoDB findOneAndUpdate with explicit field list silently drops new entity fields on OCC updates | gotcha | 11/15 |
| GE-20260701-82909e | ScheduledFuture map replacement requires synchronized cancel-clear-reschedule | gotcha | 9/15 |
| GE-20260701-94b7ef | Provision/deprovision lifecycle gates must be symmetric — ungated side causes infinite fault cycles | gotcha | 13/15 |
| GE-20260701-2edd4a | Java record accessor override for monotonic OR composition — separate field-level and interface-level truth sources | technique | 11/15 |
| GE-20260701-4ee3fd | casehub-engine-persistence-memory must be compile scope in harness apps — test scope causes 33 CDI deployment failures | gotcha | 12/15 |
| GE-20260701-ee19df | CDI @PostConstruct JPA calls fail silently on Vert.x IO thread when engine's registerKnownDefinitions triggers lazy bean init | gotcha | 13/15 |
| GE-20260701-82fc11 | engine#484 SequenceWorker does not exist — concept shipped as SequentialPlanningStrategy + WorkerRuntime.execute() | undocumented | 10/15 |
| GE-20260701-a73f76 | quarkus.scheduler.enabled=false breaks engine — use start-mode=halted for @QuarkusTest | gotcha | 11/15 |
| GE-20260701-b84dd2 | Quinoa just-build=true still runs npm install and build — use Maven profile gating for optional frontends | gotcha | 10/15 |
| GE-20260701-5c818b | AgentProvider has two abstract methods — not a functional interface, lambdas fail at compile time | gotcha | 8/15 |
| GE-20260701-107e7b | Three-datasource Flyway layout isolates upstream modules with colliding version numbers | technique | 12/15 |
| GE-20260701-f7e1d5 | BGE-M3 ColBERT ONNX output must include CLS token — BAAI reference excludes it, causing NPEs in batch inference | gotcha | 11/15 |
| GE-20260701-fdf192 | Retry loop wrapping policy exceptions destroys type information — timeout looks like retry exhaustion | gotcha | 11/15 |
| GE-20260702-21be12 | Thread.sleep catch-and-continue on InterruptedException burns through retry attempts in microseconds | gotcha | 10/15 |
| GE-20260703-885029 | Qdrant Java client ValueFactory.value(long) creates IntegerValue — getDoubleValue() returns 0.0 silently | gotcha | 9/15 |
| GE-20260703-885029 | Qdrant Java client ValueFactory.value(long) creates IntegerValue — getDoubleValue() returns 0.0 silently | gotcha | 9/15 |
| GE-20260703-eca34b | neocortex CorpusIngestionService saves cursor on empty fullScan — stale cursor silently blocks re-indexing on fresh Qdrant | gotcha | 12/15 |
| GE-20260703-05f666 | neocortex CorpusBindingProducer + engine GardenBindingProducer create duplicate bindings — double watcher, cursor race | gotcha | 9/15 |
| GE-20260703-adad41 | quarkus-mcp-server-http silently exposes both Streamable HTTP and SSE endpoints | undocumented | 8/15 |
| GE-20260703-8b71d9 | Java HttpClient.Redirect.NORMAL bypasses SSRF validation in relay proxies | gotcha | 10/15 |
| GE-20260703-e4a6b0 | Quarkus WebSockets Next silently ignores JAX-RS ContainerRequestFilter — use HttpUpgradeCheck for WebSocket auth | gotcha | 11/15 |
| GE-20260703-30313f | PersistenceException catch-and-retry inside @Transactional(REQUIRES_NEW) works on H2 but silently fails on PostgreSQL | gotcha | 11/15 |
| GE-20260703-39256d | Qdrant score_threshold=0.0 vs omitted — 0.0 excludes negative cosine, omission returns everything | undocumented | 10/15 |
| GE-20260704-987f9c | DJL HuggingFaceTokenizer silently clamps maxLength to modelMaxLength default (512) | gotcha | 11/15 |
| GE-20260704-d6aacc | Quarkus ARC Instance<SuperInterface> does not discover beans implementing sub-interfaces | gotcha | 13/15 |
| GE-20260704-ba9911 | Qdrant ColBERT multi-vector size limit — hard cap at 1,048,576 floats per point silently prevents upsert | gotcha | 10/15 |
| GE-20260604-043617 | Double.NaN silently passes < 0.0 || > 1.0 range guard — IEEE 754 comparisons with NaN always return false | gotcha | 12/15 |
| GE-20260705-0d86bf | SQLite json_extract interprets dots in key names as JSON path separators — use quoted key syntax | undocumented | 9/15 |
| GE-20260704-294d67 | Engine WorkerRecoveryCoordinator fires at @Priority(22) — resolvers initialized at @Priority(2010) are empty during recovery, silently dropping events | gotcha | 10/15 |
| GE-20260705-2aa4c8 | H2 reactive emulation (quarkiverse quarkus-reactive-h2-client) fails with Hibernate Reactive Panache on Instant/TIMESTAMP fields | gotcha | 11/15 |
| GE-20260705-8929cc | UUID v7 needs a monotonic sequence counter for cursor pagination — random bits break same-millisecond ordering | technique | 10/15 |
| GE-20260705-ab2230 | JAX-RS SseEventSink has no onClose/onError callback — emitter cleanup must be lazy via isClosed() checks | gotcha | 9/15 |
| GE-20260705-385e87 | Quinoa dev mode serves from target/quinoa/build/ — manual npm build to dist/ is invisible to the running server | gotcha | 9/15 |
| GE-20260705-7c0e86 | Hibernate bytecode enhancement strips @Transient fields from @MappedSuperclass — subclass @Entity gets NoSuchFieldError | gotcha | 13/15 |
| GE-20260705-01788f | Jackson NullNode.toString() returns string 'null' — passes isBlank(), leaks into downstream text | gotcha | 13/15 |
| GE-20260705-b59012 | Qdrant Formula query cannot reference prefetch leg scores — Convex Combination requires client-side fusion | undocumented | 12/15 |
| GE-20260705-002a78 | Alpha network FilterNode sharing leaks events across tenants in multi-tenant subscription systems | gotcha | 12/15 |
| GE-20260705-fa70c8 | UUIDv7 clock regression after sequence wraparound breaks monotonicity silently | gotcha | 10/15 |
| GE-20260705-a910c0 | JOINED inheritance silently breaks when parent @Entity becomes @MappedSuperclass | gotcha | 15/15 |
| GE-20260630-69e447 | qhorus persistence-memory module creates three-way CDI ambiguity — reactive wrappers must also be excluded | gotcha | 11/15 |
| GE-20260706-1f248b | Multi-repo SNAPSHOT dependency drift cascades — each fix pulls the next break | gotcha | 10/15 |
| GE-20260706-01fc22 | Instant.MAX breaks SQLite text-based timestamp comparisons — '+' prefix sorts before digits | gotcha | 14/15 |
| GE-20260706-53a1bf | Quarkus augmentation demands datasource for extension-registered JPA entities even when in-memory CDI alternatives handle persistence | gotcha | 12/15 |
| GE-20260706-2c6bba | casehub-ledger JpaLedgerEntry is abstract — use PlainLedgerEntry for test entry creation | gotcha | 9/15 |
| GE-20260706-8488d8 | Quarkus Arc @Alternative does not suppress injection point validation of displaced beans | gotcha | 9/15 |
| GE-20260706-eb11a1 | Embedding casehub-desiredstate + engine: exclude-types anti-pattern — provide @DefaultBean stubs instead | gotcha | 11/15 |
| GE-20260706-2ac0db | FaultPolicyEngine injects plain List<FaultPolicy> — needs CDI producer on Quarkus Arc | undocumented | 9/15 |
| GE-20260706-b56877 | Collections.synchronizedSet() does NOT make compound operations atomic — explicit synchronized block required for add-then-evict | gotcha | 10/15 |
| GE-20260706-53e221 | Qhorus SNAPSHOT dependency drift — 'private access' errors are stale imports, not access violations | gotcha | 8/15 |
| GE-20260706-7ac642 | drools-reliability requires three factory initializations — only one is documented | gotcha | 11/15 |
| GE-20260706-7ac642 | drools-reliability requires three factory initializations — only one is documented | gotcha | 11/15 |
| GE-20260706-d02c71 | ReliableKieSession.dispose() removes persisted H2MVStore/Infinispan data — not just in-memory state | gotcha | 10/15 |
| GE-20260706-27365d | drools-reliability PersistenceStrategy.FULL is non-functional in Drools 10.1.0 — only STORES_ONLY works | undocumented | 9/15 |
| GE-20260706-0a5c4e | drools-reliability session ID counter resets to 0 after TestableStorageManager.restart() — causes silent recovery failures | gotcha | 9/15 |
| GE-20260706-16293f | Narrowing a Maven dependency from compile to test scope breaks sibling modules that relied on the transitive path | gotcha | 10/15 |
| GE-20260706-abaddc | Quarkus ARC @DefaultBean injection points resolve before @Alternative activation in external JARs | gotcha | 12/15 |
| GE-20260706-a4d5b0 | Quarkus Arc @Decorator silently skips @Produces method beans — subclass generation requires managed beans | gotcha | 13/15 |
| GE-20260706-cda843 | Quarkus BuildTimeEnabledProcessor scans full combined Jandex index — @IfBuildProperty works on external JARs including @Decorator | undocumented | 9/15 |
| GE-20260706-fc6388 | Quinoa pre-3.26 versions fail on Quarkus 3.26+ with ClassNotFoundException HttpBuildTimeConfig | gotcha | 11/15 |
| GE-20260706-be2ef0 | SmallRye SRCFG00050 is fatal in Quarkus 3.32 — orphan and @ConfigProperty properties both trigger it | gotcha | 9/15 |
| GE-20260706-cbd6b2 | @IfBuildProfile dev bean provider for platform-supplied CDI beans in quarkus:dev mode | technique | 8/15 |
| GE-20260706-261904 | Jackson serializes boolean isX() methods on Java records as phantom JSON properties — breaks deserialization round-trips | gotcha | 10/15 |
| GE-20260706-ab4bc8 | ConcurrentHashMap.compute() serializes per-key access — inner collection needs no concurrency control | technique | 8/15 |
| GE-20260707-160109 | CdiNodeProvisionerRouter unproxyable — no no-args constructor for Quarkus CDI proxy | gotcha | 11/15 |
| GE-20260707-5d6a9f | Quarkus test application.properties overrides production exclude-types — not additive | gotcha | 9/15 |
| GE-20260707-0bdba7 | fabric8 CRUD mock server does not support serverSideApply — use createOr fallback | technique | 9/15 |
| GE-20260707-f3bece | Quarkus ARC @Alternative @Priority(1) subclass not injected when injection point uses concrete superclass type | gotcha | 11/15 |
| GE-20260707-775e2b | Event-loop listener placement — must fire before early returns, not at cycle end | gotcha | 8/15 |
| GE-20260707-58581e | Double-CAS pattern for lock-free coordinated state transitions across two AtomicRefs | technique | 9/15 |
| GE-20260707-dda82d | Quarkus test application.properties replaces selected-alternatives entirely — reactive in-memory repos need explicit activation | gotcha | 9/15 |
| GE-20260707-23d0ab | AgentProviderChatModel uses langchain4j close-timeout (PT30S), not agent.claude.default-timeout — silent truncation | gotcha | 8/15 |
| GE-20260707-4ea952 | AgentProvider.openSession() for persistent HyDE — 5x faster than per-call invoke(), must serialize access | technique | 9/15 |
| GE-20260707-fc2b72 | Catching PersistenceException from em.persist() does not prevent JTA transaction rollback — try/catch gives false isolation | gotcha | 9/15 |
| GE-20260707-5673c0 | Java record field addition in SNAPSHOT dependency — IDE compiles, Maven NoSuchMethodError | gotcha | 9/15 |
| GE-20260707-50052f | Quarkiverse extension version mismatch causes misleading NoClassDefFoundError during Quarkus augmentation | gotcha | 14/15 |
| GE-20260707-649b02 | Flyway migration that drops a column masks the real error — symptom points at Hibernate DDL or schema generation | gotcha | 12/15 |
| GE-20260707-4e41c3 | Quarkus schema-management.strategy is build-time — QuarkusTestProfile.getConfigOverrides() cannot change it | gotcha | 10/15 |
| GE-20260707-9b1b4d | mvn test passes but mvn install fails — @QuarkusTest CDI augmentation is more permissive than quarkus:build | gotcha | 9/15 |
| GE-20260707-ee0718 | eventBus.publish() fan-out delivers to @ConsumeEvent(blocking=true) consumers with no ordering guarantee — test event log queries return non-deterministic sequence | gotcha | 8/15 |
| GE-20260708-d53278 | Cross-encoder score propagation via chunk metadata — distinct stamp vs score keys prevent guard/data confusion | technique | 11/15 |
| GE-20260708-1ed5f9 | DurationPreference implements MultiValuePreference — prefs.get(KEY) won't compile for single-value duration preferences | gotcha | 10/15 |
| GE-20260708-9213d2 | Ranked fusion ID extraction must use storage-level unique IDs — content fields cause silent deduplication | gotcha | 9/15 |
| GE-20260708-055d01 | @IfBuildProperty disabling a bean's only consumer prevents its @ConfigMapping from registering — SRCFG00050 on all prefix properties | gotcha | 13/15 |
| GE-20260708-4b4f09 | devtown quarkus:dev first-run startup cascade — five sequential blockers each masking the next | gotcha | 11/15 |
| GE-20260709-137b8e | Peer Tier 1 API modules sharing utility code — extract a zero-dep Tier 1 utility module | convention | 8/15 |
| GE-20260709-063f66 | Qdrant updateCollection cannot add new sparse vectors to existing collections | gotcha | 13/15 |
| GE-20260709-94d8d3 | Qdrant scroll returns VectorOutput not Vector — cannot copy vectors into PointStruct for upsert | gotcha | 10/15 |
| GE-20260709-16094e | Mutiny onFailure/onTermination ordering silently loses OTel span errors when reversed | gotcha | 11/15 |
| GE-20260709-520b0b | Instance<T> with isResolvable() for truly optional CDI dependencies in Quarkus extensions | technique | 9/15 |
| GE-20260709-774697 | Adapter router must call all adapters even with empty filtered graph — orphan detection requires it for deprovision | gotcha | 10/15 |
| GE-20260710-86e8d3 | H2MVStore get() succeeds on a closed store (cached pages) but put() throws — read/write asymmetry after close() | gotcha | 9/15 |
| GE-20260710-31b535 | jsonschema2pojo enum fromValue() expects JSON schema value (kebab-case), not Java constant name | gotcha | 12/15 |
| GE-20260711-bf1d9a | Flyway V-number ordering: domain migrations (V1-V999) cannot ALTER joined subclass tables created at V2000+ | gotcha | 10/15 |
| GE-20260711-265dfc | Convergent CDI @ObservesAsync handlers — identity-based event ordering resilience | technique | 10/15 |
| GE-20260711-604219 | JetBrains Index MCP ide_replace_member strips compact constructor declaration from Java records | gotcha | 8/15 |
| GE-20260713-b879b2 | H2 PostgreSQL mode JSONB columns break Jackson deserialization — use TEXT for JSON-serialized JPA fields | gotcha | 12/15 |
| GE-20260713-14473f | Multicodec LEB128 varint codes ≥ 0x80 require multi-byte encoding | gotcha | 10/15 |
| GE-20260713-14473f | Multicodec LEB128 varint codes ≥ 0x80 require multi-byte encoding | gotcha | 10/15 |
| GE-20260713-26f881 | MessageQueryJpql silently ignores new MessageQuery fields — JPA stores return unfiltered results | gotcha | 11/15 |
| GE-20260713-3c5fad | REST Assured closeTo() fails on Double JSON values — Jackson deserializes as Float, not Double | gotcha | 10/15 |
| GE-20260714-439924 | Additive confidence penalties at game-loop frequency zero confidence in under 1 second | gotcha | 11/15 |
| GE-20260714-ac8230 | Serialisation boundary rule — bridge.serialise() only at storage/wire boundaries | technique | 9/15 |
| GE-20260714-e97b0a | @DefaultBean is superseded by any non-@DefaultBean in @QuarkusTest — test CDI default is not @DefaultBean | gotcha | 9/15 |
| GE-20260714-aa950f | Java diamond inference fails when second type parameter has no constructor source — must use explicit type arguments | gotcha | 8/15 |
| GE-20260714-85bd9a | Qdrant scrollAsync getResultList() returns unmodifiable protobuf list — sort() throws UnsupportedOperationException | gotcha | 9/15 |
| GE-20260714-a7267a | Quarkus ArC Instance<NamedStrategy> does not discover beans implementing transitive subtypes | gotcha | 10/15 |
| GE-20260714-3418d2 | QhorusDashboardService injects @Vetoed reactive services — CDI deployment fails with reactive=false | gotcha | 8/15 |
| GE-20260512-0fe012 | CDI fireAsync() inside @Transactional dispatches immediately — observer can run before the triggering transaction commits | gotcha | 12/15 |
| GE-20260714-550161 | MVEL3 `contains` keyword shadows String.contains() — transpilation type error | gotcha | 11/15 |
| GE-20260715-01a695 | MVEL3 single-quoted strings fail with UnsolvedSymbolException | gotcha | 11/15 |
| GE-20260716-f292d3 | Score-replacing decorators silently discard pre-applied multipliers — temporal decay before cross-encoder reranking has zero effect | gotcha | 11/15 |
| GE-20260716-960319 | Map.of() type inference fails with sealed interface subtypes — infers Record & SealedType instead of SealedType | gotcha | 9/15 |
| GE-20260716-986cd1 | InMemoryCbrCaseMemoryStore retains cases across @QuarkusTest methods — no clearAll, purge rejects fresh data | gotcha | 10/15 |
| GE-20260716-dac2e7 | EntityResolver pattern for unit-testing Panache Active Record CDI observers | technique | 9/15 |
| GE-20260717-8f99a0 | Drools Rule Unit tests require @QuarkusTest — plain JUnit RuleUnitProvider throws UnsupportedOperationException | gotcha | 11/15 |
| GE-20260717-e2e95a | Additive modifier pattern for Drools weight resolution — avoids salience mutual-exclusion trap | technique | 9/15 |
| GE-20260717-1edd9b | CDI Instance<SPI> discovery for heterogeneous periodic cleanup across storage backends | technique | 9/15 |
| GE-20260717-0489d1 | CbrQuery.of() and CbrCaseMemoryStore.store() gained mandatory Path scope parameter — silent SNAPSHOT break with JAX-RS Path collision | gotcha | 8/15 |
| GE-20260718-522120 | Quarkus LinkageError when injecting concrete CDI bean instead of port interface in multi-module @QuarkusTest | gotcha | 10/15 |
| GE-20260718-483ed8 | Surefire retry after @QuarkusTest failure produces misleading LinkageError/TestInstantiationException on Runs 2-3 | gotcha | 8/15 |
| GE-20260718-aeeb7b | Observable @Alternative stubs for @QuarkusTest — Queue + synchronized List replaces Mockito verify | technique | 9/15 |
| GE-20260718-052fbc | SmallRye FT Guard.create() fails in plain JUnit tests — needs standalone SPI | gotcha | 10/15 |
| GE-20260616-bdde66 | Qdrant Java client async methods return Guava ListenableFuture — not CompletableFuture | gotcha | 10/15 |
| GE-20260718-d18dc0 | H2 + Hibernate 6.6 JOINED inheritance — empty discriminator CHECK kills @QuarkusTest silently | gotcha | 13/15 |
| GE-20260719-1309d7 | Jackson mixin-scoped @JsonTypeInfo — isolate polymorphic type info to a specific ObjectMapper | technique | 9/15 |
| GE-20260719-59b809 | RetrievalTracker.findFeedback() filters on feedback timestamp, not retrieval timestamp — silently drops late-submitted feedback | gotcha | 11/15 |
| GE-20260719-8fe9cb | Cross-repo companion commit on wrong branch — CI NPE at test runtime, build compiles fine | gotcha | 10/15 |
| GE-20260719-f5ccc9 | @ApplicationScoped beans sharing ConcurrentHashMap via constructor injection hold different map instances — CDI proxy field initializer creates a proxy-owned copy | gotcha | 10/15 |
| GE-20260719-4e2784 | @TestSecurity does not populate CurrentPrincipal.groups() — visibility filters silently drop all results | gotcha | 11/15 |
| GE-20260720-6ea915 | CbrCaseRetainObserver fires on CbrConfig presence — duplicate CBR entries when app has custom retain | gotcha | 8/15 |
| GE-20260720-082267 | File-watcher dedup sets must roll back on missing files — catch-up scan permanently blocks async events | gotcha | 8/15 |
| GE-20260720-f1ce81 | Quinoa package-manager-install=true requires node-version — blocks startup without it | gotcha | 8/15 |
| GE-20260720-b7a8b9 | CbrCaseMemoryStore.eraseEntity() is not domain-scoped — silently erases cases across ALL CBR domains | gotcha | 10/15 |
| GE-20260720-19bcb3 | Automated parameter insertion in Java method calls fails silently when arguments contain commas inside string literals | gotcha | 8/15 |
| GE-20260720-da57c7 | InMemoryReactiveCommitmentStore.delegate missing @Inject — NPE in @QuarkusTest but works in plain unit tests | gotcha | 11/15 |
| GE-20260721-4564db | CaseOutcomeObserver @Transactional(REQUIRES_NEW) silently fails on executor threads — use QuarkusTransaction programmatically | gotcha | 9/15 |
| GE-20260721-621a64 | CBR CategoricalList schema change silently breaks feature storage — validator catches at query time only | gotcha | 10/15 |
| GE-20260721-265fc3 | H2 auto-names inline FK constraints differently from PostgreSQL — Flyway DROP CONSTRAINT fails in tests | gotcha | 11/15 |
| GE-20260722-26770e | Maven worktree-local repo silently resolves stale SNAPSHOT jars from remote | gotcha | 11/15 |
| GE-20260722-a9b61b | ScoredCbrCase.score [-1,1] vs EnsemblePlan.ensembleConfidence [0,1] — silent pass, runtime IAE on negative scores | gotcha | 9/15 |
| GE-20260722-cd222c | NoOp/stub implementations must report honest scope — never claim to have analyzed data they didn't examine | convention | 8/15 |
| GE-20260723-e19b4a | CDI decorator delegate instanceof check fails when intermediate decorators exist in the chain | gotcha | 9/15 |
| GE-20260723-64e384 | SmallRye Config rejects @IfBuildProperty keys not declared in @ConfigMapping — SRCFG00050 | gotcha | 8/15 |
| GE-20260723-5d8f51 | JUnit class discovery triggers NoClassDefFoundError on scope:provided transitive dependencies via test subclasses | gotcha | 11/15 |
| GE-20260723-912810 | ConcurrentHashMap<String, ReentrantLock> replaces Vert.x shared data locks on virtual threads | technique | 8/15 |
| GE-20260724-dc9748 | @RunOnVirtualThread breaks Vert.x event bus reply mechanism in Quarkus @ConsumeEvent | gotcha | 14/15 |
| GE-20260724-7b07f5 | Replace event bus request-reply with direct injection for single-consumer blocking handlers | technique | 11/15 |
| GE-20260724-115ce0 | Neocortex reactive-primary architecture reverses the cookbook deletion pattern — blocking wrappers delegate to reactive | gotcha | 10/15 |
| GE-20260724-ce18be | SettingsScope.root() now requires tenancyId — silent compilation failure, no deprecation | gotcha | 10/15 |
| GE-20260724-b3e9a6 | WorkerFunction.Sync changed from 2-arg to 3-arg constructor — WorkerExecutionContext removed | gotcha | 11/15 |
| GE-20260724-20ab99 | FaultPolicy consumer-facing utilities belong in desiredstate-api, not runtime — zero-dep test | technique | 9/15 |
| GE-20260724-04bc63 | IntelliJ MCP ide_search_text returns cross-project results regardless of project_path | gotcha | 13/15 |
| GE-20260724-f93ae3 | Cross-repo SNAPSHOT removal breaks CDI silently in downstream apps | gotcha | 10/15 |
| GE-20260724-a0c794 | quarkus.arc.exclude-types bypasses stale transitive CDI beans whose injection targets were removed | technique | 9/15 |
| GE-20260725-05a85e | Shared algorithm contract widening — activating a previously-ignored parameter silently breaks callers | technique | 12/15 |
| GE-20260725-7f599e | Fusion strategy properties derive authority signal integration mode — don't add a separate config axis | technique | 10/15 |
| GE-20260725-a4aa6c | CDI @Alternative replacing @PostConstruct-self-populating bean silently drops classpath-discovered content | gotcha | 8/15 |
| GE-20260726-f2a554 | ONNX transformer batch size changes embedding output — padding/attention mask differences | gotcha | 12/15 |
| GE-20260726-523784 | Quarkus MCP Server @ToolArg supports Map<String, Object> natively — avoids double-encoding JSON parameters | technique | 11/15 |
| GE-20260726-bc40f9 | ide_optimize_imports fails to resolve imports after cross-module ide_move_file — Maven local repo holds stale jar | gotcha | 8/15 |
| GE-20260726-7213f2 | Drools Quarkus codegen fails on nested/inner classes used as DataStore type parameters — KieMemoryCompiler cannot find symbol | gotcha | 12/15 |
| GE-20260726-5c7a38 | ChannelGateway.fanOut() post() runs on virtual thread without JPA context or request scope — database access in ChannelBackend.post() fails silently | gotcha | 11/15 |
| GE-20260726-3c0da2 | COMMAND dispatch requires explicit correlationId — pipeline silently skips commitment creation when correlationId is null | gotcha | 9/15 |
| GE-20260726-4b51ff | QhorusInboundCurrentPrincipal is @ApplicationScoped not @DefaultBean — consumer apps must exclude it to provide custom CurrentPrincipal | gotcha | 10/15 |
| GE-20260726-d74620 | Multi-repo SNAPSHOT update cascade — updating one dependency at a time creates compile-fix-compile loops | gotcha | 9/15 |
| GE-20260726-00e4df | Triage stub replacement silently breaks integration tests — timeout at gate creation, not assertion failure | gotcha | 8/15 |
| GE-20260726-fd29f7 | Google API client library dependency convergence — don't declare transitive deps explicitly | gotcha | 8/15 |
| GE-20260726-53f142 | ConcurrentHashMap.computeIfAbsent throws 'Recursive update' when mapping function modifies the map — masked by reactive Uni.memoize() | gotcha | 10/15 |
| GE-20260726-53f142 | ConcurrentHashMap.computeIfAbsent throws 'Recursive update' when mapping function modifies the map — masked by reactive Uni.memoize() | gotcha | 10/15 |
| GE-20260727-5c0561 | Maven module rename leaves stale CDI beans — AmbiguousResolutionException from old package | gotcha | 10/15 |
| GE-20260727-492fd2 | SnakeYAML flow sequence [${param}] fails — ${ interpreted as flow mapping start | gotcha | 10/15 |
| GE-20260728-a53632 | Vocabulary-generic structural navigation via interface default methods avoids cross-module dependencies | technique | 9/15 |
| GE-20260729-0c7c61 | Enum.valueOf() in bulk YAML parsing gives opaque errors — missing value names the constant but not the config entry | gotcha | 9/15 |
| GE-20260729-afefb6 | Maven worktree builds fail with misleading 401 when .mvn/maven.config redirects local repo | gotcha | 12/15 |
| GE-20260729-66f060 | ConfigFilePreferenceProvider scope paths must include tenancy prefix to match YAML keys | gotcha | 11/15 |
| GE-20260729-392052 | ExceptionMapper<RuntimeException> catches JAX-RS WebApplicationException — returns 500 for all errors | gotcha | 9/15 |
| GE-20260730-653783 | New eidos JPA stores silently break consumer apps using in-memory alternatives | gotcha | 9/15 |
| GE-20260730-d32015 | DescriptorCollector.deriveDispositionAxes silently no-ops without registered dispositionVocabulary | undocumented | 8/15 |
| GE-20260730-760270 | Java generic return type defeats explicit cast for overload resolution | gotcha | 11/15 |
| GE-20260730-d54a8f | CDI fireAsync().join() propagates @ObservesAsync exceptions — asymmetric failure between fire-and-forget and joined paths | gotcha | 11/15 |
| GE-20260730-2b86fd | InferenceInput.Tensor is rank-2 only — CNN/attention models needing rank-3 input must flatten and reshape internally | gotcha | 10/15 |
| GE-20260730-41c406 | casehub-engine WritableLayerImpl.asJsonNode() silently fails on Instant fields — case creation rolls back with no visible error | gotcha | 10/15 |
| GE-20260730-d761e5 | RasEngine silently skips CloudEvents without tenancyid extension — no error, no detection | gotcha | 8/15 |
| GE-20260730-64b381 | CaseInputContributor SPI overrides DefaultCaseTrigger auto-added fields — use putAll merge semantics | technique | 8/15 |
| GE-20260730-71e232 | MessageReceivedEvent missing target/actorType — notification bridge blocker misdiagnosed as missing CDI event | gotcha | 13/15 |
| GE-20260730-6b36c7 | SC2 frame count from minutes truncates at phase boundaries — (long)(min × 60 × 22.4) loses precision | gotcha | 10/15 |
| GE-20260731-4377d0 | JAX-RS class-level @Consumes(APPLICATION_JSON) causes 415 on body-less POST endpoints | gotcha | 10/15 |
| GE-20260731-016352 | JPA @Transactional void method + non-transactional re-fetch returns stale entity state | gotcha | 9/15 |
| GE-20260731-aaf952 | quarkus.index-dependency does not discover CDI beans from test-scoped jars without Jandex index — use @Produces bridge | gotcha | 10/15 |
| GE-20260731-235d71 | REINVOKED execution mode suppresses worker output — integration tests silently time out | gotcha | 9/15 |
| GE-20260801-1148df | SQLite in-memory databases create a new DB per getConnection() — tests see empty state | gotcha | 10/15 |
| GE-20260801-8518b1 | SQLite unclosed Statement from PRAGMA holds lock — SQLITE_BUSY on subsequent statements | gotcha | 10/15 |
| GE-20260801-bcff35 | Mockito-free LLM provider testing via TestAgentProvider inner class | technique | 9/15 |
| GE-20260801-0aee7e | casehub-platform-agent-api AgentEvent sealed hierarchy and blocking text extraction pattern | undocumented | 9/15 |
| GE-20260801-75857d | Qhorus ChannelResource auto-mounts REST endpoints in consuming Quarkus apps — no proxy endpoint needed | technique | 8/15 |
| GE-20260801-a8ec17 | Maven dependencyManagement runtime scope overrides explicit compile-scope dependency — must use <scope>compile</scope> explicitly | gotcha | 11/15 |
| GE-20260801-3bee47 | Engine Quartz worker functions execute without JTA transaction or CDI request context — Panache calls fail silently | gotcha | 12/15 |
| GE-20260716-986cd1 | InMemoryCbrCaseMemoryStore retains cases across @QuarkusTest methods — no clearAll, purge rejects fresh data | gotcha | 10/15 |
| GE-20260801-de318e | Quartz default thread pool causes intermittent Awaitility timeouts in large @QuarkusTest suites | gotcha | 9/15 |
| GE-20260801-aaa398 | FlagReason enum migration changes investigation flow — tests expecting gate WorkItems timeout on low-risk cases | gotcha | 8/15 |
| GE-20260802-2f52df | Quarkus @PostConstruct validation tightening breaks ALL CDI-discovered beans at startup | gotcha | 9/15 |
| GE-20260802-7ad695 | Quartz scheduled jobs cannot read in-memory CaseContext after JVM restart | gotcha | 8/15 |
| GE-20260802-e7ee1c | MockWebServer3 vs OkHttp3 MockWebServer — same name, incompatible APIs | gotcha | 9/15 |
| GE-20260802-b53e57 | HandlerResult pattern — engine-internal metadata channel separating protocol metadata from public WorkerResult API | technique | 10/15 |
| GE-20260802-40710e | WorkerResult.completed() vs WorkerResult.of() — lifecycle scope completion semantics | undocumented | 12/15 |
| GE-20260802-d58722 | Quarkus RAG ingestion cursor defaults to tmpdir — silent entry loss on reboot | gotcha | 11/15 |
| GE-20260802-96444a | Nested domain directories in garden cause duplicate Qdrant points with different sourceDocumentId paths | gotcha | 9/15 |
| GE-20260802-9f1ff0 | QdrantGrpcClient.checkVersionsCompatibility() poisons the gRPC channel on startup — all RPCs fail immediately until backoff fires | gotcha | 12/15 |
| GE-20260802-fe795b | BM25 keyword dilution — separate keywords from NL query via RetrievalQuery(text, expandedText) | technique | 10/15 |
| GE-20260802-a6d1bf | Cross-encoder negative scores filtered by score floor — disable adaptive filtering when keywords are present | technique | 9/15 |
| GE-20260802-44a85e | Maven SNAPSHOT 401 failure cache survives _remote.repositories purge — rebuild upstream repos from source instead | gotcha | 8/15 |
| GE-20260803-0c691f | CDI Instance<T> interface stubbing — Proxy beats direct implementation across CDI versions | gotcha | 12/15 |
| GE-20260803-85c4b7 | Field injection for optional CDI decorator dependencies — keeps constructor stable for existing tests | technique | 8/15 |
| GE-20260803-b31d50 | BGE-M3 SentencePiece tokenizer fragments Java identifiers worse than BERT WordPiece | gotcha | 10/15 |
| GE-20260803-f9d8ae | Tokenization quality does not predict embedding retrieval precision — training objective dominates | gotcha | 12/15 |
| GE-20260803-3bfb42 | Cross-repo Maven SNAPSHOT install lands in wrong local repo when settings.xml configures custom localRepository | gotcha | 9/15 |
| GE-20260803-2dd865 | LeastLoadedAgentStrategy @Default in engine SNAPSHOT — CDI ambiguity with ComposableAgentRoutingStrategy | undocumented | 8/15 |
| GE-20260803-b9e2af | Maven slot worktrees resolve SNAPSHOTs from a local .m2 that shadows ~/.m2 — mvn install to ~/.m2 is invisible | gotcha | 10/15 |
| GE-20260803-c02ab3 | ClasspathYamlDescriptorRegistrar.DispositionConfig rejects dominantFunction and auxiliaryFunction | gotcha | 8/15 |
| GE-20260803-0a3c7d | Eidos dispositionProfile YAML format is List<{term,weight}> inside disposition — not a Map at descriptor level | gotcha | 9/15 |
| GE-20260803-63cb93 | AgentConstraint.visibility is required — NPE if omitted in YAML descriptor | gotcha | 8/15 |
| GE-20260803-0954e5 | CDI event records in SPI package cannot import internal enum types — use String-typed status | technique | 9/15 |
| GE-20260803-e363e6 | ONNX Runtime SIGSEGV when Quarkus @Scheduled fires during ONNX model loading — concurrent thread pool access | gotcha | 13/15 |
| GE-20260804-d7ed92 | Quarkus @Scheduled(every=...) fires first invocation immediately at startup — delayed= required to defer | undocumented | 9/15 |
| GE-20260804-8dbefe | Deleting a CDI bean class leaves stale Jandex index references in downstream SNAPSHOT jars | gotcha | 11/15 |
| GE-20260804-8b0fd6 | BroadcastProcessor bridges CDI async events into Multi<T> SSE streams in Quarkus REST | technique | 9/15 |
| GE-20260804-0e1509 | FeatureValue type names don't match FeatureField schema DSL names — NumberVal not Numeric, StringVal not categorical | gotcha | 9/15 |
| GE-20260804-7bd9f4 | ScoredCbrCase constructor parameter order — cbrCase first, not caseId | gotcha | 8/15 |
| GE-20260804-eb75e0 | CbrCaseMemoryStore.scan() returns CbrCaseSummary without feature data — use retrieveSimilar for feature-based grouping | gotcha | 9/15 |
| GE-20260804-565c2c | ActorTrustScoreRepository.findCapabilityDimension() — clean trust score lookup avoiding cross-PU EntityManager | technique | 8/15 |
| GE-20260804-0e809e | Thread-as-metadata-partition — two projections over one Qhorus channel via a metadata key | technique | 12/15 |
| GE-20260804-7469da | Java-to-markdown doclet landscape — no working tool on JDK 21/22 | gotcha | 11/15 |
| GE-20260804-c1cf5c | jmarkdoc source-only mode produces production-quality API docs | technique | 9/15 |
| GE-20260804-09c7dc | jmarkdoc output lacks structured implements/extends sections | undocumented | 8/15 |
| GE-20260804-0e79ba | Reuse advisory CompletionCallback for non-advisory LLM workers to inherit audit trail and outcome evaluation | technique | 9/15 |
| GE-20260804-f22608 | Place LLM worker factories in their domain package, not the advisory package | convention | 8/15 |
| GE-20260804-5ab31e | casehub-eidos runtime artifact ID is casehub-eidos, not casehub-eidos-runtime | gotcha | 12/15 |
| GE-20260804-13d434 | NoOpCapabilityHealth CDI ambiguity when adding casehub-eidos runtime to app | gotcha | 11/15 |
| GE-20260804-0725e5 | Jackson ObjectNode.putPOJO() produces nodes that readerForListOf() cannot deserialize | gotcha | 10/15 |
| GE-20260804-c8590c | casehub-engine SNAPSHOT CDI drift — 4 new internal beans inject excluded CaseDefinitionRegistry | gotcha | 9/15 |
| GE-20260804-738e1a | CDI @Qualifier in test scope invisible to main-scope beans during Quarkus augmentation | gotcha | 9/15 |
| GE-20260804-face79 | Vertex AI Claude via java.net.http.HttpClient — no LangChain4j extension needed | technique | 10/15 |
| GE-20260804-3dd611 | Oscillation-free rollback via forward-state-sequence — consecutive undo calls go further back instead of ping-ponging | technique | 9/15 |
| GE-20260804-b4cb6a | ScenarioOrchestrator validates ALL world characters before active-characters filter — silent crash | gotcha | 11/15 |
| GE-20260804-d378f3 | Quarkus dev mode spawns two Java processes on same port — curl via IPv6 hits Maven launcher, not app | gotcha | 9/15 |
| GE-20260804-6076a3 | SmallRye Config group validation cascade — setting one property triggers required-field checks on entire @ConfigMapping group | gotcha | 11/15 |
| GE-20260804-6dc382 | pauseAgent poll race — set PAUSED state before treeKill to prevent agent removal | gotcha | 9/15 |
| GE-20260804-d97557 | @QuarkusTest with two Quarkus extensions on classpath produces 77 CDI ambiguity errors — bridge modules need unit tests with recording doubles | gotcha | 11/15 |
| GE-20260804-36d1ad | Qhorus api module provides MessageDispatcher and ChannelReader SPIs — bridge modules can avoid runtime dependency entirely | technique | 9/15 |
| GE-20260804-5e5f8f | CurrentPrincipal interface requires groups() and roles() abstract methods — not discoverable from name or Javadoc | undocumented | 8/15 |
| GE-20260804-415b0d | qhorus MessageReceivedEvent lives in api.gateway not api.message — import compiles to nothing | gotcha | 8/15 |
| GE-20260804-188cd4 | Mockito nested when() via helper method inside thenReturn() triggers UnfinishedStubbingException | gotcha | 8/15 |
| GE-20260804-09f69a | jakarta.ws.rs.* wildcard import clashes with java.nio.file.Path — use explicit JAX-RS imports | gotcha | 10/15 |
| GE-20260805-7e81a3 | Mockito: indirect nested when() inside thenReturn() causes UnfinishedStubbingException | gotcha | 10/15 |
| GE-20260805-4336aa | InMemoryCbrCaseMemoryStore retrieveSimilar returns empty when query scope path differs from stored scope path | gotcha | 10/15 |
| GE-20260805-22a224 | Engine YAML goals not referenced in completion expression now fail at startup — silent-to-noisy SNAPSHOT break | gotcha | 9/15 |
| GE-20260805-ac9dfb | Quinoa HTTP forwarding hangs on macOS — IPv4/IPv6 dual-stack mismatch with Vite dev server | gotcha | 11/15 |
| GE-20260805-89bc48 | Hibernate drop-and-create + sql-load-script bypasses Flyway version collisions for demo profiles | technique | 9/15 |
| GE-20260622-580d45 | quarkus.security.auth.enabled-in-dev-mode=false disables @RolesAllowed enforcement in dev without a real OIDC server | technique | 12/15 |
| GE-20260805-340331 | Quarkus @ConfigProperty validation fires at build time even for beans excluded by @UnlessBuildProperty — use Optional<String> instead | gotcha | 10/15 |
| GE-20260805-a2aa1b | casehub-work SPI (WorkItemStore) co-located with JPA entities in runtime module — consumers inherit 80+ CDI beans and a mandatory datasource | gotcha | 9/15 |
| GE-20260805-cbde22 | quarkus.arc.exclude-types does not affect beans registered via AdditionalBeanBuildItem in Quarkus extension deployment processors | gotcha | 10/15 |
| GE-20260805-a28f5b | Three-tier CDI composition: DefaultBean no-op, REST client, embedded — separates data retrieval topology from interpretation logic | architectural | 11/15 |
| GE-20260805-06bcb8 | AmlCaseProfileLedgerEntry.outcome stores triage decision — SAR regulatory verdict is on LedgerAttestation | gotcha | 10/15 |
| GE-20260805-98f040 | @ApplicationScoped (not @DefaultBean) when @Alternative needs fallback injection by concrete type | technique | 13/15 |
| GE-20260805-6b1f56 | Java Duration.ofDays normalizes to hours in ISO-8601 serialization | gotcha | 9/15 |
| GE-20260805-865e14 | JPA entity protected no-arg constructor blocks unit test instantiation — anonymous subclass workaround | gotcha | 8/15 |
| GE-20260806-218031 | Async worker + timeout sweep double-counts the same queue entry in Micrometer metrics | gotcha | 9/15 |
| GE-20260806-d0a7b5 | SimpleMeterRegistry with reflection injection for unit testing Micrometer metrics without CDI | technique | 8/15 |
| GE-20260806-99b9bb | quarkus-mcp-server artifact is quarkus-mcp-server-http, not quarkus-mcp-server-sse | gotcha | 9/15 |
| GE-20260806-9e8007 | RandomAccessFile tail-read must skip trailing newline before counting line boundaries | gotcha | 9/15 |
| GE-20260806-871bfc | Compose the sink at the call site for tee-logging instead of modifying the relay | technique | 8/15 |
| GE-20260806-0dadb3 | quarkus-mcp-server-http 1.11.1 exposes both streamable HTTP and SSE transports simultaneously | undocumented | 8/15 |
| GE-20260806-e39b11 | Adding a permit to a Java sealed interface breaks switch expressions in unexpected files | gotcha | 8/15 |
| GE-20260806-80defe | Quarkus quarkus:dev spawns orphaned child JVMs that survive parent kill and hold the port | gotcha | 11/15 |
| GE-20260806-5c7fbf | Quarkus permit-all HTTP permission does NOT override @RolesAllowed — use IdentityProvider for jar-mode demo auth bypass | technique | 11/15 |
| GE-20260806-93549d | Quarkus Arc silently skips @PostConstruct on CDI @Decorator beans | gotcha | 13/15 |
| GE-20260806-46f5e2 | CDI decorators in library JARs with Jandex are discovered by Arc but lifecycle callbacks ignored | gotcha | 13/15 |
| GE-20260806-842ee0 | Wrap beans at @Produces site instead of CDI @Decorator to bypass Quarkus Arc lifecycle limitations | technique | 11/15 |
| GE-20260806-821a98 | @DefaultBean on both upstream NoOp and downstream real implementation creates CDI ambiguity when upstream changes CDI scope | gotcha | 10/15 |
| GE-20260806-821a98 | @DefaultBean on both upstream NoOp and downstream real implementation creates CDI ambiguity when upstream changes CDI scope | gotcha | 10/15 |
| GE-20260806-821a98 | @DefaultBean on both upstream NoOp and downstream real implementation creates CDI ambiguity when upstream changes CDI scope | gotcha | 10/15 |
| GE-20260806-846155 | Maven 3.9.x .mvn/maven.config mangles -s settings path — prepends basedir with literal space | gotcha | 10/15 |
| GE-20260806-1a293f | Slot-local .m2 SNAPSHOT staleness — Maven never refreshes from file:// remote fallback | gotcha | 10/15 |
| GE-20260806-37eb4d | @DefaultBean shadowed by Jandex-discovered @ApplicationScoped — bean exists but dependency chain unsatisfied | gotcha | 11/15 |
| GE-20260806-7a4499 | JPA entity protected constructor breaks test instantiation after upstream rebuild | gotcha | 8/15 |
| GE-20260807-9a4872 | Jackson @JsonIgnore on record component passes null during deserialization — derived @JsonProperty methods NPE at serialization time | gotcha | 10/15 |
| GE-20260807-66fe1b | Hibernate native SQL MAX(timestamp) returns non-Instant type — JPQL with entity class handles conversion correctly | gotcha | 9/15 |
| GE-20260807-6c45a4 | SPI in common/spi + impl in planning + Instance<> injection in runtime — crossing module dependency boundaries | technique | 13/15 |
| GE-20260808-394c0c | Quarkus @QuarkusTest cross-class WorkItem leakage causes OptimisticLockException in SLA expiry tests | gotcha | 13/15 |
| GE-20260808-a37488 | Use Awaitility poll instead of direct expireItem() to avoid Quartz scheduler race in SLA tests | technique | 10/15 |
| GE-20260808-da5e6a | TrialSafetyAggregationJob tenant mismatch — integration tests seed data with principal.tenancyId() but job queries by config property | gotcha | 10/15 |
| GE-20260808-76f17e | Quartz-scheduled beans excluded from @QuarkusTest must be re-enabled with long interval for integration tests needing the real bean | gotcha | 8/15 |
| GE-20260808-561e09 | Two-phase transaction split for batch job WorkItem creation — separate domain persistence from WorkItem + notification | technique | 12/15 |
| GE-20260808-0fa727 | SmallRye Config ordinal override in library JAR for classpath-presence module subsumption | technique | 10/15 |
| GE-20260808-c29cdf | ConcurrentHashMap stream().findFirst() is non-deterministic — test stubs with duplicate business keys return arbitrary results | gotcha | 9/15 |
| GE-20260809-7e03f2 | withDependency strictness breaks CAS retry loop when fault policies return AddDependency mutations | gotcha | 12/15 |
| GE-20260809-b35ea9 | Graph-presence via dependentsOf() as stateless escalation guard — replaces external domain state tracking | technique | 10/15 |
| GE-20260809-fe93ef | PlanItemDefinition.Primitive requireNonNull(executor) rejects null but structural children never use executor | gotcha | 9/15 |
| GE-20260809-cb0fe3 | Maven slot .m2 repo isolation — mvn install to host repo does not reach slot engine | gotcha | 10/15 |
| GE-20260809-d6902c | Maven SNAPSHOT resolves remote timestamped JAR over local install when remote metadata has higher buildNumber | gotcha | 9/15 |
| GE-20260809-396f9a | Quarkus CDI Session proxy throws unwrapped ConstraintViolationException from em.flush() | gotcha | 11/15 |
| GE-20260810-07a4ac | Mutiny atMost() cannot timeout synchronous Uni.createFrom().item() — subscriber thread is blocked | gotcha | 12/15 |
| GE-20260810-ee9b0c | CompletableFuture.supplyAsync() uses ForkJoinPool with wrong classloader in Quarkus tests | gotcha | 10/15 |
| GE-20260810-31134a | casehub-ledger-rest module already provides /api/v1/ledger/* endpoints — don't duplicate | gotcha | 9/15 |
| GE-20260810-9264db | LedgerEntryResponse.metadata field name doesn't match blocks-audit-trail-viewer's payload expectation | gotcha | 9/15 |
| GE-20260810-fbf04a | Drools DataStore Category-Level Rules Fire Per-Assessment, Not Per-Category — Unbounded Modifier Stacking | gotcha | 12/15 |
| GE-20260810-2ae244 | SequentialRouting stale AtomicInteger index across multiple OrchestratedDriver executions | gotcha | 12/15 |
| GE-20260810-793376 | BreachDecision.Chained is atomic same-event fallback — thenOnBreach with Extend infinite-loops | gotcha | 11/15 |
| GE-20260810-724b82 | SlaBreachPolicy selection is config-driven via StrategyResolver, not CDI displacement | gotcha | 9/15 |
| GE-20260810-cfb71a | HumanTaskScheduleHandler ignored resolvedScope — scopeExpression had no effect on WorkItem scope | gotcha | 10/15 |
| GE-20260810-49ac78 | PlanItemCompletionApplier did not handle ESCALATED — WorkItem terminal state left PlanItem permanently DELEGATED | gotcha | 10/15 |
| GE-20260810-4bccad | Stateless escalation tier detection via candidateGroups — no state machine needed for SLA breach chains | technique | 9/15 |
| GE-20260810-878d00 | Scope path encoding for metadata propagation to SlaBreachContext | technique | 8/15 |
| GE-20260810-1bd017 | Maven reactor module gap causes invisible CI failure — local builds pass, CI gets stale SNAPSHOT | gotcha | 11/15 |
| GE-20260810-f5f01d | Bridge reactive Multi<AgentEvent> to blocking collection via subscribe().asIterable() on virtual threads | technique | 9/15 |
| GE-20260810-804c58 | CaseHub AgentProvider CDI tiering — NoOp < ChatModel < Claude, activation by classpath | undocumented | 8/15 |
| GE-20260810-8bc960 | ConversationOrchestrator.converse() runs an internal queue — channel messages are invisible to the loop | gotcha | 10/15 |
| GE-20260810-0391c8 | H2 dual-datasource @Transactional requires explicit XA enlistment | gotcha | 14/15 |
| GE-20260810-907918 | casehub-blocks CDI routing strategy ambiguity requires arc.exclude-types | gotcha | 13/15 |
| GE-20260810-fe3dcc | ExceptionMapper<RuntimeException> in casehub-ledger-rest swallows JAX-RS WebApplicationException subclasses into 500 | gotcha | 13/15 |
| GE-20260810-3f2f73 | Override a broad ExceptionMapper by registering a more-specific generic type | technique | 10/15 |
| GE-20260810-b53fd8 | Quarkus ARC @Any Instance<NamedStrategy> catch-all misses beans — explicit typed Instance required | gotcha | 12/15 |
| GE-20260810-ea14ce | Quarkus CDI Instance<T>.isResolvable() returns false when multiple @QuarkusTest inner classes implement same SPI | gotcha | 10/15 |
| GE-20260810-c69a19 | Zero-injection CDI beans still need @ApplicationScoped when discovered via Instance<T> | gotcha | 12/15 |
| GE-20260810-502dec | Java record Workers in YamlCaseHub.augment() — removeIf + add, not modify | gotcha | 11/15 |
| GE-20260810-fc95fc | YamlCaseHub requires CDI — use CaseDefinitionYamlMapper.load() for unit tests | gotcha | 9/15 |
| GE-20260810-b1da3b | Agent.builder() structured JSON output as tool-calling alternative | technique | 10/15 |
| GE-20260810-e5badc | TrustScoreJob cannot recreate missing LedgerAttestations — failed saveAttestation loses trust data permanently | gotcha | 12/15 |
| GE-20260810-b7ad37 | WorkerDecisionEntry.capabilityTag carries case-YAML capability names, not eidos agent-registration tags | gotcha | 10/15 |
| GE-20260811-ccb62e | ChunkInput 3-arg constructor silently drops listMetadata in neocortex-rag ingestion pipeline | gotcha | 10/15 |
| GE-20260811-c10d23 | H2 PostgreSQL mode does not support partial unique indexes or DEFAULT gen_random_uuid() on PRIMARY KEY | gotcha | 10/15 |
| GE-20260811-3bf675 | AgentDescriptorRegistrar is a producer, not a callback — returns List<AgentDescriptor> for CDI discovery | undocumented | 8/15 |
| GE-20260811-aa9a26 | casehub-blocks dependency transitively requires 5 neocortex-memory config properties | gotcha | 12/15 |
| GE-20260811-e941cc | AgentDisposition (eidos) and DispositionProfile (blocks) are different types for the same concept | gotcha | 10/15 |
| GE-20260811-012f1c | CDI audit pitfall: zero injections does not mean CDI is unnecessary — SPI implementations need @ApplicationScoped for discovery | technique | 11/15 |
| GE-20260811-bfe973 | CDI audit tools that count @Inject fields produce false positives for SPI displacement beans | gotcha | 8/15 |
| GE-20260811-343566 | CDI 'zero injections' audit misses consumer-side — @Named beans with no @Inject are consumed via Instance<> | gotcha | 11/15 |
| GE-20260811-21ae26 | SmallRye GraphQL CustomStringScalar is an interface to implement, not an annotation — @CustomScalar is the annotation | technique | 9/15 |
| GE-20260811-dba1d8 | Fail-closed @DefaultBean for security SPIs — sentinel value that never matches forces explicit opt-in | technique | 8/15 |
| GE-20260812-d92fa8 | Virtual threads eliminate the need for reactive Uni wrappers on synchronous SPIs | technique | 9/15 |
| GE-20260812-f2236d | Uni retention policy — API boundaries yes, internal SPIs no | convention | 8/15 |
| GE-20260812-8db18f | Maven dependency:unpack silently overwrites portal directory — manual copies lost on rebuild | gotcha | 9/15 |
| GE-20260812-10117e | PostgreSQL JSONB column rejects varchar binding from JPA AttributeConverter | gotcha | 11/15 |
| GE-20260812-5fe880 | Quarkus cross-JAR orm.xml mapped-superclass discovery works correctly | gotcha | 9/15 |
| GE-20260812-ba7ee4 | Jackson ORDER_MAP_ENTRIES_BY_KEYS for deterministic JSON without JCS library | technique | 9/15 |
| GE-20260812-8cfcd2 | H2 2.x accepts JSONB as a type alias for JSON | undocumented | 9/15 |
| GE-20260813-193670 | quarkus-websockets-next package is io.quarkus.websockets.next (plural) — singular form fails silently | gotcha | 9/15 |
| GE-20260813-b4e2d8 | pages-push PushProducers creates vanilla ObjectMapper — Instant serialization fails via EventBroadcaster | gotcha | 10/15 |
| GE-20260813-33cf79 | Quarkus WebSocket UserData.TypedKey is final — anonymous subclass instantiation fails | gotcha | 8/15 |
| GE-20260813-482707 | Quarkus @TestHTTPResource gives http:// URI for WebSocket endpoints — Java WebSocket client requires ws:// | gotcha | 9/15 |
| GE-20260814-6ddb5c | ConcurrentHashMap guard key persists across Quarkus dev mode class reloads — 409 Conflict until JVM restart | gotcha | 9/15 |
| GE-20260814-a20746 | Classical MDS via power iteration — pure Java 2D projection without external libraries | technique | 9/15 |
| GE-20260814-8f18b9 | Quarkus bootstrap resolver rejects locally-installed SNAPSHOTs tracked against unavailable remote repo | gotcha | 11/15 |
| GE-20260814-8843ea | @Subscription is io.smallrye.graphql.api.Subscription — not in MicroProfile GraphQL spec | gotcha | 11/15 |
| GE-20260814-93a3f3 | CDI.current().select() returns proxy — Method.invoke() fires interceptors correctly | technique | 9/15 |
| GE-20260814-5920f5 | @ConfigMapping validates all required properties at startup even when feature group is disabled | gotcha | 13/15 |
| GE-20260814-8bc7ef | QuarkusTest fails with misleading startup error in offline mode | gotcha | 9/15 |
| GE-20260814-cb5551 | WorkerResult has no isSuccess() — use outcome() instanceof check | undocumented | 8/15 |
| GE-20260814-eee153 | Case descriptor tests use anonymous inner classes, not Mockito | convention | 8/15 |
| GE-20260814-2bd7f4 | Deferred audit bridge for side-effect-free SPIs via ApplicationScoped pending store | technique | 8/15 |
| GE-20260814-0fcc1a | CaseLifecycleEvent CDI observer for cross-cutting case state reactions | technique | 9/15 |
| GE-20260814-58bc55 | ReconciliationLoop has no status() API — use getDesired() as presence check | undocumented | 8/15 |
| GE-20260814-cba922 | JAX-RS path conflict resolution with /ops sub-path for co-located resources | convention | 8/15 |
| GE-20260814-05ef39 | ComplianceSupplement must be attached before LedgerEntry.save() — post-hoc attachment corrupts Merkle chain | gotcha | 11/15 |
| GE-20260814-d2b419 | AdaptationCause is sealed — cannot create custom subtypes outside engine package | gotcha | 10/15 |
| GE-20260814-426631 | AdaptationContext constructor rejects null for case-specific fields even when unused | gotcha | 9/15 |
| GE-20260814-c351f2 | Quarkus reactor rejects two packaging:quarkus modules — Quinoa must live in the app module | gotcha | 10/15 |
| GE-20260814-2d0df2 | Test inner classes extending CDI beans are discovered by Quarkus augmentation — use @Vetoed | gotcha | 10/15 |
| GE-20260814-8f18b9 | Quarkus bootstrap resolver rejects locally-installed SNAPSHOTs tracked against unavailable remote repo | gotcha | 11/15 |
| GE-20260816-01708f | Quarkus default PU loses @Default EntityManager when a named PU is added without explicit packages | gotcha | 11/15 |
| GE-20260816-d18a02 | GraphQL resolver modules should depend on api SPIs, not runtime modules — prevents JPA leak | technique | 10/15 |
| GE-20260816-c7cc7f | SmallRye GraphQL rejects Map<String,Object> in @Type/@Input records — use Json custom scalar | gotcha | 9/15 |
| GE-20260816-6635e1 | ChannelObserver<S> bridges MessageObserver + EventSource + projection state — single type for channel-driven pattern termination | technique | 10/15 |
| GE-20260816-8b91bf | JAX-RS path collision when foundation and app resources share the same @Path base | gotcha | 10/15 |
| GE-20260816-59f280 | Integration-tier apps must not depend on each other — promote reusable capabilities to foundation | technique | 9/15 |
| GE-20260816-2058bc | qhorus Space model is complete but undocumented in consumer guides | undocumented | 8/15 |
| GE-20260816-082f92 | jsonschema2pojo additionalProperties:true generates empty class — convertValue returns empty map | gotcha | 10/15 |
| GE-20260816-739630 | Pass raw JsonNode alongside generated schema type for free-form YAML fields | technique | 9/15 |
| GE-20260816-d231a6 | Surefire rerun masks WorkItem outcome validation error as Awaitility timeout | gotcha | 10/15 |
| GE-20260816-d55f9d | Combined gate-approval-and-drain Awaitility pattern eliminates sequential timeout budget splitting | technique | 9/15 |
| GE-20260817-190e09 | HQL CURRENT_TIMESTAMP in UPDATE SET rejects Instant fields — Hibernate 7 semantic type checker | gotcha | 12/15 |
| GE-20260817-7dfc03 | rest-assured $.size() GPath returns null on root-level primitive JSON arrays | gotcha | 9/15 |
| GE-20260817-e227c7 | CDI events for decoupling foundation REST resources from optional push modules | technique | 9/15 |
| GE-20260817-25af6d | pages-push-runtime PushProducers omits @DefaultBean for SessionSender — unsatisfied CDI dependency | gotcha | 9/15 |
| GE-20260817-c4c4c0 | LambdaExpression implements both ExpressionEvaluator and CompiledExpression — bypasses expression registry for pre-compiled ganglion rules | technique | 8/15 |
| GE-20260817-cfa0c8 | Quarkus @BuildStep methods silently skipped when producing no build items | gotcha | 11/15 |
| GE-20260817-bbfbf5 | Jandex index.getAnnotations() requires annotation TYPE to be indexed — not just annotated classes | gotcha | 10/15 |
| GE-20260817-f30a97 | Quarkus extensions need quarkus-extension.properties in runtime JAR for build step discovery | gotcha | 9/15 |
| GE-20260817-a19495 | QuarkusUnitTest.assertException() as build step diagnostic — verify steps run by deliberate exception | technique | 8/15 |
| GE-20260817-48caeb | SyntheticBeanBuildItem with RUNTIME_INIT recorder requires setRuntimeInit() — error blames SyntheticBeansProcessor not your code | gotcha | 11/15 |
| GE-20260817-ab5489 | casehub-engine schema changes require explicit mvn install before dependent modules compile | gotcha | 9/15 |
| GE-20260817-d4b0f8 | Slot engine .mvn/maven.config isolates Maven repo — platform must be installed into slot .m2 | gotcha | 8/15 |
| GE-20260817-8b0648 | Java APT annotationProcessorPaths isolates classloader from compilation classpath — Jandex index scanning fails | gotcha | 10/15 |
| GE-20260817-55c9b2 | CDI @Decorator for transparent callback routing on NamedStrategy SPIs — metadata methods delegate, business methods route | technique | 9/15 |
| GE-20260818-5d1cc4 | Claudony @QuarkusTest fails with 7 CDI deployment errors after engine SNAPSHOT update — CaseDefinitionRegistry excluded but still referenced | gotcha | 10/15 |
| GE-20260818-c71c94 | NoOpJobScheduler blocks ALL test compilation when engine SPI changes return types — symptom is 11 errors in one file, cause is transitive SNAPSHOT drift | gotcha | 9/15 |
| GE-20260818-b9470a | New qhorus submodules need dependencyManagement entries in BOTH parent POM and consuming project parent — missing entry gives 'version missing' despite other qhorus deps resolving fine | gotcha | 8/15 |
| GE-20260818-46c433 | Mutiny BroadcastProcessor observer null-guard silently drops events — subscribers hang | gotcha | 9/15 |
| GE-20260818-c69f20 | JSON schema default value makes generated getter never return null | gotcha | 9/15 |
| GE-20260818-deface | MVEL3 generated code cannot access inner classes of package-private test classes | gotcha | 8/15 |
| GE-20260818-68c8a3 | TypedEvaluator pattern — carry context class on expression evaluator for typed evaluation | architectural | 10/15 |
| GE-20260818-c62fe5 | Quarkus Arc ignores synchronous @Observes in test-classpath @ApplicationScoped beans — production observers work, test observers silently fail | gotcha | 12/15 |
| GE-20260818-78bf96 | pages-data wsSource uses 'subscribe' wire protocol, incompatible with EventBroadcaster's topic-based 'event' protocol — events silently not delivered | gotcha | 11/15 |
| GE-20260818-c2f072 | Testing MCP domain dispatch without CDI — annotation scanning and reflective invocation | technique | 10/15 |
| GE-20260818-0dd695 | EventBroadcaster is non-final and can be subclassed for test interception | undocumented | 8/15 |
| GE-20260818-d7915b | SyntheticBeanBuildItem.supplier() silently fails at augmentation when Supplier lambda captures non-recordable objects | gotcha | 10/15 |
| GE-20260818-0d06dd | Quarkus void @BuildStep that consumes but produces no build item is silently never scheduled | gotcha | 9/15 |
| GE-20260818-2589ee | CDI @Decorator with @Delegate does NOT auto-generate delegate methods at compile time | gotcha | 9/15 |
| GE-20260818-dd67f0 | AutoCloseable ThreadLocal context markers prevent leaks on exception | technique | 9/15 |
| GE-20260818-61ed16 | Selective CDI interface injection controls decorator interception scope | technique | 10/15 |
| GE-20260818-907d8c | Per-thread ambient compression defeats channel-level intent in ChatObservationRenderer | gotcha | 8/15 |
| GE-20260818-ef724f | Instant.now() constructor initialization races with test timestamps — isAfter excludes equal | gotcha | 8/15 |
| GE-20260818-246c99 | Bridge interfaces referencing both core and protocol types belong in the downstream module | convention | 8/15 |
| GE-20260818-1cf8b5 | Single-entry volatile cache for evaluation-cycle POJO deduplication in @ApplicationScoped beans | technique | 9/15 |
| GE-20260818-67d25e | jsonschema2pojo oneOf: [string, object] generates Object return type — silently breaks all callers | gotcha | 8/15 |
| GE-20260818-043feb | Quarkus @InterceptorBinding on interceptor class causes Jandex build validation to see interceptor's own methods as annotated targets | gotcha | 10/15 |
| GE-20260819-305ddb | Drools record field change produces misleading CDI errors from stale augmentation cache | gotcha | 10/15 |
| GE-20260819-b83954 | QhorusDashboardService CDI failure is pre-existing — not caused by record changes | undocumented | 8/15 |
| GE-20260819-3e7715 | Quinoa dev WebSocket proxy intercepts backend WebSocket endpoints | gotcha | 9/15 |
| GE-20260819-519340 | SmallRye JWT blocks WebSocket upgrades without explicit permit policy | gotcha | 9/15 |
| GE-20260819-c5f890 | Sequential Vert.x event-bus publishes have no ordering guarantee for @RunOnVirtualThread handlers — downstream consumer may query uncommitted state | gotcha | 9/15 |
| GE-20260819-e4a624 | Test Quarkus build extension validation with Jandex Indexer API instead of QuarkusUnitTest | technique | 9/15 |
| GE-20260819-2a0737 | Proxy service layer accidentally couples individual operations to aggregation layer | gotcha | 8/15 |
| GE-20260819-d81584 | Dual-addressing resolver at REST boundary unifies UUID and name-based API consumers | technique | 9/15 |
| GE-20260820-d014c7 | Layered module records referencing execution-tier types must live in the execution module — import resolution trumps conceptual classification | gotcha | 10/15 |
| GE-20260820-a43996 | quarkus-mcp-server ToolManager.newTool().setServerName() rejects named servers — programmatic tools can only register on the default server | gotcha | 10/15 |
| GE-20260820-ac6cc7 | Quarkus extension classloader rejects CDI interceptors referencing types across extension boundaries | gotcha | 12/15 |
| GE-20260820-563a2d | POST-based SSE testing with java.net.http.HttpClient — SseEventSource is GET-only | technique | 10/15 |
| GE-20260820-c19b68 | CbrQuery has no producerAgentId filter — agent-scoped memory queries return all agents' data | gotcha | 9/15 |
| GE-20260820-aa31ab | Memory eviction test passes unexpectedly — composite retention score masks low importance with high recency | gotcha | 9/15 |
| GE-20260820-1e268b | quarkus-mcp-server ResourceManagerImpl.subscribe() blocks template-resolved URIs — only static resources are subscribable | gotcha | 14/15 |
| GE-20260820-e8e36f | quarkus-mcp-server CompletionManager.removeCompletion() NPE — CompletionInfo.name() returns null for some entries | gotcha | 10/15 |
| GE-20260820-a43996 | quarkus-mcp-server programmatic setServerName() rejects named servers — all Manager APIs affected (Tool, Resource, Template, Completion) | gotcha | 10/15 |
| GE-20260820-d4e011 | FeatureVectorCbrCase requires non-blank solution field — empty string fails runtime validation | gotcha | 9/15 |
| GE-20260820-d9129a | Familiarity score needs volume factor — Laplace smoothing alone lets single interactions jump to high relationship stages | technique | 9/15 |
| GE-20260820-a31880 | Quarkus test @ApplicationScoped beans clash with production @DefaultBean during augmentation | gotcha | 11/15 |
| GE-20260820-cb694c | WorkItemLifecycleEvent has no caseId — use CallerRef.parse() to extract from callerRef | gotcha | 9/15 |
| GE-20260820-faa856 | Flyway duplicate version error when merging multiple module migration paths | gotcha | 8/15 |
| GE-20260820-dda118 | CompoundCompletionEvaluator transitions ALL-semantics parent to COMPLETED even when a child is FAULTED | gotcha | 8/15 |
| GE-20260820-0b708f | PlanItem.markCompleted() throws IllegalStateException when called from PENDING — must transition through RUNNING first | gotcha | 8/15 |
| GE-20260820-114e9a | @SubjectId requires UUID and triggers GOAP inference — two composition pitfalls when combining ledger and engine annotations | gotcha | 9/15 |
| GE-20260821-601212 | Java record component auto-implements interface method when name matches — no @Override needed | technique | 8/15 |
| GE-20260821-fd5cc7 | GOAP cost enrichment flips action selection in contingency tests — fixture costs must be asymmetric | gotcha | 8/15 |
| GE-20260821-95732b | Shared AtomicBoolean for nested executor cancellation — avoids child-driver tracking | technique | 9/15 |
| GE-20260821-26161b | Quarkus recorder rejects Java records with non-canonical constructors | gotcha | 11/15 |
| GE-20260821-b708dc | QuarkusUnitTest only works in the deployment module — fails silently in other modules | gotcha | 9/15 |
| GE-20260822-86fce9 | Vert.x event bus rejects custom Java records without MessageCodec — publish as JsonObject instead | gotcha | 12/15 |
| GE-20260822-f78d02 | Jackson default ObjectMapper fails on java.time.Duration nested in records — register JavaTimeModule | gotcha | 10/15 |
| GE-20260822-b5cf32 | LangChain4j 1.14.1 ToolSpecification.builder().parameters() takes JsonObjectSchema, not JsonSchemaElement | undocumented | 9/15 |
| GE-20260822-0a4eed | db-scheduler v16 shades cron-utils — imports from com.cronutils fail | gotcha | 8/15 |
| GE-20260822-3c7f0f | db-scheduler OneTimeTask reschedule from handler causes duplicate key | gotcha | 9/15 |
| GE-20260822-74a43e | SyntheticBeanBuildItem.addQualifier() silently removes @Default — unqualified @Inject stops resolving | gotcha | 8/15 |
| GE-20260822-b33f5c | ONNX models with padding masks: z-score normalization must skip zero-padded windows | gotcha | 9/15 |
| GE-20260823-7b17ad | TensorClassifier applies softmax internally — InMemoryInferenceModel test values are raw logits, not probabilities | gotcha | 9/15 |
| GE-20260823-8a1b86 | jandex-gizmo2 from quarkus-arc-deployment does not expose Jandex Indexer at compile scope | gotcha | 9/15 |
| GE-20260823-28398d | SequenceBuilder.agents() must be called before build() — routing and termination only set inside agents() | gotcha | 10/15 |
| GE-20260823-bff285 | Jandex Indexer API for fast Quarkus build extension validation tests — 60ms vs seconds | technique | 10/15 |
| GE-20260618-08cb96 | Named Hibernate ORM persistence unit requires both @PersistenceUnit qualifier AND packages config for entity discovery | gotcha | 11/15 |
| GE-20260823-761bac | CDI @ApplicationScoped serves dual purpose — removing it for 'zero deps' silently breaks SPI discovery via Instance<T> | gotcha | 13/15 |
| GE-20260823-7346ff | Record-to-interface field migration — fix sealed interface hierarchy top-down, then remove record constructor param from all call sites | technique | 10/15 |
| GE-20260823-bf3452 | Extracting test stubs to shared testing/ module creates Maven cyclic deps when stubs implement module-internal types | gotcha | 10/15 |
| GE-20260823-11ffe5 | CDI-discovered functional interfaces with implicit category: all-instances × all-categories iteration requires self-filtering | gotcha | 8/15 |
| GE-20260823-5b705f | TopicRegistry silently accepts slash-delimited topics — wildcard matching breaks | gotcha | 10/15 |
| GE-20260823-edbf2b | composite() source replaces REST snapshot with empty WebSocket accumulator on first push | gotcha | 10/15 |
| GE-20260823-22f56f | Quarkus multi-module sibling beans need explicit index-dependency after mvn clean | gotcha | 10/15 |
| GE-20260823-43c64b | SmallRye Config rejects empty string for required String config properties | gotcha | 9/15 |
| GE-20260824-e2f1ba | Enforcement side effects inside @Transactional dispatch are silently rolled back when the method throws | gotcha | 11/15 |
| GE-20260824-7263e2 | DriveSource Map.put overwrites existing axis values — use DriveComposer modulation layer for cross-axis effects | gotcha | 9/15 |
| GE-20260824-cd6a90 | neocortex TimeSeries timestampField must be declared in innerFields — crashes at startup if omitted | gotcha | 11/15 |
| GE-20260824-829f7a | neocortex retrieveSimilar() does not expose DTW alignment paths — re-run DtwSimilarity.compute() on retrieved cases | undocumented | 10/15 |
| GE-20260824-2eb1d7 | victools/jsonschema-generator custom module patterns for type replacement and post-processing | technique | 8/15 |
| GE-20260824-9f3788 | Standard DTW forces full endpoint alignment — subsequence lookahead requires timestamp matching | gotcha | 13/15 |
| GE-20260825-f5dd2b | casehub engine-runtime does not compile-depend on engine-planning — relationship is CDI-only | undocumented | 9/15 |
| GE-20260825-a38514 | Instant.EPOCH as initial watermark triggers quiet period bypass on first compositor synthesis — tests expecting gate enforcement must provide recent state | gotcha | 11/15 |
| GE-20260825-ba18b3 | Polymorphic sealed hierarchy serialization to CBR features — type discriminator pattern | technique | 8/15 |
| GE-20260825-bf13fa | Maven SNAPSHOT jar inspection misleads — javap shows stale bytecode while Maven compiles against a different locally-installed version | gotcha | 9/15 |
| GE-20260825-f4565a | Jackson SimpleModule has no setMixIn — register mixins via setupModule(SetupContext) | gotcha | 8/15 |
| GE-20260825-dc6ef1 | Quarkus immutable cache headers on static resources prevent browser cache busting | gotcha | 11/15 |
| GE-20260825-a9ca3c | Scenario runTo never pauses — name vs label mismatch in step result matching | gotcha | 9/15 |
| GE-20260827-d453bd | quarkus.index-dependency causes SmallRye GraphQL schema failure on sealed interfaces — 'Object must define one or more fields' | gotcha | 12/15 |
| GE-20260827-50b67b | Wrap external module types in local records to isolate @GraphQLApi schema from Jandex index scope | technique | 10/15 |
| GE-20260827-d5a3cf | H2 reserved-word columns cause misleading 'expected identifier' in Quarkus drop-and-create | gotcha | 9/15 |
| GE-20260827-d4cf1d | Quarkus arc.exclude-types requires full injection chain exclusion | gotcha | 10/15 |
| GE-20260827-abc094 | Quarkus deployment test inner classes leak into all @RegisterExtension Jandex indexes | gotcha | 10/15 |
| GE-20260827-4e692c | JPA JOINED inheritance — CREATE INDEX on subclass table cannot reference parent table columns | gotcha | 9/15 |
| GE-20260827-6b92ca | Quarkus websockets-next @OnBinaryMessage rejects ByteBuffer — use byte[] | gotcha | 9/15 |
| GE-20260828-5a3272 | @Observes on @QuarkusTest classes causes engine settlement timeout with virtual threads | gotcha | 10/15 |
| GE-20260830-823543 | TSJ (ts2jvm) embeddable use fails — emit-backend-tokens.cjs not bundled in JAR | gotcha | 10/15 |
| GE-20260831-1e506c | Flyway consolidation leaves stale delta migrations with wrong table names — silent in prod, fails on clean-at-start | gotcha | 12/15 |
| GE-20260831-f91b16 | JarURLConnection fails on JARs without directory entries — extract path and use JarFile directly | gotcha | 11/15 |
| GE-20260831-63ecf4 | Jandex Indexer.indexClass() for unit testing Quarkus @BuildStep methods without starting Quarkus | technique | 9/15 |
| GE-20260901-118b8b | EU DSS 6.2 requires 3 explicit dependencies not pulled transitively by dss-pades-pdfbox or dss-cades | gotcha | 11/15 |
| GE-20260901-defe71 | sherpa-onnx SIGSEGV from ORT API version mismatch after native library swap | gotcha | 13/15 |
| GE-20260901-4be506 | jsonschema2pojo as parse-only library — bypass JCodeModel for custom output formats | technique | 10/15 |
| GE-20260901-52fded | jsonschema2pojo silently generates nothing when schema has only $defs — no root type | gotcha | 9/15 |
| GE-20260903-d37d59 | Stream.max() with secondary Comparator picks largest in ALL dimensions — reverse tiebreaker for smallest-key-on-tie | technique | 9/15 |
| GE-20260903-112d3c | Maven flatten plugin silently strips dependency versions — downstream Quarkus codegen fails with unresolvable artifact | gotcha | 11/15 |
| GE-20260905-5296aa | Stateless sweep-based controller converges without persistent state — finite resources guarantee termination | technique | 10/15 |
| GE-20260905-7daa5b | @Transactional silently bypassed on @PostConstruct in Quarkus ArC — use @Observes StartupEvent | gotcha | 12/15 |
| GE-20260905-176c58 | Mockito verify resolves wrong overload when class has generic + specific method pair | gotcha | 10/15 |
| GE-20260905-8ad253 | Bulk type-parameter addition to class declarations shadows imports — generification creates accidental type variables | gotcha | 10/15 |
| GE-20260909-3488d5 | MvelExpressionEngine.compile() rejects Object.class as context type — IntrospectionException with misleading message | gotcha | 10/15 |
| GE-20260909-865486 | victools SealedHierarchyModule generates camelCase discriminators — silently mismatches Jackson @JsonSubTypes kebab-case names | gotcha | 11/15 |
| GE-20260909-8fb2e4 | Jandex loses generic type parameters on @ConfigProperty Optional<List<>> — generator emits raw Optional | gotcha | 9/15 |
| GE-20260909-81809c | Jandex-based Spring auto-config generator from Quarkus CDI @Produces — Quarkus as source of truth | technique | 10/15 |
| GE-20260909-c81437 | module-core/module/module-spring naming for dual-framework extraction | convention | 8/15 |
| GE-20260909-8b0e55 | Panache named-PU: raw JPQL via getEntityManager() fails with UnknownEntityException but Panache list/count/find work | gotcha | 11/15 |
| GE-20260910-c6f648 | Quarkus @Scheduled methods silently reject arbitrary CDI bean parameters | gotcha | 13/15 |
| GE-20260910-fc414e | Event<T> to Consumer<T> for framework-neutral core extraction | technique | 11/15 |
| GE-20260910-27296d | MvelExpressionEngine PojoAdapter fails for Java records — UnsolvedSymbolException on record component access | gotcha | 9/15 |
| GE-20260910-8ecdb7 | Core extraction breaks downstream test constructors — CDI-to-POJO migration changes public API | gotcha | 9/15 |
| GE-20260910-9dde45 | Dual event dispatch for mixed Vert.x EventBus + CDI Event<T> codebases | technique | 8/15 |
| GE-20260910-e70acd | Typed event wrappers for dynamic Vert.x EventBus address dispatch | technique | 8/15 |
| GE-20260910-8791cd | Per-tenant phase iteration loses swap-and-reset snapshot when global state is cleared on first tenant | gotcha | 10/15 |
| GE-20260910-2a660e | k-core community detection includes synthetic nodes, inflating their own communities | gotcha | 9/15 |
| GE-20260911-d84813 | AdaptiveSearchConfig constrains gapThreshold to [0,1] — breaks CE-score-based gap detection on migration | gotcha | 11/15 |
| GE-20260911-33c7cb | AdaptiveFilter enforces minResults even when all scores are below scoreFloor | gotcha | 9/15 |
| GE-20260911-c52ab6 | Jackson @JsonSubTypes on sealed interfaces prevents runtime addition of custom YAML type discriminators — extensible registries must override existing type names | gotcha | 9/15 |
| GE-20260911-3215dc | PerceptionFilter uses content degradation not binary filtering — sections degrade to resolution tier fallbacks instead of being removed | technique | 8/15 |
| GE-20260911-742830 | IntelliJ built-in LSP API (com.intellij.platform.lsp) is Ultimate-only — not in Community Edition | gotcha | 9/15 |
| GE-20260911-cc8814 | Kotlin compiler in Gradle 8.x throws IllegalArgumentException on JDK 26 — error message is just the version string | gotcha | 8/15 |
| GE-20260912-ff141b | Neocortex cognitive stack is fully built but undiscovered — CognitiveProfile, PerspectivalResolver, CognitiveDerivationEngine, ConversationBridge | undocumented | 9/15 |
| GE-20260715-01a695 | MVEL3 single-quoted strings fail with UnsolvedSymbolException | gotcha | 11/15 |
| GE-20260914-2fa3d1 | MVEL3 LazyMapMvelExpression fails when first event lacks a map key used in expression | gotcha | 12/15 |
| GE-20260914-1ec5c0 | Spring Boot BOM at Maven parent level breaks rest-assured @QuarkusTest GET handlers on Java 26 | gotcha | 11/15 |
| GE-20260914-6fc5ce | Map key collision when using getClass().getSimpleName() on decorator-wrapped objects | gotcha | 10/15 |
| GE-20260914-f53be7 | Jandex-based APT can't scan the compiling module's own index — SPI interfaces must live in a dependency JAR | gotcha | 12/15 |
| GE-20260914-3854b8 | APT code generators produce outputs for all indexed interfaces on classpath — need explicit domain filtering | gotcha | 10/15 |
| GE-20260914-631772 | Jandex MethodInfo has no parameterAnnotation(int, DotName) — must iterate method.annotations() and filter by position | gotcha | 9/15 |
| GE-20260914-e9b339 | @Produces @ApplicationScoped with unproxyable return type — exclude-types is useless, use @Singleton | gotcha | 12/15 |
| GE-20260914-f5ea14 | Quarkus ${ENV_VAR:} empty-default expression in application.properties breaks CDI startup | gotcha | 10/15 |
| GE-20260914-659d40 | Nimbus JOSE+JWT Ed25519Signer/Verifier silently require Google Tink dependency | gotcha | 11/15 |
| GE-20260914-cf2ac2 | Extract raw 32-byte Ed25519 public key from JCA EdECPublicKey for Nimbus OctetKeyPair | technique | 8/15 |
| GE-20260914-01b1b6 | Quarkus index-dependency for multi-bean JARs brings conflicting CDI beans — use manual @Produces instead | gotcha | 12/15 |
| GE-20260914-7a71d5 | eidos-org runtime transitively requires eidos-core SPIs — use org-api + org-memory only | gotcha | 10/15 |
| GE-20260914-43d628 | Testing AbstractNarrativeSignalStrategy — use real EventStreamBus, not mocked publish() | technique | 8/15 |
| GE-20260914-fc2373 | IntelliJ MCP ide_replace_text_in_file writes to in-memory Document buffer — changes invisible to Maven/javac until ide_sync_files flushes to disk | gotcha | 12/15 |
| GE-20260914-6077b8 | Maven annotationProcessorPaths creates an isolated classpath — Jandex indexes from compile dependencies are invisible to the APT | gotcha | 9/15 |
| GE-20260914-248827 | Synthetic test-scoped annotation stubs for Jandex-based scanner testing | technique | 10/15 |
| GE-20260914-b2a01e | SmallRye Config rejects empty-string @ConfigProperty defaultValue in CDI producer method parameters — use Optional<String> instead | gotcha | 10/15 |
| GE-20260914-863ffc | WebClient.create(Vertx.vertx()) per HTTP call silently leaks Vert.x event loop groups — create WebClient once from injected Vertx | gotcha | 8/15 |
| GE-20260914-638e46 | APT-generated REST endpoints return 200 with null body instead of 404 for missing resources | gotcha | 9/15 |
| GE-20260914-714a71 | Java APT without -parameters flag produces positional arg0/arg1 names in generated REST query parameters | gotcha | 8/15 |
| GE-20260915-297606 | JDK HttpClient created per reconnect iteration leaks thread pools silently | gotcha | 10/15 |
| GE-20260915-d115fb | Vert.x WebSocket tests flake on cold JVM — @BeforeAll warmup eliminates class-loading timeouts | gotcha | 9/15 |
| GE-20260915-aa3b7f | Non-generic CDI registry pattern avoids type erasure with generic SPIs | technique | 9/15 |
| GE-20260915-0a4009 | CDI @Decorator simulation requires flat interfaces — capability-based SPIs break method-level interception | technique | 10/15 |
| GE-20260916-41eca8 | Maven APT classloader isolates Jandex indexes from compile dependencies | gotcha | 10/15 |
| GE-20260916-bbe75d | OverlayRef is a utility class not a NodeRef subtype — instanceof check always fails | gotcha | 9/15 |
| GE-20260916-4a6bf5 | Per-relationship trust from per-actor Bayesian Beta model via attestor-filtered scoring | technique | 10/15 |
| GE-20260916-2fcb25 | Lightweight ledger trust scoring — InMemoryLedgerEntryRepository + PlainLedgerEntry + TrustScoreComputer | technique | 9/15 |
| GE-20260917-1f47ef | Flyway 12 removes cleanOnValidationError() — Spring Boot 3.4 FlywayAutoConfiguration crashes at startup | gotcha | 10/15 |
| GE-20260917-2b4c9f | @DataJpaTest without @SpringBootApplication fails with Unable to retrieve @EnableAutoConfiguration base packages | gotcha | 9/15 |
| GE-20260917-78b797 | banCircularDependencies enforcer rule misses cross-repo multi-module cycles | gotcha | 9/15 |
| GE-20260917-91b5e6 | Cross-repo Maven cycle detection via pom.xml parsing — no Maven execution needed | technique | 8/15 |
| GE-20260814-58bc55 | ReconciliationLoop.getDesired() throws for unknown tenants — not a null-safe presence check | gotcha | 8/15 |
| GE-20260918-9c8f7b | CDI Event<CloudEvent>.fireAsync() is the emission path to RAS ganglia | technique | 9/15 |
| GE-20260918-4bff26 | EventStreamBus.subscribe() delivers LevelEvent<T> wrapper, not raw T | gotcha | 8/15 |
| GE-20260918-8d46b2 | REST Assured 5.5 + Groovy 5 NPE — ClosureMetaClass.invokeOnDelegationObject crashes at Class.isAssignableFrom | gotcha | 13/15 |
| GE-20260918-df44b4 | Spring Boot 4 modularization moves @DataJpaTest and @EntityScan to new packages and modules | gotcha | 10/15 |
| GE-20260918-7888de | Generated CDI @Decorator local variables collide with delegate method parameter names | gotcha | 9/15 |
| GE-20260920-d78e88 | graphql-generator APT @Valid on body params requires jakarta.validation-api on consuming module classpath | gotcha | 11/15 |
| GE-20260921-59ddda | Quarkus @WrapBusinessError interceptor fires on all methods but only wraps exceptions for @Tool-annotated methods | gotcha | 9/15 |
| GE-20260921-1382ff | CDI @Decorator generators cannot intercept capability sub-interface methods — recursive wrapper generation needed for composite SPIs | technique | 13/15 |
| GE-20260921-8676a0 | Hybrid ref + simulation layering via CDI decorator precedence — three composable modes from one architecture | technique | 10/15 |
| GE-20260921-be4cc8 | JPA hard-coded enum value lists silently diverge from Java enum classification methods | gotcha | 12/15 |
| GE-20260922-34ceef | Flow.Subscription is not generic — asymmetric with Flow.Publisher/Subscriber/Processor | gotcha | 9/15 |
| GE-20260802-44a85e | Maven SNAPSHOT 401 failure cache survives _remote.repositories purge — rebuild upstream repos from source instead | gotcha | 8/15 |
| GE-20260923-357707 | Maven addCompileSourceRoot silently ignores non-Java resources in generated output directory | gotcha | 12/15 |
| GE-20260923-5bb52a | Spring @ConditionalOnMissingBean without type checks concrete return type, not SPI interface | gotcha | 11/15 |
| GE-20260923-16782e | Maven project.addResource appends to list — later resources overwrite earlier ones | gotcha | 9/15 |
| GE-20260719-1309d7 | Jackson mixin-scoped @JsonTypeInfo — isolate polymorphic type info to a specific ObjectMapper | technique | 9/15 |
| GE-20260923-2462e0 | Spring Boot 4 moves HealthIndicator, Health, Status to spring-boot-health module | breaking | 12/15 |
| GE-20260923-fecfc5 | Micrometer timer for cold Mutiny Multi streams must use deferred + onTermination | technique | 10/15 |
| GE-20260923-99f67b | Java switch pattern matching on sealed interfaces fails with generic type parameters — 'duplicate unconditional pattern' | gotcha | 8/15 |
| GE-20260923-8a6181 | Qute @Inject Template field name does not resolve to subdirectory or hyphenated template paths | gotcha | 8/15 |
| GE-20260923-941689 | @RunOnVirtualThread without @Transactional silently breaks JPA — queries return empty on virtual threads | gotcha | 11/15 |
| GE-20260923-e81faa | orm.xml mapped-superclass lets api modules stay JPA-free while Hibernate maps inherited fields | technique | 10/15 |
| GE-20260923-9393de | Java generics invariance breaks covariant SPI extraction — Optional<Entity> is not Optional<Base> | gotcha | 8/15 |
| GE-20260822-b33f5c | ONNX z-score normalization of zero-padded windows must match training — skip or normalize, never mismatch | gotcha | 9/15 |
| GE-20260924-bb5f55 | Quarkus orm.xml <entity> element silently overrides @OneToMany annotation metadata | gotcha | 11/15 |
| GE-20260927-8a2eb6 | Blocking SPI interface decouples reactive session manager from framework-neutral execution manager | technique | 9/15 |
| GE-20260602-c4a68a | Dual-constructor aggregator: CDI constructor with ManagedExecutor + package-private test constructor for plain JUnit | technique | 9/15 |
| GE-20260928-b3449a | Colocate Recorder factories with descriptor types to avoid cyclic Maven dependency in core extraction | technique | 9/15 |
| GE-20260928-7830db | Raw PAD mood values don't influence LLM behavior — emotional labels required | gotcha | 12/15 |
| GE-20260928-bf3f42 | Java annotation attributes require enum types — blocks enum-to-record migration | gotcha | 9/15 |
| GE-20260928-1e3a2e | Jackson YAML: widening Map<String,String> to Map<String,Object> silently coerces boolean-like words | gotcha | 10/15 |
| GE-20260929-802000 | @McpDomain APT generates invalid Java for primitive type parameters — new int() in REST wrappers | gotcha | 9/15 |
| GE-20260929-484015 | SC2 replay multi-select train commands use Event(id=103) continuation — scelight silently drops them | gotcha | 12/15 |
| GE-20260929-ef0897 | jackson-jq Scope.setValue() ambiguous overload — inline valueToTree() fails to compile | gotcha | 8/15 |
| GE-20261001-d1b767 | Google Drive Java API File.size rejects numeric JSON — requires string despite Long field type | gotcha | 10/15 |
| GE-20261001-d88376 | @McpDomain REST routes silently return 404 without domainFilter compiler arg | gotcha | 15/15 |
| GE-20261001-28a02a | Maven silently drops all transitive dependencies when installed POM has unresolved version properties | gotcha | 12/15 |
| GE-20260923-5bb52a | Spring @ConditionalOnMissingBean without type checks concrete return type, not SPI interface | gotcha | 11/15 |
| GE-20261001-eec161 | CDI circular deps silently break in Spring @Bean methods — allow-circular-references doesn't help | gotcha | 10/15 |
| GE-20261001-d7f187 | quarkus.arc.exclude-types silently fails for producer method return types | gotcha | 11/15 |
| GE-20260521-0bd1e6 | @Alternative without @Priority silently disables @IfBuildProperty-gated beans — dependencies activate, service does not | gotcha | 11/15 |
| GE-20261002-464f54 | Quarkus CDI arc.exclude-types silently fails after upstream package rename | gotcha | 11/15 |
| GE-20261003-189086 | Mutiny recoverWithMulti eagerly evaluates the recovery Multi during chain construction | gotcha | 13/15 |
| GE-20261004-79aabc | Quarkus multi-PU: unqualified @Inject EntityManager queries only the default PU — entities in named PUs are invisible | gotcha | 15/15 |
| GE-20261004-ffd7cc | Quarkus hibernate-orm.packages does not scan subpackages — each must be listed explicitly | gotcha | 12/15 |
| GE-20261004-7f4e10 | Jandex-based code generators emit Flow$Publisher import for java.util.concurrent.Flow.Publisher nested class | gotcha | 10/15 |
| GE-20261004-7e64d7 | Quarkus extension @Alternative repos with @DefaultBean NoOps silently discard all data when no consumer activates alternatives | gotcha | 10/15 |
| GE-20261005-ff25d1 | SmallRye @ConfigMapping rejects @ConfigProperty keys under the same prefix — startup fails with 'does not map to any root' | gotcha | 10/15 |
| GE-20261005-fec7ac | SmallRye @ConfigMapping shared nested interface type applies the same @WithDefault to all usage sites — silent config collision | gotcha | 13/15 |
| GE-20261005-0e344d | QuarkusUnitTest withApplicationRoot does not prevent Jandex-indexed dependency beans from being discovered — use quarkus.arc.exclude-types | gotcha | 10/15 |
| GE-20261005-57982c | Keyword-based cognitive appraisal checks are inert — measure discrimination before building on computational SEC pipelines | technique | 10/15 |
| GE-20261005-a2ef62 | Sibling domain records with different field names for the same concept cause silent YAML deserialization failure | gotcha | 9/15 |
| GE-20261005-fadf75 | Jackson readTree() silently drops second document in multi-doc YAML — use readValues() for multi-document support | gotcha | 10/15 |
| GE-20261006-0a9fda | WordNet classifies restaurants and shops as noun.artifact, not noun.location | gotcha | 10/15 |
| GE-20261006-3cf1f3 | GraphQL generator classifies Map as simple type — REST @QueryParam Map causes JAX-RS param converter failure | gotcha | 12/15 |
| GE-20261006-29679e | SmallRye GraphQL — List<?> wildcard resolves to Object type, causing InvalidSchemaException | gotcha | 10/15 |
| GE-20261006-56b2b7 | quarkus.arc.exclude-types only excludes CLASS beans — producer methods on non-excluded beans still activate | gotcha | 10/15 |
| GE-20261008-6f1b5e | Maven -Dtest with -am applies test filter to all reactor modules — upstream modules fail | gotcha | 10/15 |
| GE-20261008-3108aa | @DefaultBean overridden by downstream @ApplicationScoped — completely silent, no error, wrong implementation runs indefinitely | gotcha | 14/15 |
| GE-20261008-f34e61 | ConcurrentHashMap.values().stream().limit(N) silently excludes entries — search misses data non-deterministically | gotcha | 11/15 |
| GE-20261008-cc66d7 | JUL loggers created before JBoss LogManager installation silently lose messages in Quarkus | gotcha | 11/15 |
| GE-20261008-a8e584 | CDI @Observes on @Produces-managed beans silently never fires — observer methods require bean-defining annotations | gotcha | 12/15 |
| GE-20261008-bfdea9 | CDI Decorator tiering — pure logic in CDI-free module, thin @Decorator subclass in CDI-enabled module | technique | 9/15 |
| GE-20261008-6575cd | @IfBuildProperty(enableIfMissing=true) + @ConfigMapping — disabled test profile crashes with ConfigValidationException | gotcha | 10/15 |
| GE-20261008-27f8cc | ConcurrentHashMap batch population exposes partial state to concurrent readers — use volatile snapshot swap | gotcha | 12/15 |
| GE-20261008-2c5ee4 | Event coalescing must preserve metadata from dropped submissions — accumulate in the gate | technique | 11/15 |
| GE-20261010-78d59a | Decorator pass-through methods silently bypass cross-cutting concerns added later | gotcha | 11/15 |
| GE-20261011-13dadc | EMA convergence ceiling masks reinforcement count — strength plateaus regardless of repetitions | gotcha | 10/15 |
| GE-20261011-89d8b5 | JSpecify @Nullable fails on fully-qualified type references — must import or use split placement | gotcha | 8/15 |
| GE-20261013-60dc83 | SmallRye Config rejects Optional<Map<K,V>> in @ConfigMapping interfaces | gotcha | 10/15 |
| GE-20261014-fcf91d | Quarkus Dev Services do not activate in pre-built jars started via ProcessBuilder — external database provisioning required | gotcha | 11/15 |
| GE-20261025-ea78d7 | SummarisationRunner drain-before-skip loses events when ContentSummariser wrapper skips invocation | gotcha | 12/15 |
| GE-20261025-867a9d | Engine EnvironmentObserver has hardcoded 100ms timeout — not configurable per observer | undocumented | 9/15 |
| GE-20261025-eeec80 | EmissionPolicy-level gating for async concurrency control — prevent drain-before-skip data loss | technique | 10/15 |
| GE-20261026-012063 | Maven code-generator plugins using filesystem paths race in cross-repo reactors | gotcha | 11/15 |
| GE-20261118-e0f022 | Map.copyOf rejects null values — silent NPE when copying record-derived maps | gotcha | 11/15 |
| GE-20261124-acbc2d | casehub-platform-agent-session-core vs agent-session — pool=disabled without CDI SessionBeans producer | gotcha | 8/15 |
| GE-20261126-f3f610 | hasAppBean() guard in Quarkus deployment modules misses duplicate SyntheticBeanBuildItem registrations | gotcha | 9/15 |
| GE-20261126-b989f8 | Adding Quarkus deployment module dependency resurfaces excluded transitive version conflicts | gotcha | 8/15 |
| GE-20261127-06212a | @UnlessBuildProperty enableIfMissing defaults to false — bean excluded when property absent | gotcha | 11/15 |
| GE-20261128-46f302 | Jackson readValue on JSON literal "null" returns Java null without throwing — try/catch defensive pattern misses it | gotcha | 12/15 |
| GE-20261212-305dc8 | Surefire <groups> in a Maven profile silently skips an untagged test named with -Dtest | gotcha | 10/15 |
| GE-20261213-cf062d | Dual-path method design for SPI implementations that need richer output | technique | 11/15 |
| GE-20261213-5e24dc | Preserve gerunds in regex-based text normalisation; delegate to lemmatiser | technique | 10/15 |
| GE-20261222-5d16dc | Fixed-point double truncation: mul(A, mul(B, C)) silently loses precision vs single-step computation | gotcha | 11/15 |
| GE-20270101-d2d9fa | MethodHandle.unreflect() on varargs methods returns VarArgs collector that double-wraps pre-constructed argument arrays | gotcha | 11/15 |
| GE-20270101-77bca4 | java.lang.reflect.Array.set() rejects Integer for boolean[] and char[] despite JVM int representation | gotcha | 9/15 |
