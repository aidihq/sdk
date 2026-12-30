# AIDI Node SDK

Write all agent-facing content in English, including instructions, rules, skills, prompts and examples. Preserve literal code identifiers, file paths, wire values and user-facing copy when quoting them.

## Protect existing consumers

- Start with the [public package](packages/node/package.json), [entry point](packages/node/src/index.ts) and [usage examples](packages/node/README.md). Check how an existing caller imports, invokes and handles errors before editing. Preserve the supported Node range, CommonJS, ESM and declaration files.
- Trace an operation from [client construction](packages/node/src/client.ts) through [the resource](packages/node/src/resources/verifications.ts) to [HTTP transport](packages/node/src/http/http-client.ts). Compose resources once per client. Keep operation-specific normalization in the resource and shared headers, timeout and response handling in transport.
- Treat [SDK types](packages/node/src/types.ts) and the serialized request as separate contracts. Check actual imports before changing `packages/types/`. Preserve optionality, defaults, wire keys and discriminated unions. For example, a targeted request and a user-initiated request have different rules for `targetIdentifier`.
- Use English method names that read naturally on a resource. Retain `createAidiClient` and the established `Input` and `Response` suffixes. Keep HTTP-only shapes private. Export new public symbols deliberately through the entry point.
- Preserve [typed errors](packages/node/src/http/errors.ts) and their observable fields. Never log API keys, headers or personal payloads. Avoid implicit retries for a creation request that could duplicate a verification.
- Keep changes additive where possible. Flag a breaking change and describe migration for existing callers. Update the package README and relevant examples for user-visible changes. Keep credentials server-side even in Next examples.

## Verify

- Use the pinned pnpm from the root. Run `pnpm --filter @aidihq/sdk lint` for types and the focused Vitest file, e.g. `pnpm --filter @aidihq/sdk test test/verifications.test.ts`. Use a fake transport to assert public results, outgoing payloads and a meaningful failure.
- For entry point or packaging changes run `pnpm release:check` and check both module formats. For consumer-visible typing changes build the SDK first and type-check the affected examples, e.g. `pnpm --filter example-node build`. The examples' test scripts are placeholders. Publishing requires a separate release request.

## Change discipline

- Check `git status --short` first. Preserve other work and keep the diff focused. Reuse a nearby pattern. Introduce a dependency or abstraction only for a concrete need. Avoid unrelated cleanup, catch-all helpers and speculative extension points.
- Validate unknown values at boundaries. Keep errors actionable and protect secrets. Never silence a failing check with an unsafe cast, suppression or weaker assertion.
- Run required checks and the smallest additional checks that cover the risk. Reuse valid results. Report what changed, what passed and what remains unverified. Update this guide when a referenced path or command changes.
