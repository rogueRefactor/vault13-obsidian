 An environment variable is a **key-value pair available to a process from its operating-system environment**.

Example:

```bash
JWT_SECRET="my-secret-key"
```

Your Spring Boot app can read it as:

```properties
jwt.secret=${JWT_SECRET}
```

## Do you add it to `.zshrc`?

For local development, you can:

```bash
export JWT_SECRET="my-secret-key"
```

in:

```bash
~/.zshrc
```

Then reload:

```bash
source ~/.zshrc
```

But this only affects apps started from that shell.

## Better local options

### Temporary for one command

```bash
JWT_SECRET="my-secret-key" ./mvnw spring-boot:run
```

### Export for current terminal session

```bash
export JWT_SECRET="my-secret-key"
./mvnw spring-boot:run
```

### In IntelliJ / VS Code run config

Set environment variables in the run configuration.

## Production mental model

In production, you usually do **not** put secrets in shell config.

You set them through:

```text
Docker environment variables
Kubernetes Secrets
CI/CD secret variables
Cloud secret manager
systemd service Environment=
```

## Example Spring Boot usage

`application.properties`:

```properties
jwt.secret=${JWT_SECRET}
```

Java:

```java
@Value("${jwt.secret}")
private String jwtSecret;
```

Flow:

```text
OS environment
    JWT_SECRET=my-secret-key
        ↓
Spring Boot property
    jwt.secret=${JWT_SECRET}
        ↓
Java field
    jwtSecret
```

So yes, it is basically a key-value pair supplied to the running application process.