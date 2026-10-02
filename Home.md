# pythonbots-core

**pythonbots-core** is the shared core library behind the Discord bots built by PythonBots for
clients. Every delivered bot is made of two parts: this core, which is the same for everyone and is
licensed for use, and the client's own code, which belongs to the client without restrictions.

This wiki is for two readers:

- **anyone who wants to understand what the library is and why it exists** — start with
  [[Why pythonbots-core]];
- **the developer who maintains or extends a delivered bot** — start with
  [[Delivered project layout]], then [[Writing a handler]].

## Pages

- [[Why pythonbots-core]] — purpose, design choices, and what the licence means in practice
- [[Delivered project layout]] — what you receive, which parts are yours, which part is the core
- [[Writing a handler]] — how to add a command to your bot
- [[Strings and languages]] — every user-facing sentence lives in a file you edit
- [[Configuration and deployment]] — environment, order file, Docker Compose, Developer Portal
- [[Public documents]] — the privacy notice and the terms of service your bot publishes
- [[Updating the core]] — how a new release of the core reaches your bot
- [[Current limitations]] — what version 0.1.x does not do yet
- [[Support]] — how to ask for help, and what to include

## Status

Version **0.1.x**, published on [PyPI](https://pypi.org/project/pythonbots-core/). The source of
each release is on [GitHub](https://github.com/lucasacchiricciardi/pythonbots-core); development
happens elsewhere and each release is exported here.

**Source-available, not open source.** Anyone may read the core and run it for a short evaluation;
any other use requires a licence issued with an order — see [`LICENSE`](https://github.com/lucasacchiricciardi/pythonbots-core/blob/main/LICENSE).
