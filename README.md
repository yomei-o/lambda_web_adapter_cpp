# C++ Lambda Web Adapter Project

This repository provides a C++ implementation of a custom AWS Lambda runtime using the Web Adapter pattern. It allows you to run a C++ test server within the Lambda environment by bridging standard HTTP traffic to your application.

## Project Structure

The project consists of two primary components:
* **`lambda_server`**: A lightweight C++ test server that includes dynamic loading capabilities for MySQL.
* **`lambda-adapter`**: The adapter responsible for handling the AWS Lambda Runtime Interface and proxying requests to the test server.
* **`bootstrap`**: The mandatory entry point script for AWS Lambda custom runtimes.

## Prerequisites

To build this project, you need the following tools and libraries:
* **Compiler**: `g++` with C++20 support (`--std=c++2a`).
* **Libraries**: 
    * `pthread`: For multi-threading support.
    * `dl`: For dynamic library loading (used by the MySQL module).
    * `libmysqlclient.so`: Required for database connectivity.
* **Cross-Compilation**: If you are building on an ARM-based machine (e.g., Apple Silicon) but targeting an x86_64 Lambda environment, the script automatically attempts to use `x86_64-linux-gnu-gcc/g++`.

## How to Build

The provided `build_lambda_image.sh` script automates the compilation and packaging process.

1. **Grant execution permissions**:
   ```bash
   chmod +x build_lambda_image.sh

2. **Run the build script**:

   ```bash
   ./build_lambda_image.sh
   
### Build Process Details:

Architecture Detection: Automatically detects if the host is aarch64 and uses the x86_64-linux-gnu toolchain for cross-compilation.

Compilation: Compiles both lambda_server and lambda-adapter with necessary include paths (src/main, src/headeronly, src/mysql_8_4) and RPATH settings.

Packaging: Creates a clean image/ directory, gathers all binaries, the bootstrap script, and the libmysqlclient.so library, then compresses them into build_image.zip.

## Deployment Package Content
The resulting build_image.zip includes:

lambda_server: The core test server logic.

lambda-adapter: The bridge between Lambda and the server.

bootstrap: The execution entry point.

libmysqlclient.so: Shared library for MySQL operations.

images.jpg: Static asset for testing purposes.

## AWS Lambda Configuration
When deploying the generated zip file to AWS, use the following settings:

Runtime: provided.al2023 or provided.al2 (Custom Runtime).

Architecture: x86_64.

Handler: Any string (the bootstrap file handles the actual execution).

## Fixes (2026-12)

Found while using this adapter in [lambda_batch_base](https://github.com/yomei-o/lambda_batch_base):

* **Intermittent 502 "Bad Gateway (Local server unreachable)".** The adapter reused a keep-alive connection
  to the app. Lambda freezes the sandbox between invocations; meanwhile the app (uvicorn: 5 s) closes the idle
  connection, and the next request is sent into the closed socket. The adapter now opens a new connection per
  request (it is localhost, so this is cheap).
* A spoofed `x-amzn-request-context` header from the client was passed to the app. Such headers are now dropped
  and replaced by the real `requestContext` (the app can trust the source IP in it). `x-amzn-lambda-context` is added.
* Function URL / HTTP API (payload v2) `cookies` were dropped on the way in, and only the last `Set-Cookie`
  survived on the way out. Both directions now keep every cookie (v2 `cookies`, v1 `multiValueHeaders`).
* `"body": null` crashed the adapter, and a non-JSON event left Lambda waiting until timeout. A malformed event
  now fails only that invocation (`/error`).
* HEAD was sent as POST; any method is now forwarded as is. REST API (v1) `queryStringParameters` were ignored.
* Every response was base64-encoded, which cuts the 6 MB response limit to 4.5 MB. Text is now returned as is.
* The read timeout was fixed at 29 s. It now follows the remaining time of the invocation.
* Waits for the app to come up before taking the first event (`AWS_LWA_READINESS_CHECK_PATH`), and passes
  non-HTTP events (EventBridge, S3, AWS Batch ...) to `AWS_LWA_PASS_THROUGH_PATH` (default `/events`) as JSON.

Environment variables (same names as the official aws-lambda-web-adapter):

| name | default | |
|---|---|---|
| `AWS_LWA_PORT` / `APP_PORT` / `PORT` | 8080 | port of the app (`APP_PORT` is the old name) |
| `AWS_LWA_READINESS_CHECK_PATH` | `/` | GET until it answers (any status) |
| `AWS_LWA_READINESS_TIMEOUT_MS` | 10000 | |
| `AWS_LWA_PASS_THROUGH_PATH` | `/events` | where non-HTTP events are POSTed |

### Test

A fake Runtime API and an echo app on localhost, with the real adapter between them (no AWS needed):

```
python tests/test_adapter.py --adapter build/lambda-adapter.exe   # or ./lambda-adapter on Linux
```

All 11 cases pass with the fixed adapter; the previous one fails 8 of them.

## License
BSD license

