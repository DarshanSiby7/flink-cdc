<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

<!-- Copy of CUSTOM.md from the root of the fork, shipped in the jar so the
     provenance of a *-CUSTOM* build is discoverable by unpacking it. -->

# Why this is a custom build of Flink CDC

This branch is a **fork of Apache Flink CDC maintained by Autodesk CDH**. It exists only to carry
patches that are not yet available upstream. Everything else is stock Apache Flink CDC.

If you arrived here from a `*-CUSTOM*` version string, or from `META-INF/CDH-CUSTOM.md` inside a
jar, this file explains what that build is and why it is not vanilla Apache.

| | |
|---|---|
| **Branch** | `release-3.6-custom-1` |
| **Upstream base** | `apache/flink-cdc` `release-3.6` |
| **Target runtime** | Flink 2.2 / Java 17 |
| **Fork owner** | John Watson |
| **CDH integration owner** | Darshan Siby |

**Scope of the customisation: 2 patches, 67 lines, 3 main-source files.** Both are MySQL CDC and
both are SSL-related. If you are debugging something outside MySQL CDC SSL handling, this fork is
almost certainly not the cause and you should treat the code as stock Apache 3.6.0.

---

## What this build adds over Apache 3.6.0

### 1. Honour a configured TLS protocol for the binlog connection

Adds a `binlog.ssl.protocol` setting.

Upstream always uses the TLS version auto-detected from the MySQL server, with no way to pin it.
CDH needs to pin TLS 1.2, because the auto-negotiated protocol causes the Debezium binlog
connection to drop after sustained high-volume reads.

Touches `MySqlStreamingChangeEventSource.java` in `flink-connector-mysql-cdc` and
`flink-connector-oceanbase-cdc`.

*Upstream status:* proposed as [apache/flink-cdc#4225](https://github.com/apache/flink-cdc/pull/4225)
(FLINK-38934) in January 2026, closed unmerged by the stale bot in July 2026 after four months
without review. No maintainer objection was ever raised. **If it is merged upstream, drop this
patch from the fork.**

### 2. Apply the configured SSL mode when resuming from a timestamp

Adds `sslModeFor(...)` and a `setSSLMode(...)` call in `DebeziumUtils`.

When resolving a timestamp to a binlog offset, upstream opens its own `BinaryLogClient` that
ignores the connector's configured SSL mode. Against an SSL-enforcing MySQL server that connection
fails, so starting a job from a timestamp does not work at all.

*Upstream status:* not submitted upstream.

---

## What changed between `release-3.5-custom-3` and this branch

The previous fork carried **four** patches. Two landed in Apache 3.6.0, so they were dropped rather
than re-applied — the upstream implementations were verified byte-identical to the fork's.

| Patch | 3.5-custom-3 | 3.6-custom-1 |
|---|---|---|
| Heartbeat events | carried | **from upstream** — `MySqlSourceConfigFactory.includeHeartbeatEvents(boolean)` |
| Transaction boundary metadata | carried | **from upstream** — `MySqlSourceConfigFactory.includeTransactionMetadataEvents(boolean)`, `RecordUtils.isTransactionMetadataEvent(SourceRecord)` |
| TLS protocol override | carried | still carried |
| SSL mode on timestamp resume | carried | still carried |

**Do not re-apply the first two.** They are present from upstream; re-adding them would duplicate
upstream code.

Moving to 3.6 also picked up an upstream fix the 3.5 fork lacked: `currentBinlogOffset` now calls
`jdbc.getShowBinaryLogStatement()` instead of a hardcoded `SHOW MASTER STATUS`, which MySQL 8.4
removed.

---

## Version history

| Version | Base | Patches carried |
|---|---|---|
| `3.5.0-CUSTOM` (Nov 2025) | `release-3.5` | heartbeat, txn metadata, SSL mode on timestamp resume |
| `3.5.0-CUSTOM3` (Jan 2026) | `release-3.5` | the above, plus the TLS protocol override |
| `3.6.0-2.2-CUSTOM1` (Aug 2026) | `release-3.6` | TLS protocol override, SSL mode on timestamp resume |

The `CUSTOM<n>` suffix has never been sequential — no `CUSTOM1` or `CUSTOM2` was published on the
3.5 line. It is supplied at build time via the Maven `revision` property and is not committed
anywhere in the tree.

---

## Rebasing onto a newer Flink CDC release

1. Branch from the new upstream release branch: `git checkout -b release-<v>-custom-1 upstream/release-<v>`.
2. For each patch above, check whether it has landed upstream. Search for the **API names**, not the
   commit — an upstream implementation may differ in form while being functionally equivalent.
3. Cherry-pick only what is still missing.
4. Update this file: move anything newly upstreamed into the section above, add a version-history
   row, and correct the branch in the table at the top.

Two build notes that are easy to get wrong:

- Build with **`-Pflink2` alone** for the Flink 2.x line. Do not override `flink.version` globally:
  each module sets it inside its own `flink2` profile, while `flink-cdc-flink1-compat` deliberately
  pins Flink 1.x, so a global override breaks the reactor.
- Build and publish with **`-am`**. The connector has compile-scope dependencies on siblings at the
  same `CUSTOM` version, plus a `CUSTOM`-versioned parent chain. Publishing the connector jars alone
  produces an artifact whose dependencies cannot be resolved.

Keep this branch as close to upstream as possible. Every patch carried here is a maintenance cost
paid again at every future Flink upgrade.

---

CDH engineers: build, publish and consumption details are in the CDH internal documentation, not
here.
