# Network: @update radicale

Server capture: on, from `local`. 6 of 6 app containers showed their control lookup and connection.
Browser capture: on.

The server capture records every DNS lookup an app container makes and every connection it opens to a public address; the browser capture records every request to a host outside the suite. Neither decrypts traffic, and both see only what this run made the apps do.

## Problems

None.

## Platform (not checked against a review)

| Host | Channel | From | Steps | In review |
| --- | --- | --- | --- | --- |
| `cdn.jsdelivr.net` | browser | home.mos.lab, home.r47923619037.lab.my-demo-domain.site | app:radicale, platform-update:wait, verify:radicale, dns01 |  |
