## Signals

Karafka responds to a few signals. On a Unix machine, you can use the `kill` binary or the `Process.kill` API in Ruby, e.g.

```text
kill -TTIN pid
Process.kill("TTIN", pid)
```

### TTIN

Karafka will respond to `TTIN` by printing backtraces for all threads to the logger.  This is useful for debugging if you have a Karafka process that appears dead or stuck.

```text
Thread TID-c70x
processing/jobs_queue.rb:64:in `pop'
processing/jobs_queue.rb:64:in `pop'
processing/worker.rb:47:in `process'
processing/worker.rb:37:in `block in call'
...
Thread TID-c72h
instrumentation/logger_listener.rb:83:in `backtrace'
instrumentation/logger_listener.rb:83:in `block in on_process_notice_signal'
instrumentation/logger_listener.rb:77:in `each'
instrumentation/logger_listener.rb:77:in `on_process_notice_signal'
...
```

!!! note "Signal Printing Needs `LoggerListener` (On by Default)"

    You need to have the `LoggerListener` enabled for this signal to print. It is enabled by default, so this signal should work out of the box unless you altered that.

### TSTP

`TSTP` tells Karafka process to "quiet" as it will shut down shortly. It will stop processing new messages but continue working on current jobs and will not unsubscribe from the topics and partitions it owns. If a given process gets new topics or partitions assigned during this phase, they will not be processed.

Using `TSTP` allows you to gracefully finish all the work and shut down without causing several rebalances in case you would be stopping many consumer processes.

Use `TSTP` + `TERM` to guarantee shut down within a period. The best practice is sending `TSTP` at the start of deployment and `TERM` at the end.

!!! note "`TSTP` Still Requires `TERM` to Exit"

    You still need to send `TERM` to exit the Karafka process.

### TERM and QUIT

Send `TERM`, `INT` or `QUIT` signal to a Karafka process to shut it down. It will stop accepting new work but continue working on current messages.  Workers who do not finish within the `shutdown_timeout` are forcefully terminated.

!!! warning "On JRuby, Stop Karafka With `TERM`"

    On JRuby, `QUIT` does not stop Karafka. The JVM handles `QUIT` itself and prints a thread dump, so the Karafka handler never runs. Use `TERM` to stop the process. `INT` also works in an interactive terminal, but a process started with `INT` ignored (for example, with `&` in a non-interactive shell) never reacts to it. Process managers, Docker and Kubernetes send `TERM` by default.

#### Forceful Shutdown

When Karafka cannot shut down gracefully within the `shutdown_timeout`, it escalates to a forceful shutdown: it terminates the still-running workers and listeners, closes the Kafka clients of the listeners that ended, and then exits immediately with [exit code](Infrastructure-Exit-codes) `2`.

A forceful shutdown is triggered by either of two conditions:

- **Work still in progress** - one or more workers are still processing jobs when the `shutdown_timeout` elapses.

- **A listener that will not stop** - one or more connection listeners cannot finish stopping and closing their underlying `librdkafka` client within the `shutdown_timeout`. In this case the process appears "stuck" while closing the consumer (for example inside the client's `rd_kafka_consumer_close` call) even though no user job is running. A listener can hang for several reasons - an unreachable broker, or the client blocking during its own teardown - but by far the most common cause is an unresolved rebalance or partition revocation: the group coordinator is still waiting on replies from all members of the consumer group before the rebalance can finish. This is inherent to the classic and cooperative-sticky rebalance protocols and is one of the main drivers of the "rebalance storm" you can observe when many consumers restart during a deployment. See [Rebalance Storms During Deployments](Infrastructure-Application-Development-vs-Production#rebalance-storms-during-deployments) for mitigations.

!!! tip "Identifying What Blocks a Forceful Shutdown"

    When a forceful shutdown occurs, Karafka logs blocking information - the active listeners, alive workers, and in-processing jobs. Before the process exits, Karafka flushes the default `Karafka::Instrumentation::Logger`, so this line reaches stdout and `log/<env>.log` also when stdout is a pipe or a file. With the Rails logger or another logger set in `config.logger`, Karafka flushes only `$stdout` and `$stderr`. Inspect this log line to determine whether a long-running job or a stuck listener is holding the process. If workers are still processing, the cause is your consumer code. If a listener cannot close while nothing is actively processing, the delay is in the client teardown - most often an unresolved rebalance.

    `Karafka::Instrumentation::LoggerListener` also logs a listener still running after termination as a warning: `Listener <listener id> for <subscription group name> is still running after termination, its client will not be shut down`.

A forceful shutdown is a **last resort**, and it is **expected that in-flight data may be lost**. Because the process ends with an immediate `exit!`, the regular `ensure`-based cleanup is skipped and the producer is **not** flushed: any async-buffered messages that have not yet been delivered - for example user `produce_async` calls or Dead Letter Queue copies - may be discarded.

This is intentional. Flushing the producer during a forceful shutdown would be risky exactly when it matters most: the producer (or its connection pool) may itself be the resource that is blocked - for example an unreachable broker - and waiting on it could stall or even hang the forceful exit whose entire purpose is to guarantee the process terminates.

The blocking cleanup that Karafka does perform on this path (stopping the listeners' underlying clients) is time-boxed by the `forceful_shutdown_wait` setting - it defaults to `5_000` (milliseconds) and can be adjusted via `config.internal.forceful_shutdown_wait` - so that a hung resource cannot delay the forceful exit indefinitely.

The cleanup first waits up to half of `forceful_shutdown_wait` for the terminated listener threads to end, so that no client is used from two threads at once. It then shuts down the client of each listener whose thread ended. A listener whose thread is still running keeps its client open, and Karafka instruments the `connection.listener.shutdown.skipped` event for it, with `caller`, `listener` and `subscription_group` in the payload. See [Instrumentation Events](Infrastructure-Instrumentation-Events) for the full list of events.

The log flush before the exit is time-boxed too, by the `forceful_flush_timeout` setting - it defaults to `1_000` (milliseconds) and can be adjusted via `config.internal.forceful_flush_timeout`. A stalled stdout pipe cannot hang the forceful exit, but the lines not yet written to it are lost.

!!! note "Preventing Data Loss on Shutdown"

    If losing in-flight buffered data on shutdown is unacceptable for your workload, do not rely on the forceful path. Make sure jobs finish within `shutdown_timeout` - extend it to match your processing patterns, or investigate what is running longer than expected - so that shutdown completes gracefully and the producer is flushed normally.

A platform whose [grace period](Infrastructure-Deployment#termination-grace-period) is shorter than `shutdown_timeout` can kill a process that is still shutting down with `SIGKILL` before the forceful shutdown starts. Karafka then does not publish `app.stopping.error` on `error.occurred`, does not close the Kafka clients that are still open, and does not exit with code `2`.

## States

The Karafka process can be in a few states during its lifecycle, and each has a separate meaning and indicates different things happening internally.

- `initializing` - The initial state of the application before configuration or routes are loaded.
- `initialized` - The process is configured in this state but has yet to start listeners and workers.
- `supervising` - The [Swarm](Infrastructure-Swarm-Multi-Process) supervisor process's own state. The supervisor never enters `running` since it does not open any Kafka connections itself; it stays `supervising` while it forks and monitors its child processes, until final shutdown.
- `running` - The process started Kafka clients and is polling data.
- `quieting` - The process received the `TSTP` signal and is finishing the current work.
- `quiet` - The process no longer processes work and will keep running in quiet mode.
- `stopping` - The process is finishing current work, no longer accepting more, and shutting down.
- `stopped` - The process finished everything and closed all the Kafka connections.
- `terminated` - The process is going to exit shortly.

## See Also

- [Deployment](Infrastructure-Deployment) - Using signals for graceful deployments
- [Exit codes](Infrastructure-Exit-codes) - Understanding exit codes after shutdown
- [Long Running Jobs](Pro-Consumer-Groups-Long-Running-Jobs) - Handling signals with long-running operations
