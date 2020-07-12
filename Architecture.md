- The core of the app (domain logic / networking / database) was ported to [Rust](https://www.rust-lang.org/), in order to be able to share it with the iOS app. This language offers the same performance of C, while being much more safe and ergonomic. The repository can be found [here](https://github.com/Co-Epi/app-backend-rust)
- This app doesn't _directly_ depend on the Rust core though: There's a [core Android library](https://github.com/Co-Epi/app-backend-rust/tree/master/android/core) (that also lives in the Rust repo), that contains the Kotlin representation of the domain and does the [JNI](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/) "heavy lifting", in order to provide a safe interface to this app. This way, this app is very simple to use: "core" is managed as a regular [external dependency](https://github.com/Co-Epi/app-android/blob/develop/app/build.gradle#L147) and developers don't have to touch anything Rust related (unless they want to).

Other than that, this app uses a conventional "state of the art" Android tech stack:

- Single activity app (fragments based).
- [RxJava 2](https://github.com/ReactiveX/RxJava)
- [MVVM](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel)
- [Koin](https://insert-koin.io/)
- [LiveData](https://developer.android.com/topic/libraries/architecture/livedata) in the outer seams (`ViewModel` -> `Fragment`) to add lifecycle handling.
- One way data binding (`ViewModel` -> UI)
- [Navigation component](https://developer.android.com/guide/navigation/navigation-getting-started)
- Initially [Room](https://developer.android.com/topic/libraries/architecture/room). It was replaced with [Realm](https://realm.io/docs/java/latest/), due to performance requirements for the TCN matching, but these are outdated now. The database is now expected to be migrated to the [Rust library](https://github.com/Co-Epi/app-backend-rust), which uses Sqlite.
- Occasionally coroutines, e.g. it was easier to parallelize the matching with them than with RxJava. This was moved now to the Rust library, though.
- There are currently no tests, because they were moved to the [Rust library](https://github.com/Co-Epi/app-backend-rust) / the [Android core app](https://github.com/Co-Epi/app-backend-rust/tree/master/android/core). This may change, though the idea is to prioritize testing the domain logic and services, which are in core.
- The bluetooth part of the contact tracing protocol, resides in the [Android TCN library](https://github.com/TCNCoalition/tcn-client-android)
- The cryptography part of the contact tracing protocol, while also provided by the [Android TCN library](https://github.com/TCNCoalition/tcn-client-android), resides in the [Rust reference implementation](https://github.com/TCNCoalition/TCN). This is part (albeit a small one) of the reason we decided to write core in Rust. Note that technically it's also possible to implement the bluetooth in Rust but this has not been explored so far.
