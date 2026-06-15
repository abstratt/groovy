# Migration Notes

Confirmed false positives from the Category-C scan. Every real Cat-C site
(`jvmArgs`, `arguments`, `compilerArgs` on Gradle compile/fork/Antlr types) has
already been rewritten to `.add(...)` / `.addAll(...)`. The entries below were
flagged by the scanner only because DSL files carry no typed imports, so the
scanner mapped the bare property name `excludes` to `JacocoTaskExtension.excludes`.
At each of these sites the receiver is **not** that Gradle type.

## False positives — receiver is the third-party Apache RAT task

The `rat` task is contributed by `org.nosphere.apache:creadur-rat-gradle:0.8.1`
(declared in `build-logic/build.gradle`). Its `excludes` lives on
`org.nosphere.apache.rat.RatTask`, a non-`org.gradle` type, so it is outside the
scope of this migration (third-party plugin types are handled, if needed, by the
build-validation tasks). It is unrelated to `JacocoTaskExtension.excludes`.

### `subprojects/groovy-groovydoc/build.gradle`
- line 67 [Cat-C]: `excludes` — RatTask.excludes (stylesheet.css exclusion) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property
- line 68 [Cat-C]: `excludes` — RatTask.excludes (prism js/css exclusions) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property

### `subprojects/groovy-groovysh/build.gradle`
- line 68 [Cat-C]: `excludes` — RatTask.excludes (jline/GroovyEngine.java) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property
- line 69 [Cat-C]: `excludes` — RatTask.excludes (jline/ObjectInspector.groovy) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property
- line 70 [Cat-C]: `excludes` — RatTask.excludes (jline/Utils.groovy) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property
- line 71 [Cat-C]: `excludes` — RatTask.excludes (jline/JrtJavaBasePackages.java) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property
- line 72 [Cat-C]: `excludes` — RatTask.excludes (jline/PackageHelper.java) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property

### `subprojects/groovy-json/build.gradle`
- line 49 [Cat-C]: `excludes` — RatTask.excludes (groovy9802.json test resource) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property

### `subprojects/groovy-swing/build.gradle`
- line 41 [Cat-C]: `excludes` — RatTask.excludes (generated swing-builder adoc) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property

### `subprojects/groovy-templates/build.gradle`
- line 39 [Cat-C]: `excludes` — RatTask.excludes (template test resources) in `tasks.named('rat')`, third-party creadur-rat plugin, not a Gradle property

## False positive — receiver is a local Groovy list variable

### `build-logic/src/main/groovy/org.apache.groovy-tested.gradle`
- line 269 [Cat-C]: `excludes` — local `def excludes = []` declared inside the `buildExcludeFilter` closure, a plain `java.util.ArrayList`, not `JacocoTaskExtension.excludes`
