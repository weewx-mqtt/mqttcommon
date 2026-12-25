# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.7]

- Add `validate_credentials` for configurators to report a password without a username with the
  shared wording; replaces `invalid_credentials`. `MQTTCOMMON_API` moves from `(1, 6)` to `(1, 7)`.

## [1.6]

- Add `invalid_credentials` for reporting a password without a username; `MQTTCOMMON_API` moves
  from `(1, 5)` to `(1, 6)`.

## [1.5]

- Send the username when the password is absent, `MQTTCOMMON_API` moves from `(1, 4)` to `(1, 5)`.

## [1.4]

- Add `reason_code_string` to describe MQTT v5 connect and disconnect reason codes; `MQTTCOMMON_API` moves from `(1, 3)` to `(1, 4)`.

## [1.3]

- Add shared `log_direct` and `wait_for_inflight` helpers; `MQTTCOMMON_API` moves from `(1, 2)` to `(1, 3)`.

## [1.2]

- Add the shared publish in-flight tracker; the `MQTTCOMMON_API` guard moves from `(1, 1)` to `(1, 2)`.
- Bound the publish in-flight window wait by a timeout.

## [1.1]

- Add `connect_async` to the shared MQTT client code; the `MQTTCOMMON_API` guard moves from `(1, 0)` to `(1, 1)`.
- Support TLS 1.2 on builds that do not provide the `PROTOCOL_TLSv1_2` constant.
