# Finding and fixing security bugs in open-source software

By day I'm a Solutions Architect at Dell Technologies. In my free time, as co-founder of [Anvil Point Security](https://anvilpointsecurity.com), I look for vulnerabilities in open-source projects, report them to maintainers through coordinated disclosure, and send fixes upstream.

## Recent security fixes

A sample of what has merged so far, with more on the way. For the full, current list, see [all my merged pull requests](https://github.com/search?q=author%3ATameTheGame+is%3Apr+is%3Amerged+-user%3ATameTheGame&type=pullrequests).

- **OSC/ondemand**: [Sanitize the app description on interactive app forms](https://github.com/OSC/ondemand/pull/6185)
- **unpoller**: [Verify the api.ui.com certificate in remote mode](https://github.com/unpoller/unpoller/pull/1135)
- **unpoller**: [Mask the InfluxDB token and OTel API key in the web server](https://github.com/unpoller/unpoller/pull/1136)
- **gotify/server**: [Limit request body size](https://github.com/gotify/server/pull/1073)
- **homarr**: [Log the client IP on failed logins](https://github.com/homarr-labs/homarr/pull/7242)
- **Facepunch/garrysmod**: [Check AdminOnly when spawning vehicles](https://github.com/Facepunch/garrysmod/pull/2564)
- **Facepunch/garrysmod**: [Stop traitors from disarming a living traitor's C4](https://github.com/Facepunch/garrysmod/pull/2566)
- **wiremod/wire**: [Check prop protection before sockets weld to plugs](https://github.com/wiremod/wire/pull/3761)
- **Archipelago**: [Reject chat messages over 2,000 characters](https://github.com/ArchipelagoMW/Archipelago/pull/6591)
- ...and more

## Other contributions

- **microsoft/apm**: [Corporate CA bundles for package HTTPS](https://github.com/microsoft/apm/pull/2741)
- **unpoller**: [Honor the scheme in the OTel HTTP URL](https://github.com/unpoller/unpoller/pull/1161)
- **openclaw**: [Fix iOS chat taps while reconnecting to a gateway](https://github.com/openclaw/openclaw/pull/191560)
- **modflowpy/flopy**: [Tests for signed magnitudes in 1-D face flow](https://github.com/modflowpy/flopy/pull/2846)
- ...and more

## Projects

- [Evidence-Led Agentic Development](https://github.com/TameTheGame/evidence-led-agentic-development): a provider-neutral, evidence-led method for agentic software development.
