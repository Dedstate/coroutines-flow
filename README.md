# Kotlin Concurrency and Flow

Two Kotlin coursework exercises on concurrent indexing and a resumable file-import pipeline. The original implementation in `given/` is unchanged.

[Original coursework and detailed results (Russian)](README.ru.md) · [Assignment](ASSIGNMENT.md) · [Concurrency decision](docs/adr-001-concurrency.md)

## Build and run

Use JDK 25 and the Gradle wrapper:

```bash
./gradlew build
./gradlew :proof:raceProof -Pkfd.target=given
./gradlew :proof:raceProof -Pkfd.target=fixed
./gradlew :proof:test --tests lab.proof.ThroughputTest --rerun-tasks --info
```

On Windows, use `gradlew.bat` instead.

## Concurrent indexing

The starter indexer updates the total line count outside the monitor, allowing lost updates. The [fixed implementation](fixed/src/main/kotlin/lab/fixed/Indexer.kt) protects both counters and snapshot creation with the same monitor. File-extension calculation remains outside the critical section.

[RaceProofTest](proof/src/test/kotlin/lab/proof/RaceProofTest.kt) runs the scenario 100 times for each implementation and records the first observed counterexample. Expected violation counts (90–100 for the starter, zero for the fix) are acceptance criteria, not measured Lincheck results.

A preliminary local benchmark used 200,000 inputs, Kotlin 1.9.0, JDK 21, four visible CPUs, three warm-ups and five timed runs per configuration.

| Configuration | Median time |
| --- | ---: |
| Starter, 8 threads | 22.478 ms |
| Fixed, 8 threads | 20.562 ms |
| Fixed, 1 thread | 10.232 ms |

The starter disagreed with the sequential reference in all five timed runs. The fixed version matched the reference in a separate local check. The measurements do not establish a general speedup; contention and uncontrolled container load limit interpretation.

## Resumable import with Flow

[Import.kt](fixed/src/main/kotlin/lab/fixed/Import.kt) implements a cold paginated flow with filtering, limits, and progress snapshots in StateFlow. It supports cancellation, resuming from the failed page, and restarting with fresh state.

[ImportTest.kt](proof/src/test/kotlin/lab/proof/ImportTest.kt) covers the import behavior, including errors and cancellation. Ten scenarios passed when the test methods were invoked directly in the original local check, without the JUnit runner. The full JDK 25 Gradle/Lincheck run was not confirmed in that report.
