# Producer PHP SDK for RunAPI

[![Packagist](https://img.shields.io/packagist/v/runapi-ai/producer)](https://packagist.org/packages/runapi-ai/producer)

Install for historical task queries:

~~~bash
composer require runapi-ai/producer
~~~

Repository: https://github.com/runapi-ai/producer-php

All eight Producer FUZZ models were retired on 2026-12-14: `fuzz-0.8`, `fuzz-1.0`, `fuzz-1.0-pro`, `fuzz-1.1`, `fuzz-1.1-pro`, `fuzz-2.0`, `fuzz-2.0-pro`, and `fuzz-2.0-raw`.

New generation requests return HTTP 410 (`model_retired`) before task creation or balance deduction. Existing tasks can still be queried with the SDK's get method. The model IDs are not mapped to replacement models.

## Links

- Retirement status: https://runapi.ai/models/producer
- Existing task queries: https://runapi.ai/docs/api/producer/text-to-music
- SDK docs: https://runapi.ai/docs/resources/sdks

Licensed under the Apache License, Version 2.0.
