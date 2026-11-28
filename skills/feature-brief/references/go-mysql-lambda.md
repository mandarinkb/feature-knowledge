# Go + MySQL + AWS Lambda: where to look, and what QA will ask about

## Contents
1. Finding entry points
2. Finding the SQL
3. Edge cases that cause most QA questions
4. Investigating a reported bug (read-only)

## 1. Finding entry points
- **HTTP routes**: grep the router setup: `r.GET(` / `r.POST(` (gin), `e.GET(` (echo), `r.Get(` (chi), `HandleFunc(` / `mux.Handle(` (net/http), and `RegisterXxxServer` for gRPC. Middleware (auth, permission, validation) is registered there too. A rule enforced in middleware is still a rule.
- **Lambda handlers**: `lambda.Start(` usually lives in `cmd/<name>/main.go`. The handler's event type tells you what triggers it: `events.SQSEvent`, `events.SNSEvent`, `events.S3Event`, `events.APIGatewayProxyRequest`, `events.CloudWatchEvent` / `EventBridgeEvent`, `events.DynamoDBEvent`.
- **Trigger configuration** lives in infrastructure code, not in Go: `serverless.yml` (`events:`), SAM `template.yaml` (`Events:`), Terraform (`aws_lambda_event_source_mapping`, `aws_cloudwatch_event_rule` / `aws_scheduler_schedule` with `schedule_expression`), or CDK. Record the schedule (`rate(…)` / `cron(…)`, **in UTC**), batch size, timeout, retry/DLQ settings and reserved concurrency. QA asks "when does it run" and "what if it fails" constantly.
- **Config**: env vars (`os.Getenv`, viper/envconfig structs) and SSM / Secrets Manager lookups. A feature flag or threshold in config is part of the rule. Name the variable and its default.

## 2. Finding the SQL
- Migrations: `migrations/` (golang-migrate `*.up.sql`, goose `-- +goose Up`). This is where the columns, defaults, indexes and unique keys behind a rule are defined.
- Queries: sqlc (`query.sql` with `-- name:` → generated `*.sql.go`), GORM (struct tags `gorm:"..."`, `db.Where(...)`), sqlx / database/sql (`db.QueryContext`, `ExecContext`, `NamedExec`). Grep for the table name, because the query and the rule are often in different packages.
- Transactions: `BeginTx` / `db.Transaction(func(tx…))`. Note which writes are inside one transaction. "Half-saved" bugs come from writes outside it.

## 3. Edge cases that cause most QA questions
Check each one against the change and put the relevant ones in the brief.

**NULL vs zero values (Go ↔ MySQL)**
- A nullable column scanned into a plain `string` / `int` fails ("converting NULL to string is unsupported") or is hidden behind `COALESCE` / `IFNULL` in the query. With `sql.NullString` / `*string`, the code must decide what NULL means. Find where.
- Go zero values are ambiguous: `0`, `""` and `false` can mean "not provided" or "really zero". In JSON input, a missing field and `"qty": 0` look the same unless the struct uses pointers. Record how the API tells them apart, or that it doesn't.
- `json:",omitempty"` drops zero values from responses. QA sees the field "disappear" when the value is 0 or false.

**Time**
- **Lambda runs in UTC.** `time.Now()` in a job is UTC, and EventBridge cron expressions are UTC. A job meant for "every day at 08:00 Thai time" is `cron(0 1 * * ? *)`. "Today" computed in a Lambda is the UTC day until 07:00 Bangkok time.
- MySQL DSN `parseTime=true&loc=…` decides how `DATETIME` values become `time.Time`. Without `loc`, they are read as UTC. Record the DSN settings and the column types (`DATETIME` has no zone, while `TIMESTAMP` is converted by the session time zone).
- Date-only comparisons (`created_at < '2026-01-31'`) miss the whole last day. Check for `< next day` vs `<= day`.

**Numbers and text**
- `DECIMAL` scanned into `float64` loses exactness. Money should be a string/decimal type or integer cents. Check rounding where amounts are calculated.
- Default collations (`utf8mb4_0900_ai_ci`, `utf8mb4_general_ci`) are case- and accent-insensitive: a unique email or code index treats `A@x.com` and `a@x.com` as duplicates, while Go `==` and map keys don't. Thai text needs `utf8mb4`, and length limits count characters in `VARCHAR(n)` but bytes in Go `len()`.

**Writes and results**
- `RowsAffected()` counts rows actually changed. An `UPDATE` that sets the same value returns 0, and code that treats 0 as "not found" misreports.
- `INSERT … ON DUPLICATE KEY UPDATE` returns affected = 1 for an insert and 2 for an update. Upserts silently overwrite fields.
- Unique-key violations (MySQL error 1062) should map to a specific user-facing error. Check what the API returns: a 409 with a message, or a generic 500.

**Lambda / background jobs**
- **At-least-once delivery**: SQS, SNS, S3 and EventBridge can deliver the same event more than once, and a failed invocation is retried. Is the handler idempotent (dedupe key, `INSERT IGNORE`, status check)? This is the most common real bug in background jobs.
- SQS batches: if one message fails, does the whole batch retry (other messages processed twice), or does the handler return `BatchItemFailures` (partial batch response, which must be enabled on the event source mapping)?
- Timeout: a job processing "all pending rows" can hit the Lambda timeout halfway. Is the work resumable, and where does it continue?
- Ordering: standard SQS doesn't guarantee order, while FIFO does per message group.
- Concurrency: two invocations can run at the same time (overlapping schedules, a scaling queue). Look for row locking (`SELECT … FOR UPDATE`), a status claim (`UPDATE … SET status='PROCESSING' WHERE status='PENDING'`), or reserved concurrency = 1.
- Errors: a handler that logs and returns `nil` counts as success, so the message is gone. Check that errors are returned where retries are wanted.

**Permissions and input**
- Where is "who may do this" checked: middleware, handler, or SQL `WHERE owner_id = ?`? Is it checked for every entry point, including the Lambda path, which usually has no user?
- Validation: struct tags (`validate:"required,max=100"`), and what the API returns for invalid input (status code, error message, field name).

## 4. Investigating a reported bug (read-only)
- Reproduce from the code first. Trace the exact input QA used through the entry point and note each branch it takes, with `file:line`.
- Data: ask for, or query **read-only** in a non-production DB, the specific rows involved. Never run writes to investigate.
- Lambda logs: CloudWatch log group `/aws/lambda/<function-name>`. With the AWS CLI configured, `aws logs tail /aws/lambda/<name> --since 1h --filter-pattern "<id>"` (read-only). Only do this if the user allows it, and say which account/environment you are looking at.
- Check what is actually deployed: a bug in "the current code" may not be in the deployed version, and the other way round. Compare the deployed version/tag with the commit you are reading.
