# Changelog

## Unreleased

- Add an `UNKNOWN` status: a provider can raise `HealthMonitor::Error::ServiceUnknown` to report an indeterminate state, rendered as `UNKNOWN` in the body (still `503` at the HTTP level)

- Add `ConnectionPool` support to the Redis provider

- Harden the checks: return `503` with an explicit error instead of a misleading `200` when the `providers` filter matches no enabled provider, and use a unique per-probe key so concurrent Redis/Cache checks cannot collide

- Add support for Rails 7.2, 8.0 and 8.1, and for Ruby 3.2 through 4.0

- Stop memoizing `provider_name` and freeze the version string, so that a non-main Ractor can read both

## 8.6.0 (2020-04-05)

- Add support of Ruby 2.7

- This is the last version to support Ruby 2.4.x
- This is the last version to support Rails 5.0.x

## 8.5.0 (2019-03-13)

- Drop support of Ruby 2.2
- Drop support of Ruby 2.3
- Add support of Ruby 2.6
- Add support of Rails 6.x
- Switch to Zeitwerk to load gem files

## 8.4.0 (2018-08-17)

- Set custom UserAgent in check_rails script (thanks to @n-rodriguez).

## 8.3.0 (2018-07-27)

- Allow Sidekiq configuration per queue and allow filtering of providers on the check end-point (thanks to @danielnc).

## 8.1.0 (2018-03-23)

- Delayed Job support (thanks to @orangewolf).

## 8.0.0 (2018-03-22)

- Return 503 when one of the checks fails.

## 7.5.0 (2017-12-29)

- Add Providers::Redis.configuration.max_used_memory check (thanks to @sveredyuk).

## 7.4.0 (2017-12-27)

- Add Redis.configuration.connection and Sidekiq.configuration.queues_size check (thanks to @sveredyuk).

## 7.3.1 (2017-12-22)

- Fix redis compatibility.

## 7.3.0 (2017-10-25)

- Add Sidekiq live process check (thanks to @noto-alex-j).

## 7.2.3 (2017-06-22)

- Improve compatibility with `active_model_serializers` (thanks to @tsaifi9).

## 7.2.2 (2017-06-21)

- Improve fix to issue (#19).

## 7.2.1 (2017-06-18)

- Fixe configuration memoization issue (#19).

## 7.1.0 (2017-03-13)

- Add support for configuring Redis' URL (thanks to @ETetzlaff).

## 7.0.1 (2017-03-10)

- Fixe incorrect configuration memoization issue.

## 7.0.0 (2017-03-10)

- Add HTML status page and overall refactoring (thanks to @n-rodriguez).

## 6.0.1 (2017-03-05)

- Add tests for rails 5.0.2

## 6.0.0 (2017-01-27)

- Fixe typo in the response JSON (which can caused some backward incompatibility issues)
