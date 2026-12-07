Test which ActionController methods are reserved and cannot be used as action method names, as reported in https://github.com/rails/rails/issues/41323.

Run `bin/rails test`

Generates a report like https://gist.github.com/chrisbloom7/97a4b10a0135008c68b77016c14b0d93

## The problem

A controller action is just a public method, so an action whose name matches a method that `ActionController::Base` already defines silently overrides that method. For some names the override breaks the framework itself. The best-known example is `config`: the action overrides `ActiveSupport::Configurable#config`, rendering calls `logger`, which calls `config`, which is now the action again, and Ruby raises `SystemStackError: stack level too deep`. This app measures how many other names behave that way, so the list can be documented. A minimal reproduction of the `config` case is in https://github.com/chrisbloom7/rails-5-config-action-error.

## Versions

From `Gemfile` and `Gemfile.lock`:

- Ruby 2.6.6 (`.ruby-version`)
- Rails 6.1.3.2
- Bundler 2.1.4

The result depends on the Rails version, since it is built from `ActionController::Base.instance_methods`.

## How it works

- `config/initializers/generate_controllers.rb` defines one controller class for every instance method on `ActionController::Base` whose name matches `/\A[a-z]\w*[a-z]\z/`. Each controller redefines that method as an action that renders its own name, and also has a control action, `nothing_special`.
- `config/routes.rb` generates two routes per method: `/test_<method>/<method>` (the reserved name used as the action) and `/test_<method>/nothing_special` (the control action, which only fails if the redefined method breaks rendering indirectly).
- `test/integration/action_controller_method_test.rb` requests both routes and expects a successful response whose body is the action name, so each method gets a "called directly" and a "called indirectly" test.
- `test/test_helper.rb` has a custom Minitest reporter (via `minitest-reporters`) that writes every failing test to a CSV file in `test/reports/` (git-ignored) with the columns `test result`, `reserved method`, `call type` and `error reported`. It prints `Writing CSV report to ...` when done; it does not print the usual Minitest summary line.

## Steps to reproduce

1. Check out this repo and install the gems with Ruby 2.6.6 (`bundle install`; the committed `Gemfile.lock` installs as is).
2. Run `bin/rails test`.
3. Open the CSV file named in the `Writing CSV report to ...` line.

## Expected vs. actual behavior

Expected: every method works as an action name, so all tests pass (a successful response whose body is the action name), or Rails reports a clear error that the name is reserved.

Actual (Rails 6.1.3.2, Ruby 2.6.6): 175 method names match the filter, giving 350 tests. 61 of them fail, covering 31 methods. 30 methods fail both when called directly and indirectly; `allow_forgery_protection` fails only indirectly. The first lines of the CSV:

```
test result,reserved method,call type,error reported
Error,:view_assigns,called indirectly,SystemStackError: stack level too deep
Error,:view_assigns,called directly,SystemStackError: stack level too deep
Error,:logger,called directly,SystemStackError: stack level too deep
Error,:logger,called indirectly,SystemStackError: stack level too deep
Failure,:allow_forgery_protection,called indirectly,"Expected: ""nothing_special"""
Error,:default_form_builder,called directly,SystemStackError: stack level too deep
Error,:render_to_body,called directly,"ArgumentError: wrong number of arguments (given 1, expected 0)"
Error,:config,called directly,SystemStackError: stack level too deep
```

The order of rows varies between runs because the tests run in parallel. By error class (rows, then the methods involved):

| Error | Rows | Methods |
| --- | --- | --- |
| `SystemStackError` | 34 | `action_name`, `class`, `config`, `db_runtime`, `default_form_builder`, `details_for_lookup`, `headers`, `instance_variables`, `logger`, `lookup_context`, `rendered_format`, `request`, `response`, `response_body`, `view_assigns`, `view_context`, `view_context_class` |
| `ArgumentError` (wrong number of arguments) | 18 | `dispatch`, `instance_variable_get`, `method_for_action`, `process`, `render`, `render_to_body`, `run_callbacks`, `send`, `send_action` |
| `AbstractController::DoubleRenderError` | 6 | `media_type`, `to_a`, `view_runtime` |
| `ActionController::RoutingError` | 2 | `main_app` |
| Test failure (unexpected body) | 1 | `allow_forgery_protection` |

## Upstream

- Issue: https://github.com/rails/rails/issues/41323 (closed). This app was built to answer the question of how long the list of reserved names would be.
- Documentation: https://github.com/rails/rails/pull/42483 added a note to the Rails guides about action names versus `ActionController` reserved methods.
