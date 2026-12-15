# bookclerkd_core::route_budgets

The API deadlines of the routes that wait longer than the default (see
`crate::api::api_timeout_middleware`), kept here so the middleware can
read them wherever the routes are served.
