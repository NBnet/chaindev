# Review chaindev

Map the diff to the affected operations in the [review guide](../../docs/ai/review-core.md).
Use the matching [subsystem checks](../../docs/ai/patterns/) and
[technical patterns](../../docs/ai/technical-patterns.md) to trace candidates,
then verify their triggers against the [false-positive guide](../../docs/ai/false-positive-guide.md).

For a shared operation, read its beacon and Tendermint implementations.
Check protection and force handling, port reservation and release, child exit
after a fork, and propagation of partial remote or configuration-write failures.
Track both feature paths on a full review.
