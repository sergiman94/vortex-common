# vortex-common

A shared Java utility library that provides common infrastructure components for the Vortex ecosystem. This library includes reusable modules for REST client communication, configuration management, concurrency primitives, event handling, performance profiling, iterator utilities, and more.

## Table of Contents

- [Project Description](#project-description)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [Project Structure](#project-structure)
- [Modules Overview](#modules-overview)
- [Usage](#usage)
- [License](#license)

## Project Description

`vortex-common` (artifact: `vortexdb-common`) is a foundational Java library designed to be consumed as a dependency by other projects in the Vortex database platform. It encapsulates cross-cutting concerns such as:

- **REST Client** -- A generic HTTP client abstraction built on Jersey for making REST API calls with support for GET, POST, PUT, and DELETE operations.
- **Configuration Management** -- A typed configuration system built on Apache Commons Configuration that supports property file loading, option validation, and type-safe access.
- **Concurrency Utilities** -- Thread-safe locking primitives including `AtomicLock`, `KeyLock`, `RowLock`, `LockGroup`, `LockManager`, `BarrierEvent`, and a `PausableScheduledThreadPool`.
- **Event System** -- A publish/subscribe `EventHub` for decoupled, asynchronous event notification with wildcard listener support.
- **Performance Profiling** -- A `PerfUtil` instrumentation framework with stopwatch-based profiling using Javassist bytecode manipulation.
- **Iterator Utilities** -- A rich set of composable iterators (`FilterIterator`, `MapperIterator`, `FlatMapperIterator`, `LimitIterator`, `BatchMapperIterator`, `ExtendableIterator`, etc.) for lazy, streaming-style data processing.
- **General Utilities** -- Helpers for collections, numerics, strings, dates, time, hashing, byte manipulation, long encoding, reflection, version parsing, unit conversion, and insertion-order data structures.
- **License Management** -- Classes for license creation, installation, verification, and machine information gathering.
- **Test Utilities** -- A `Whitebox` helper for reflective access in tests and an extended `Assert` class.

Current library version: **2.1.0**

## Tech Stack

| Component | Technology | Version |
|---|---|---|
| Language | Java | 8 |
| Build Tool | Apache Maven | 3.x |
| HTTP Client | Jersey (JAX-RS) | 2.25.1 |
| JSON Processing | Jackson | 2.12.1 |
| Configuration | Apache Commons Configuration | 1.10 |
| Logging | Log4j 2 / SLF4J | 2.17.0 |
| Bytecode Manipulation | Javassist | 3.28.0-GA |
| Utility Libraries | Google Guava, Commons IO, Commons Codec, Joda-Time | various |
| Testing | JUnit 4, Mockito | 4.12 / 4.1.0 |

## Prerequisites

- **Java 8** (JDK 1.8) or later
- **Apache Maven 3.x**

## Setup Instructions

### Clone the repository

```bash
git clone https://github.com/sergiman94/vortex-common.git
cd vortex-common
```

### Build the project

```bash
mvn clean install
```

This will compile the source, run tests, and install the artifact (`vortexdb-common-1.0.0.jar`) into your local Maven repository.

### Run tests

```bash
mvn test
```

### Use as a dependency

Add the following to your project's `pom.xml`:

```xml
<dependency>
  <groupId>com.github.sergiman94</groupId>
  <artifactId>vortexdb-common</artifactId>
  <version>1.0.0</version>
</dependency>
```

## Project Structure

```
vortex-common/
├── pom.xml                          # Maven build configuration
├── src/
│   ├── main/java/com/vortex/common/
│   │   ├── App.java                 # Application entry point
│   │   ├── concurrent/              # Concurrency primitives
│   │   │   ├── AtomicLock.java
│   │   │   ├── BarrierEvent.java
│   │   │   ├── KeyLock.java
│   │   │   ├── LockGroup.java
│   │   │   ├── LockManager.java
│   │   │   ├── PausableScheduledThreadPool.java
│   │   │   └── RowLock.java
│   │   ├── config/                  # Configuration management
│   │   │   ├── ConfigConvOption.java
│   │   │   ├── ConfigException.java
│   │   │   ├── ConfigListConvOption.java
│   │   │   ├── ConfigListOption.java
│   │   │   ├── ConfigOption.java
│   │   │   ├── OptionChecker.java
│   │   │   ├── OptionHolder.java
│   │   │   ├── OptionSpace.java
│   │   │   ├── TypedOption.java
│   │   │   ├── VortexConfig.java
│   │   │   └── VortexConfigRpc.java
│   │   ├── date/                    # Date formatting
│   │   │   └── SafeDateFormat.java
│   │   ├── event/                   # Event pub/sub system
│   │   │   ├── Event.java
│   │   │   ├── EventHub.java
│   │   │   └── EventListener.java
│   │   ├── func/                    # Functional interfaces
│   │   │   └── TriFunction.java
│   │   ├── iterator/                # Composable iterators
│   │   │   ├── BatchMapperIterator.java
│   │   │   ├── CIter.java
│   │   │   ├── ExtendableIterator.java
│   │   │   ├── FilterIterator.java
│   │   │   ├── FlatMapperFilterIterator.java
│   │   │   ├── FlatMapperIterator.java
│   │   │   ├── LimitIterator.java
│   │   │   ├── ListIterator.java
│   │   │   ├── MapperIterator.java
│   │   │   ├── Metadatable.java
│   │   │   └── WrappedIterator.java
│   │   ├── license/                 # License management
│   │   │   ├── LicenseCommonParam.java
│   │   │   ├── LicenseCreateParam.java
│   │   │   ├── LicenseExtraParam.java
│   │   │   ├── LicenseInstallParam.java
│   │   │   ├── LicenseManager.java
│   │   │   ├── LicenseManagerFactory.java
│   │   │   ├── LicenseParams.java
│   │   │   └── MachineInfo.java
│   │   ├── perf/                    # Performance profiling
│   │   │   ├── LightStopwatch.java
│   │   │   ├── NormalStopwatch.java
│   │   │   ├── PerfUtil.java
│   │   │   └── Stopwatch.java
│   │   ├── rest/                    # REST client abstraction
│   │   │   ├── AbstractRestClient.java
│   │   │   ├── ClientException.java
│   │   │   ├── RestClient.java
│   │   │   ├── RestResult.java
│   │   │   └── SerializeException.java
│   │   ├── testutil/                # Test helpers
│   │   │   ├── Assert.java
│   │   │   └── Whitebox.java
│   │   ├── util/                    # General utilities
│   │   │   ├── Bytes.java
│   │   │   ├── CheckSocket.java
│   │   │   ├── CollectionUtil.java
│   │   │   ├── DateUtil.java
│   │   │   ├── E.java
│   │   │   ├── ExecutorUtil.java
│   │   │   ├── HashUtil.java
│   │   │   ├── InsertionOrderUtil.java
│   │   │   ├── Log.java
│   │   │   ├── LongEncoding.java
│   │   │   ├── NumericUtil.java
│   │   │   ├── OrderLimitMap.java
│   │   │   ├── ReflectionUtil.java
│   │   │   ├── StringUtil.java
│   │   │   ├── TimeUtil.java
│   │   │   ├── UnitUtil.java
│   │   │   └── VersionUtil.java
│   │   └── version/                 # Library version info
│   │       └── CommonVersion.java
│   └── test/java/com/vortex/common/
│       └── AppTest.java             # Unit tests
└── target/                          # Build output (generated)
```

## Modules Overview

### `rest` -- REST Client

Provides `RestClient` interface and `AbstractRestClient` implementation for HTTP communication using Jersey. Supports custom headers, query parameters, and JSON serialization via Jackson.

### `config` -- Configuration

`VortexConfig` extends Apache Commons `PropertiesConfiguration` to add typed option support with validation. Options are registered through `OptionSpace` and accessed in a type-safe manner via `TypedOption`.

### `concurrent` -- Concurrency

A collection of lock and synchronization utilities:
- **LockManager / LockGroup** -- Singleton-based named lock group management.
- **KeyLock / RowLock** -- Fine-grained locking on arbitrary keys.
- **AtomicLock** -- Lightweight atomic compare-and-swap lock.
- **BarrierEvent** -- A resettable barrier for coordinating threads.
- **PausableScheduledThreadPool** -- A scheduled thread pool that can be paused and resumed.

### `event` -- Event System

`EventHub` implements an asynchronous publish/subscribe pattern. Listeners can subscribe to specific named events or use a wildcard (`*`) to receive all events. Notification is handled asynchronously via a shared thread pool.

### `perf` -- Performance Profiling

`PerfUtil` provides method-level performance instrumentation using Javassist bytecode injection. Supports both normal and lightweight stopwatches for tracking execution time with hierarchical call paths.

### `iterator` -- Iterator Utilities

Composable iterator wrappers for lazy data transformation and filtering:
- `FilterIterator` -- Filter elements by predicate
- `MapperIterator` -- Transform elements
- `FlatMapperIterator` -- One-to-many element transformation
- `LimitIterator` -- Limit the number of elements
- `BatchMapperIterator` -- Batch processing with mapping
- `ExtendableIterator` -- Dynamically concatenate iterators

### `util` -- General Utilities

Miscellaneous helper classes covering common operations: collection manipulation, numeric conversions, string processing, date/time formatting, hashing (MD5, SHA-256), byte array operations, long encoding/decoding, reflection, version comparison, unit conversion, and precondition checks (`E` class).
