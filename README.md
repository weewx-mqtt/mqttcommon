# mqttcommon

The MQTT client code shared by the WeeWX extensions
[subscribe](https://github.com/weewx-mqtt/subscribe),
[publish](https://github.com/weewx-mqtt/publish), and
[replicate](https://github.com/weewx-mqtt/replicate).

It is not installed on its own. Each extension ships a copy of `bin/user/mqttcommon.py` (its
`install.py` lists it) because a WeeWX extension installs from the repository archive, and all three
extensions write the same `bin/user/mqttcommon.py` on a station.

## Consumers

Do not edit the copy in an extension. Change the file here and pull it in:

```bash
commonrepos.sh           # copy bin/user/mqttcommon.py and its tests in
commonrepos.sh --check   # report the ones that differ
```

`commonrepos.sh` lives in
[development-tools](https://github.com/weewx-extensions/development-tools/tree/master/tools) and
resolves this repository as its sibling (`WEEWX_COMMON_SRC` overrides the path). The analyze-test
workflow compares the extension's copies against `common-ref` (default `v1`), so a stale copy
fails the build.

## MQTTCOMMON_API

Consumers verify `MQTTCOMMON_API` at import time and fail loudly when their copy is older than they
require. It is the station-level guard: extensions are installed independently, so an older
extension can overwrite a newer module. It is currently `(1, 5)`; the bump from `(1, 4)` adds
support in `apply_credentials` for sending a username without a password. Consumers that use
this behavior require `(1, 5)` because older copies do not send the username in that case.

## Development

```bash
source .devenv
export PYTHONPATH="$WEEWX_PYTHONPATH"
pytest bin/user/tests/unit
```

`AGENTS.md` has the full commands, the vendoring contract, and the CI details.

The module imports weewx lazily (inside `Logger._configure` and `log_environment`), so it stays
importable without a WeeWX install, but pylint needs weewx importable to resolve those imports.
