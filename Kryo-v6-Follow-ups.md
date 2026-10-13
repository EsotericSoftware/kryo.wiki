Open items found in the reviews of kryo-6 and postponed, or still open, checked against the code on 2026-10-13. Not planned for a particular release. Decisions and done items are in [Kryo v6 Ideas](Kryo-v6-Ideas).

**Fixes without a format change**

- [ ] Static `ClassValue` caches whose values reference Kryo classes (`CachedFields.SharedCaches.genericTypes`, `CodeGeneration.constructors`, `FinalFieldSetter.classFieldsCache`, `ClosureSerializer.closureClasses`, `RecordSerializer`) pin Kryo's class loader when Kryo lives in a child loader of the serialized classes. Fix idea: route types from a foreign loader to a `WeakHashMap`.
- [ ] `DefaultClassResolver.readName` checks the default serializer types before `Class.forName`, so a user class named like a JDK class with a default serializer is resolved as the JDK class, ignoring the Kryo class loader.
- [ ] Collection and map sizes aren't validated: a negative size throws an `IllegalArgumentException` from the constructor instead of a `KryoException`. Arrays are covered (https://github.com/EsotericSoftware/kryo/pull/1494). Open PR: https://github.com/EsotericSoftware/kryo/pull/1504.
- [ ] An application subclass of `TimeZone` without its own default serializer is read back as `TimeZone.getTimeZone(id)`, a different class.
- [ ] `ByteBufferOutput.setBuffer(byte[], int, int)` copies the right bytes but allocates `bytes.length`, sets the limit to `bytes.length` and the position to 0, so offset and count are ignored for the layout. https://github.com/EsotericSoftware/kryo/pull/1489 fixed only the `ByteBufferInput` constructor. Open PR: https://github.com/EsotericSoftware/kryo/pull/1505.
- [ ] `CollectionSerializer.read`: the branch for elements that are all null calls `popGenericType` inside the `try` and the `finally` pops again. Redundant, not a bug: the second pop finds the entry of a lower depth and does nothing. Open PR: https://github.com/EsotericSoftware/kryo/pull/1507.
- [ ] `Util.isAssignableTo(void.class, X)` throws a `NullPointerException` instead of "Read type is incompatible", because the primitive wrapper map has no entry for `void`. Replacing the map with `getWrapperClass` fixes it. Open PR: https://github.com/EsotericSoftware/kryo/pull/1506.
- [ ] `CalendarSerializer` creates the written `Calendar` class (`Calendar.Builder` for the buddhist and japanese calendars) and `TimeZoneSerializer` throws on write for an unknown ID instead of writing GMT. Branch `calendar-timezone`, undecided because the second is a behavior change.

**Format changes** (gated with `Format.KRYO5`, golden file lengths and a MIGRATION entry)

- [ ] `Arrays.asList`: a reference to the list from one of its elements resolves to the temporary `ArrayList`. Needs a copy of `CollectionSerializer.read` (~50 lines).
- [ ] `LocaleSerializer` drops the extensions of a `Locale` without a script, and writes the language tag form with the Kryo 5 format too, which Kryo 5 can't read (should write language, country and variant).
- [ ] `ZonedDateTime` loses the offset in a DST overlap. Write the offset and read with `ZonedDateTime.ofLocal` (~15 lines).
- [ ] The Kryo 5 format writes the registered type name (`java.util.TimeZone`, `java.nio.charset.Charset`, enums with bodies) where Kryo 5 wrote the implementation class. Both read both. Kept so far, documented in `Kryo5RoundTripTest.classNameDiffers`.

**Performance**

- [ ] `DefaultChunkedEncoding.endField` fast path when the length and the object count are below 128 (+2 to 4% for chunked encoding, ~6 lines). `ChunkedEncoding.get` looks the encoding up in the context, a Kryo field would be +1 to 2% but is an API change.
- [ ] Creating a `VarHandleField` takes 7.5x the memory and 4 to 15x the time of an Unsafe field per serializer. Cache the getter, setter and copier per `Field` in `SharedCaches` (~30 to 40 lines).
- [ ] Code generation: `new`-based instantiation with a constant constructor method handle (~5%), batching the sets of final fields when reflection is denied (~2x).
- [ ] Clearing the reference map between graphs (generation counter instead of clearing), parked local branches `reference-trimming` and `field-names-cache`.
- [ ] Shared `CachedFields` across Kryo instances, stage 2 of the shared metadata. The shared `Field` objects are the big win already.

**Cleanup**

- [ ] `ByteBufferOutput` and `ByteBufferInput`: the `(Buffer)` cast helpers at 22 call sites and the overrides that are identical to the superclass (~80 lines less).

**API and features**

- [ ] A code generation switch on Kryo, like `kryo.setReferences`, instead of a `FieldSerializerFactory` with a config just to turn it on. Decide before the release.

**Build, CI and release**

- [ ] The README links to a `kryo-5` branch that doesn't exist yet. Cut it from the last 5.x tag at the release.
- [ ] `MapSerializer.setWriteSameClassOnce` was removed on kryo-6 (https://github.com/EsotericSoftware/kryo/pull/1477) without a MIGRATION entry. It exists on master, so 5.8.0 may release it before Kryo 6 removes it.
- [ ] `benchmarks/lib` holds stale JMH 1.21 jars. Either delete it or keep the "Without Maven" instructions in the benchmarks README that use them. The `KryoBenchmarks` Javadoc run instructions are stale and the hg.openjdk link is dead.
- [ ] OSS-Fuzz builds master with `-Djavac.src.version=15`. It needs JDK 25 and a plain `mvn -pl main package` when kryo-6 becomes master, optionally a fuzzer for the chunked encoding of CompatibleFieldSerializer.
- [ ] `main-versioned` runs the whole suite a second time. Skip the tests there and smoke test the shaded jar instead.
- [ ] A CI run without Objenesis and ASM on the classpath (holder classes in the tests, surefire `classpathDependencyExcludes`).
- [ ] Android: the sequenced collection wrappers on Android 35 aren't covered by tests, desugared lambdas are serialized silently with FieldSerializer (README note?), optional Kryo 5 backport of the `ExternalizableSerializer` `ClassValue` fix.
- [ ] Bump the `kryo5` test dependency of `Kryo5RoundTripTest` after each 5.x release.

**Kryo 5 line (master)**

- [ ] The IO fixes https://github.com/EsotericSoftware/kryo/pull/1357, https://github.com/EsotericSoftware/kryo/pull/1365, https://github.com/EsotericSoftware/kryo/pull/1366, https://github.com/EsotericSoftware/kryo/pull/1367 and https://github.com/EsotericSoftware/kryo/pull/1370 exist only on kryo-6. Master's `Output` still overflows `capacity * 2` above 1 GiB.
- [ ] Ports of https://github.com/EsotericSoftware/kryo/pull/1473 (nested objects of the same generic class), https://github.com/EsotericSoftware/kryo/pull/1475 (references resolve to the returned object), https://github.com/EsotericSoftware/kryo/pull/1495 (instantiator fallback), https://github.com/EsotericSoftware/kryo/pull/1498 (field settings changed by unknown field data), https://github.com/EsotericSoftware/kryo/pull/1504 (negative collection and map sizes), https://github.com/EsotericSoftware/kryo/pull/1505 (`ByteBufferOutput.setBuffer` offset and count), https://github.com/EsotericSoftware/kryo/pull/1506 (`isAssignableTo` for `void.class`) and the zip, OSGi and Dependabot parts of https://github.com/EsotericSoftware/kryo/pull/1490. Kryo 5 has all these bugs.
- [ ] The chunked encoding of CompatibleFieldSerializer in Kryo 5 can't skip a removed field that contains nested chunked objects with a longer string (buffer underflow on 5.7.1, second half of `ChunkedEncodingTest.testLargeFields`).
