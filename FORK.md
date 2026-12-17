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
| `gradle/libs.versions.toml` | `teavm` version `0.17.0` -> `0.18.0-compat.2` (release of the [TeaVM fork](https://github.com/qcziii/teavm/releases/tag/v0.18.0-compat.2)) |
| `settings.gradle` | optional property `teavm.fork.repo`: a local Maven repository (unpacked `teavm-<version>-maven-repo.zip` from that release) that serves the `org.teavm` group exclusively (`exclusiveContent`) for plugins and dependencies |
| `FORK.md` | this file |

## Versions

| Component | Version |
|---|---|
| TeaVM (fork release) | `0.18.0-compat.2`, archive SHA-256 `8573452e3481ee6202214fda0b499736df73e51aee65b6cd72cfcbea86fe6ab4` |
| OpenJDK sources used to build `javac` | `openjdk/jdk25u` commit `6c48f4ed707bf0b15f9b6098de30db8aae6fa40f` (`jdk.revision` in `gradle.properties`) |
| Build JDK | Eclipse Temurin 25 (see `Dockerfile.build` and `build-javac-package.sh` in the release) |

## Building

1. Download `teavm-0.18.0-compat.2-maven-repo.zip` and `SHA256SUMS` from the TeaVM fork release and check the
   SHA-256 of the archive (`8573452e3481ee6202214fda0b499736df73e51aee65b6cd72cfcbea86fe6ab4`).
2. Unpack it into a directory, for example `/work/mavenrepo`.
3. `./gradlew --no-daemon -Pteavm.fork.repo=/work/mavenrepo :compiler:build` (Java 25; `:compiler:createDist`
   makes `compiler/build/distributions/dist.zip`).

The build downloads the OpenJDK sources (`jdk25u`, the commit in `gradle.properties`) and compiles the Java
compiler from them. They are used only inside the build and are not part of this repository. The release carries
the exact source archive of that commit.

## Licensing

- The project is declared as licensed under the Apache License 2.0 in `README.md` and in the file headers
  (full text in the release as `LICENSE-Apache-2.0`).
- The Java compiler (`javac`) built from OpenJDK sources is licensed under the GNU General Public License,
  version 2, with the Classpath Exception (texts in the release: `LICENSE-GPLv2`, `ASSEMBLY_EXCEPTION`).
- TeaVM is licensed under the Apache License 2.0 (`NOTICE` of the TeaVM release).

## Releases

A release of this fork contains the browser package (`dist.zip`), and, to meet the GPLv2 obligations for the
`javac` binaries, in the same release: the exact corresponding OpenJDK sources (`jdk25u` commit above), the sources
of this fork (`git archive` of the tagged commit), the build script and Dockerfile, the license texts and
`SHA256SUMS`.

This fork is not used to send contributions to the upstream repositories.
