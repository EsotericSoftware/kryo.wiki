### Compatibility

Kryo 6 should be serialization compatible with Kryo 5.

Kryo 6 reads data written by Kryo 5 with `Kryo5Compatibility.configure(kryo)`, which restores the Kryo 5 format where the default format changed. See [MIGRATION.md](https://github.com/EsotericSoftware/kryo/blob/kryo-6/MIGRATION.md).

### ✅ JDK 17 Baseline

We should move to JDK17 to be able to integrate records into `FieldSerializer`.

See https://github.com/EsotericSoftware/kryo/commit/20cc80579062e3f6dfe1e9e16eb7851a325e50b5

Done on the `kryo-6` branch, see https://github.com/EsotericSoftware/kryo/pull/1313, https://github.com/EsotericSoftware/kryo/pull/1314 and https://github.com/EsotericSoftware/kryo/pull/1315

### ✅ FieldSerializer for records

We should move record serialization from `RecordSerializer` into `FieldSerializer`.

See https://github.com/EsotericSoftware/kryo/pull/931

### ✅ Enable additional JDK serializers

We should enable all additional safe serializers.

See https://github.com/EsotericSoftware/kryo/pull/1318

### ~~Disable advanced generics optimization~~

~~We should switch to a less aggressive version of generics optimization by default.~~

Superseded by "Fix generics" below: the bugs that motivated a less aggressive generics strategy are caused by how type variables are resolved, not by the optimization itself. https://github.com/EsotericSoftware/kryo/pull/879 was closed.

### ✅ Fix generics

`DefaultGenerics` assigned the type arguments of the declared type (eg the type of a field) by position to the type parameters of the class of the value. This is only correct if both have the same type parameters in the same order, and otherwise fails with a `ClassCastException`. The guard in `pushTypeVariables` only hid the cases where the number of type arguments differed. Map the type arguments through the super classes and interfaces of the class instead, and remove the guard.

See https://github.com/EsotericSoftware/kryo/pull/1329

### ✅ Disable unsafe by default

Unsafe should be disabled by default and users should opt-in to use it.

Done: FieldSerializer uses Unsafe only where Java doesn't warn about it (before Java 24 or with `--sun-misc-unsafe-memory-access=allow`), reflection on Android, and VarHandles otherwise. `FieldSerializerConfig.setFieldAccess` or the system property `kryo.fieldAccess` selects it explicitly. See https://github.com/EsotericSoftware/kryo/pull/1339 and https://github.com/EsotericSoftware/kryo/pull/1397

VarHandle field access uses a hidden class per field, so the VarHandle is a constant for the JIT compiler. On an object graph of 78 classes this is 10% slower than Unsafe, and faster than Kryo 5 with Unsafe. See https://github.com/EsotericSoftware/kryo/pull/1393

### ✅ Migrate away from terminally deprecated Unsafe methods

See https://github.com/EsotericSoftware/kryo/issues/1246

Done for the default configuration: no Unsafe warnings on any Java version. The serializers for unmodifiable and synchronized collections use method handles if `java.util` is open to Kryo (https://github.com/EsotericSoftware/kryo/pull/1341). Final fields are set with reflection, which Java 26+ warns about; Kryo explains how to allow it (https://github.com/EsotericSoftware/kryo/pull/1340). ClosureSerializer no longer reads JDK internals, so it needs no `--add-opens` (https://github.com/EsotericSoftware/kryo/pull/1422). Unsafe buffers and the `UNSAFE` field access remain as opt-ins.

### ✅ Support GraalVM native image

Kryo should work in GraalVM native images without metadata for Kryo itself. Users only register their own serialized classes, eg with the tracing agent.

- [x] Don't use ReflectASM in native images (https://github.com/EsotericSoftware/kryo/pull/1337)
- [x] Create the default serializers without reflection (https://github.com/EsotericSoftware/kryo/pull/1342)
- [x] Remove the obsolete checks for classes that are always available on Java 17 (https://github.com/EsotericSoftware/kryo/pull/1342)
- [x] Document native image usage in the README (https://github.com/EsotericSoftware/kryo/pull/1342)
- [x] Build and run a native image reproducer in CI (https://github.com/EsotericSoftware/kryo/pull/1342)

See https://github.com/EsotericSoftware/kryo/issues/936

### ✅ Support Android

Kryo 6 supports Android from API level 26 (Android 8.0), see the README section "Android". APIs that are only available on newer Android versions are guarded (https://github.com/EsotericSoftware/kryo/pull/1338), and fields are accessed with reflection on Android (https://github.com/EsotericSoftware/kryo/pull/1339). Verified once on an Android 16 emulator, there is no Android CI yet.

### ✅ Provide built-in serializers for unmodifiable and synchronized collections

See https://github.com/EsotericSoftware/kryo/pull/1154

### ✅ Chunked encoding that doesn't lose data in skipped fields

With chunked encoding, skipping a field lost the class names, field names and references first written in it, so the rest of the data could not be read. Fields are now written with their length, and the class names and field names first written in an object before it. The new format is also smaller and faster.

See https://github.com/EsotericSoftware/kryo/issues/1247 and https://github.com/EsotericSoftware/kryo/pull/1382

### ✅ Performance

- [x] Strings are written without references by default (https://github.com/EsotericSoftware/kryo/pull/1387)
- [x] CompatibleFieldSerializer writes its field names as cached bytes and compares them when reading (https://github.com/EsotericSoftware/kryo/pull/1384)
- [x] Hidden classes for VarHandle field access (https://github.com/EsotericSoftware/kryo/pull/1393)
- [x] All field access types write the same data for String fields (https://github.com/EsotericSoftware/kryo/pull/1396)
- [x] MapSerializer writes keys and values without a null marker if the map contains no null key or value (https://github.com/EsotericSoftware/kryo/pull/1399)
- [x] `ObjectGraphBenchmark` for an object graph of many classes (https://github.com/EsotericSoftware/kryo/pull/1398). Preliminary results: https://github.com/EsotericSoftware/kryo/pull/1321#issuecomment-5997083547
- [x] The `Field` objects and generic types of the fields of a class are shared by all Kryo instances, which takes 43% less memory per Kryo instance for an application with many classes and pooled instances (https://github.com/EsotericSoftware/kryo/pull/1402, https://github.com/EsotericSoftware/kryo/pull/1403)
- [x] Benchmark charts are generated by a Python script and live in the repository, all in the same units (https://github.com/EsotericSoftware/kryo/pull/1400, https://github.com/EsotericSoftware/kryo/pull/1401, https://github.com/EsotericSoftware/kryo/issues/708)
- [x] Opt-in code generation: on Java 24+, FieldSerializer and its subclasses generate a hidden class per serialized class that writes and reads the fields with straight-line code, 45% to 120% faster than the loop over the cached fields and the same bytes (https://github.com/EsotericSoftware/kryo/pull/1412). Kryo 5 vs 6 with and without code generation: https://github.com/EsotericSoftware/kryo/blob/kryo-6/benchmarks/charts/kryo5-vs-kryo6.svg

### ✅ No required dependencies

- [x] ReflectASM removed, field access uses Unsafe, VarHandles or reflection (https://github.com/EsotericSoftware/kryo/pull/1418)
- [x] MinLog replaced by Kryo's own `Log` class with the same API (https://github.com/EsotericSoftware/kryo/pull/1419)
- [x] Objenesis is optional: objects are created with the JDK's serialization constructors or Unsafe, Objenesis is only needed on Android and other JVMs without them (https://github.com/EsotericSoftware/kryo/pull/1421)

### ✅ Final fields if Java denies setting them with reflection

Java will deny setting final fields with reflection by default (JEP 500). Set the final fields of serializable classes with the method handles that Java provides for deserialization.

Done: if setting final fields with reflection is denied, FieldSerializer sets the final fields of serializable classes with these method handles on Java 24+ (https://github.com/EsotericSoftware/kryo/pull/1383).

### Misc

- [x] Delete `CuckooObjectMap` (https://github.com/EsotericSoftware/kryo/pull/1319)
- [x] `setFieldsAsAccessible(false)` serializes no fields, because `CachedFields` checks `Field.isAccessible()`. It should serialize public fields of public classes. Changes the serialized format for users of this setting. (https://github.com/EsotericSoftware/kryo/pull/1330)
- [x] `@Bind` always sets `canBeNull`, so it overrides `@NotNull` on the same field. Changes the serialized format of fields with both annotations. (https://github.com/EsotericSoftware/kryo/pull/1331)
- [x] Allow `null` in `JdkImmutableListSerializer` (https://github.com/EsotericSoftware/kryo/issues/1239). Opt-in in Kryo 5.7.1 (https://github.com/EsotericSoftware/kryo/pull/1332), default in Kryo 6 (https://github.com/EsotericSoftware/kryo/pull/1333)
- [x] Fields can be removed in `FieldSerializer.initializeCachedFields`, also with CompatibleFieldSerializer, TaggedFieldSerializer and VersionFieldSerializer (https://github.com/EsotericSoftware/kryo/pull/1395)
- [x] Test reflection field access and VarHandles without hidden classes in CI (https://github.com/EsotericSoftware/kryo/pull/1397)
- [x] The synthetic fields of anonymous, local and non-static member classes are serialized by default: the outer instance and captured variables (https://github.com/EsotericSoftware/kryo/pull/1407). Kryo 5 needed `setIgnoreSyntheticFields(false)` for these classes (https://github.com/EsotericSoftware/kryo/issues/320).
- [x] `setOptimizeGenerics` of CompatibleFieldSerializerConfig and TaggedFieldSerializerConfig is deprecated, it saves almost nothing and is only needed to read Kryo 5 data (https://github.com/EsotericSoftware/kryo/pull/1406)
