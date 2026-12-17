# Fork notes

This is a fork of [konsoletyper/teavm-javac](https://github.com/konsoletyper/teavm-javac). It changes only the
integration layer: which TeaVM version the build uses and where it comes from. There are no changes to `javac`
or to the sources under `compiler`, `worker` and `ui`.

- Base commit of upstream `master`: `b89345a` ("Switch to stable TeaVM version").
- Branch `compat/main` = the base commit plus the commits listed below (linear history, author and committer `qcziii`).
- `master` of this fork is not updated.

## Changes (Apache License 2.0, section 4b)

| File | Change |
|---|---|
| `gradle/libs.versions.toml` | `teavm` version `0.17.0` -> `0.18.0-compat.1` (release of the [TeaVM fork](https://github.com/qcziii/teavm/releases/tag/v0.18.0-compat.1)) |
| `settings.gradle` | optional property `teavm.fork.repo`: a local Maven repository (unpacked `teavm-<version>-maven-repo.zip` from that release) serving the `org.teavm` group for plugins and dependencies |
| `FORK.md` | this file |

## Building

1. Download `teavm-0.18.0-compat.1-maven-repo.zip` and `SHA256SUMS` from the TeaVM fork release and check the
   SHA-256 of the archive (`f1a3234f72ef00bc04eca5eaab1b01cd922f0b98d403cab473cb8c15e8036be7`).
2. Unpack it into a directory, for example `/work/mavenrepo`.
3. `./gradlew --no-daemon -Pteavm.fork.repo=/work/mavenrepo :compiler:build` (Java 25; `:compiler:createDist`
   makes `compiler/build/distributions/dist.zip`).

The build downloads the OpenJDK sources (`jdk25u`, the commit in `gradle.properties`) and compiles the Java
compiler from them. They are used only inside the build and are not part of this repository.

## Licensing and releases

- This fork keeps the licensing statement of upstream (Apache License 2.0 for the project, GPLv2 with the
  Classpath Exception for the OpenJDK components). Upstream has no `LICENSE` file at the moment; a request to add
  one will be requested.
- No release and no binaries are published from this fork until that is clarified. When binaries are published,
  the same release will carry the exact corresponding OpenJDK sources (the commit used by the build), the sources
  of this fork, the build script and the license texts, to meet the GPLv2 obligations.
- This fork is not used to send contributions to the upstream repositories.
