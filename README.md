# Veil rehearsal fixture

This public, deterministic Node.js fixture exists only for Veil local-client
release rehearsals. Rehearsals create isolated `veil/rehearsal-*` branches and
draft pull requests; they never merge automatically.

The repository contains no credentials, private source, production data, or
deployment path.

The manually dispatched Linux rehearsal workflow checks out the private Veil
source with a read-only environment secret, then uses a separate fixture-only
credential to create unique rehearsal branches and draft pull requests. Each
publication job requires approval through the protected `rehearsal`
environment. Agent/API-key rehearsal is intentionally deferred.
