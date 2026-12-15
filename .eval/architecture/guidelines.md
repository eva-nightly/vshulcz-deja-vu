# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Represent structured outputs and report records with named types so their fields and intent are explicit.

- `cmd/deja/bench.go`:

  ```
  type benchMetric struct {
  ```

- `cmd/deja/bench.go`:

  ```
  type benchReport struct {
  ```

- `cmd/deja/bench_block.go`:

  ```
  type blockArmReport struct {
  ```

- `cmd/deja/bench_block.go`:

  ```
  type blockReport struct {
  ```

- `cmd/deja/blame_attribution.go`:

  ```
  type lineAnswerJSON struct {
  ```

- `cmd/deja/blame_attribution.go`:

  ```
  type lineCommitJSON struct {
  ```

## Give meaningful operational limits and timeouts named constants rather than leaving them as unexplained numeric literals.

- `cmd/deja/aider_live.go`:

  ```
  const aiderHistoryTail = 256 << 10
  ```

- `cmd/deja/audit.go`:

  ```
  const defaultClaudeCleanupDays = 30
  ```

- `cmd/deja/blame.go`:

  ```
  const blameToucherCap = 50
  ```

- `cmd/deja/blame_earlier_name.go`:

  ```
  const earlierNameJointCap = 3
  ```

- `cmd/deja/blame_earlier_name.go`:

  ```
  const earlierNameReadCap = 3
  ```

- `cmd/deja/blame_line.go`:

  ```
  const blameGitTimeout = 5 * time.Second
  ```
