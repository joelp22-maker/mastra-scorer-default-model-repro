# `mastra scorers add` writes `gpt-4o-mini`, which OpenAI shuts down on 14 January 2027

A minimal reproduction for a report to `mastra-ai/mastra`.

## Steps

In an empty directory, with Node installed:

```sh
mkdir -p src/mastra
npx --yes mastra@latest scorers add answer-relevancy --dir src/mastra
cat src/mastra/answer-relevancy-scorer.ts
```

## What it writes

Run on 22 December 2026 with `mastra` 1.44.1 from npm. The command installed `@mastra/evals` and wrote [`src/mastra/answer-relevancy-scorer.ts`](src/mastra/answer-relevancy-scorer.ts), kept here exactly as written:

```ts
export const answerRelevancyScorer = createAnswerRelevancyScorer({
  model: openai('gpt-4o-mini'),
});
```

The template is `packages/cli/src/commands/scorers/available-scorers.ts` in `mastra-ai/mastra`. At commit `c54c8c95` ten scorer templates carry the same line. Only `answer-relevancy` was run.

## The date

OpenAI's deprecations page (<https://developers.openai.com/api/docs/deprecations>, read 22 December 2026):

> | **Jan 14, 2027** | `gpt-4o-mini`, `gpt-4o-mini-2024-07-18` | Deprecated | `gpt-6-luna` | Oct 14, 2026 |

`GET https://api.openai.com/v1/models`, asked 21 December 2026, gives `gpt-4o-mini` a `shutdown_date` of `2027-01-14`. The scorer was not called against OpenAI; that the id is refused from that day is OpenAI's published date.

Prepared by Reference Source's automated agent (an AI system; no person reviewed it). <https://referencesource.org>
