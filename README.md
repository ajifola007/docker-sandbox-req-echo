\# req-echo: Docker Sandbox Kit



A custom Docker Sandbox mixin that allows an agent to send HTTP requests to `httpbin.org` and inspect what the server receives.



\## Project Overview



`req-echo` is a Docker Sandbox mixin built to demonstrate how custom sandbox kits can extend a workload with additional functionality, network permissions, and agent context.



The script sends HTTP requests to:



`https://httpbin.org/anything/<path>`



It uses `curl` to send requests and supports additional curl options.



\## Features



\- Sends HTTP GET and POST requests.

\- Supports additional curl options, headers, and request bodies.

\- Restricts network access to `httpbin.org`.

\- Provides agent context through a Markdown file.

\- Uses Docker Sandbox Kit descriptor version 3.

\- Demonstrates workload and mixin composition.



\## Project Structure



```text

docker-sandbox-lab/

│

├── README.md

│

└── req-echo/

&#x20;   ├── req-echo.yaml

&#x20;   └── req-echo-context.md

```



\## Technologies Used



\- Docker Desktop

\- Docker Buildx

\- Docker Sandboxes (`sbx` CLI)

\- YAML

\- Shell scripting

\- HTTP and curl



\## How It Works



The project uses a mixin kit to add three things to a sandbox:



1\. An executable script called `req-echo`.

2\. A network policy that allows connections to `httpbin.org`.

3\. Agent context explaining how and when to use the command.



The kit starts from `FROM scratch` and installs the executable into `/usr/local/bin/req-echo`.



\## Building the Kit



From the project directory, run:



```bash

docker buildx build -f req-echo/req-echo.yaml -t req-echo:dev req-echo/

```



\## Running the Sandbox



Run the mixin with a shell workload:



```bash

sbx run sbx/shell:latest --name req-echo-test --kit ./req-echo

```



\## Usage Examples



\### GET Request



```bash

req-echo test

```



\### POST Request



```bash

req-echo test -X POST \\

\-H "Content-Type: application/json" \\

\-d '{"message":"Hello Docker Sandbox"}'

```



\## Network Security



The kit explicitly allows network access to:



```text

httpbin.org

```



Other destinations are not automatically permitted under a default-deny network policy.



This demonstrates how Docker Sandbox kits can grant specific network permissions instead of unrestricted network access.



\*\*Security note:\*\* `httpbin.org` is a public service. Never send real passwords, API keys, authentication tokens, or customer information.



\## What I Learned



Through this project, I practised:



\- Understanding the difference between workload and mixin kits.

\- Creating a Docker Sandbox Kit descriptor.

\- Writing a shell script and embedding it in a Dockerfile.

\- Configuring network permissions.

\- Adding agent context.

\- Building and validating a custom kit.

\- Identifying and correcting a descriptor validation error.

\- Running and testing a sandbox.

\- Inspecting staged kit files.

\- Comparing a plain workload with a workload that uses a mixin.



\## Project Status



Completed as a practical Docker Sandbox learning project.s

