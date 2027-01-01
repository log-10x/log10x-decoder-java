# Log10x Decoder for Java

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Maven Central](https://img.shields.io/maven-central/v/com.log10x/log10x-decoder-core.svg)](https://central.sonatype.com/artifact/com.log10x/log10x-decoder-core)

Java library and command-line tool that decode [Log10x compact log events](https://doc.log10x.com/run/transform/#compact) back to their original text.

## Modules

| Module | Description |
|--------|-------------|
| `log10x-decoder-core` | Library for Java applications |
| `log10x-decoder-cli` | Command-line tool for log files and stdin |

## Installation

### Maven

```xml
<dependency>
    <groupId>com.log10x</groupId>
    <artifactId>log10x-decoder-core</artifactId>
    <version>1.0.1</version>
</dependency>
```

### Gradle

```groovy
implementation 'com.log10x:log10x-decoder-core:1.0.1'
```

## Usage

### Library

```java
import com.log10x.decode.SingleEventDecoder;
import com.log10x.decode.lexer.TokenizeContext;

String decoded = SingleEventDecoder.decode(
    TokenizeContext.DEFAULT,
    templateHash,
    encodedEvent,
    templatePattern
);
```

`TokenizeContext.DEFAULT` reads values separated by spaces. Pass the event without its template hash.

### CLI

Download the jar from Maven Central, then run it:

```bash
curl -O https://repo1.maven.org/maven2/com/log10x/log10x-decoder-cli/1.0.1/log10x-decoder-cli-1.0.1-all.jar

# Decode a file
java -jar log10x-decoder-cli-1.0.1-all.jar -t templates.json -f encoded.log -o decoded.log

# Decode from stdin
cat encoded.log | java -jar log10x-decoder-cli-1.0.1-all.jar -t templates.json
```

For lines written as `~hash,value,value`, add `-p '~' -d comma`.

## Building from Source

### Prerequisites

- Java 8+ (JDK)
- Gradle 7+

### Build

```bash
./gradlew -Pbuild_type=debug build
```

### Build fat JAR (CLI)

```bash
./gradlew -Pbuild_type=debug :log10x-decoder-cli:shadowJar
```

### Build native image (requires GraalVM)

```bash
./gradlew -Pbuild_type=debug :log10x-decoder-cli:nativeImage
```

## Documentation

- [Encoding and decoding](https://doc.log10x.com/run/transform/#compact)
- [Log10x documentation](https://doc.log10x.com)
- JavaScript: [log10x-decoder-js](https://github.com/log-10x/log10x-decoder-js)

## License

This repository is licensed under the [MIT License](LICENSE).

The Log10x engine is free on up to 10 nodes with no licence token, and priced per node above that. [Pricing](https://www.log10x.com/pricing)

## Contributing

Open a pull request against this repository.

## Support

- Open an issue on [GitHub](https://github.com/log-10x/log10x-decoder-java/issues)
- Contact the Log10x team at [support@log10x.com](mailto:support@log10x.com)
