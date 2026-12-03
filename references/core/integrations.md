# Third-Party Integrations Catalog

The PHP SDK (`temporal/sdk` + RoadRunner) is framework-agnostic: everything in `references/php/` works in plain PHP and in any framework. The packages below only add framework wiring (container/DI, config, worker commands, serialization, test helpers). Use one when the project already uses that framework; otherwise use the SDK directly. Community packages are marked as such. Use a local reference when available; otherwise follow the upstream guide.

For the full cross-language catalog, see [Temporal's integrations docs](https://docs.temporal.io/develop/php) and the upstream [skill-temporal-developer](https://github.com/temporalio/skill-temporal-developer/blob/main/references/core/integrations.md).

| Integration | Language | What it does | Reference |
| -- | -- | -- | -- |
| Laravel Temporal (`keepsuit/laravel-temporal`, community) | PHP | Laravel discovery of Workflows and Activities, artisan worker commands, workflow builders, Eloquent/Laravel Data serialization, dispatch fakes and test traits | [Laravel PHP integration guide](../php/integrations/laravel-temporal.md) |
| Spiral Temporal Bridge (`spiral/temporal-bridge`) | PHP | Spiral Framework integration: auto-discovery of Workflows and Activities, worker and client configuration, interceptors | [Package docs](https://spiral.dev/docs/temporal-configuration) |
| Symfony Temporal Bundle (`vanta/temporal-bundle`, community) | PHP | Symfony bundle: Workflows and Activities as services, worker and client configuration, RoadRunner integration | [Package README](https://github.com/VantaFinance/temporal-bundle) |
| Temporal samples for Symfony (community) | PHP | Sample Symfony apps with Docker Compose | [Code Exchange](https://temporal.io/code-exchange/temporal-samples-for-the-symfony-framework) |
