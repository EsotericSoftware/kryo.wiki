### Compatibility

Kryo 6 should be serialization compatible with Kryo 5.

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

### Disable unsafe by default

Unsafe should be disabled by default and users should opt-in to use it.

### Migrate away from terminally deprecated Unsafe methods

See https://github.com/EsotericSoftware/kryo/issues/1246

### ✅ Provide built-in serializers for unmodifiable and synchronized collections

See https://github.com/EsotericSoftware/kryo/pull/1154

### Cleanup

- [x] Delete `CuckooObjectMap` (https://github.com/EsotericSoftware/kryo/pull/1319)

### Misc

- [x] `setFieldsAsAccessible(false)` serializes no fields, because `CachedFields` checks `Field.isAccessible()`. It should serialize public fields of public classes. Changes the serialized format for users of this setting. (https://github.com/EsotericSoftware/kryo/pull/1330)
- [x] `@Bind` always sets `canBeNull`, so it overrides `@NotNull` on the same field. Changes the serialized format of fields with both annotations. (https://github.com/EsotericSoftware/kryo/pull/1331)
- [x] Allow `null` in `JdkImmutableListSerializer` (https://github.com/EsotericSoftware/kryo/issues/1239). Opt-in in Kryo 5.7.1 (https://github.com/EsotericSoftware/kryo/pull/1332), default in Kryo 6 (https://github.com/EsotericSoftware/kryo/pull/1333)