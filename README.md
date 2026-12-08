# ReplayKit

ReplayKit is a student-built prototype that turns failed voice-agent calls into regression tests.

**[Try the live demo](https://replaykit.vercel.app)**

## The problem

A voice agent can understand a customer and sound completely normal, but still cause an expensive mistake when an external tool fails. For example, a calendar API might return HTTP `200` with `{ "success": false }`, while the agent tells the customer their appointment is confirmed.

Bland already has tools for building, testing, monitoring, and debugging agents, including Norm, Evals, Alerts, Triage, and Norm Fix. ReplayKit explores a more specific question:

> Can we recreate the exact conditions that caused a failure and prove that a future fix still works?

Without replay, an engineer may need to manually rebuild the conversation, imitate the API failure, and hope the agent follows the same path. ReplayKit saves the original tool response and turns it into a test that can be run again after a prompt, model, agent, or Pathway change.

The goal is not to recover one failed call. It is to keep the next 10,000 calls from failing in the same way.

## What is included

- A log extractor that finds contradictions between tool results and agent responses
- Replay fixtures that preserve the original conversation and tool response
- A mock webhook and replay engine
- Checks for false confirmations, missing tool calls, timeouts, and incorrect result values
- A React interface for reviewing calls, issues, and replay results
- JSON and HTML reports

The extractor and replay engine were developed separately and communicate through a shared, versioned fixture format. The original Claude and Cursor implementations are preserved in the repository history. More detail is available in [INTEGRATION.md](INTEGRATION.md).

## Code walkthrough

The order to read the code in, following one failed call from log to replay.

**Extraction (runs once per failed call)**

1. **The test file format** ([src/shared/fixture.ts](src/shared/fixture.ts))
   - The contract between the extractor and the replay engine. It holds the conversation, the recorded tool responses exactly as returned, what went wrong with evidence, and the rules a fixed agent must follow. Pass/fail is never stored.
   - Start at [`ReplayInteractionSchema`](src/shared/fixture.ts#L101) (a recorded response) and [`ExpectationSchema`](src/shared/fixture.ts#L181) (what a correct agent must do).
2. **Reading messy logs** ([`toCallLog` in src/extractor/adapters/index.ts](src/extractor/adapters/index.ts#L142-L184))
   - Turns Bland, Retell, Vapi, OpenAI, Anthropic and other logs into one standard call log. It tries known formats in order, then infers the structure.
   - Platform readers: [src/extractor/adapters/formats.ts](src/extractor/adapters/formats.ts).
3. **Did the tool fail?** ([`classifyToolResult` in src/extractor/analysis/tool-outcome.ts](src/extractor/analysis/tool-outcome.ts#L95-L122))
   - Classifies each tool response as success, failure or unknown, using generic signals such as HTTP status, `success: false` and error fields. If it can't tell, it says unknown and never guesses.
4. **Did the agent claim success anyway?** ([src/extractor/analysis/claims.ts](src/extractor/analysis/claims.ts))
   - Finds success claims sentence by sentence, skipping questions, future tense and negated clauses.
5. **Where the two meet** ([`buildContext` in src/extractor/detectors/context.ts](src/extractor/detectors/context.ts#L47) and [`detectFalseSuccessClaim` in src/extractor/detectors/false-success-claim.ts](src/extractor/detectors/false-success-claim.ts#L17-L70))
   - The context classifies every tool response and analyzes every agent message. The detector flags a mistake only when the tool reported failure and the agent claimed success.
6. **Writing the test file** ([`generateFixture` in src/extractor/generate.ts](src/extractor/generate.ts#L280-L338))
   - Copies recorded responses exactly, redacts credential headers, turns findings into expectations, and validates the result before returning it.

**Replay (runs every time the agent changes)**

7. **Serving the recorded responses** ([`match` in src/replay/session.ts](src/replay/session.ts#L45-L80))
   - When the agent calls a tool, returns the next unused recorded response for that tool, exactly as recorded. Each response is used once, so a retry gets the next one. An unmatched call gets a labeled error and never an invented response.
   - Over HTTP: [src/replay/mock-server.ts](src/replay/mock-server.ts).
8. **Grading the run** ([`evaluateRun` in src/replay/evaluate/evaluate.ts](src/replay/evaluate/evaluate.ts#L8-L38))
   - Checks each expectation (tool called, no false success claim, failure acknowledged) and reports pass, fail or skipped with evidence.
9. **End to end** ([src/e2e/golden-path.ts](src/e2e/golden-path.ts))
   - Extract, call the mock webhook, then replay: the original agent must fail and the fixed agent must pass.

## Run locally

Requires Node.js 22 or newer.

```bash
git clone https://github.com/jjuliaguo/replaykit.git
cd replaykit
npm install
npm run web
```

Open [http://127.0.0.1:4321](http://127.0.0.1:4321).

```bash
npm run check   # type-check and test
npm run e2e     # run the full example
npm run demo    # replay-engine demo
```

## Important limitations

This is an early prototype, not an official Bland product.

ReplayKit can read Bland-like call data, but it has not been tested on a representative set of real Bland logs. It also uses deterministic stand-in agents instead of running a real Bland Pathway. The current replay covers tool responses and errors, not full voice timing, interruptions, or external side effects.

Do not paste sensitive production data into the public demo. Credential-like headers are redacted, but full PII and response-body redaction are not implemented yet.

## Potential Bland integration

The next steps I would want to explore with Bland are:

1. Validate the log reader against a few safely redacted Bland call exports.
2. Import call, Pathway, version, node, and webhook metadata directly from Bland.
3. Let ReplayKit replace a tool endpoint with its deterministic replay webhook during a test.
4. Run a selected Pathway version against the saved failure conditions.
5. Capture the resulting Bland trace and evaluate whether the agent still makes the same mistake.
6. Save successful replays as regression cases that run before future prompt, model, or Pathway releases.

The main integration question is whether a specific Bland Pathway version can be run programmatically with an overridden webhook endpoint or recorded tool response.

## More detail

- [Fixture format](docs/FIXTURE_FORMAT.md)
- [Extractor design](docs/EXTRACTOR.md)
- [Replay engine](docs/REPLAY_ENGINE.md)
- [Deployment guide](DEPLOY.md)
