# Changelog

## 2.1.0

- changed package `OpenAi.v2`
- personal data sent by operation `chat_completions.create`: ChatCompletionMessage.content to the address its connection gives
- personal data sent by operation `embeddings.create`: EmbeddingRequest.input to the address its connection gives

Jadpo 0.7 asks a provider package to say, for every field it sends, whether
the field can hold personal data. Message content and the text to embed are
now labelled as personal data, since they hold whatever an app puts in them,
so an app's personal-data report lists them as sent to OpenAI. The other
fields sent are labelled as never holding any. What is sent hasn't changed.
The labels need Jadpo 0.7.

## 2.0.0

- first release

Each public type checked against OpenAI's API reference for chat
completions, streamed chat completions and embeddings: every field's name,
whether it is optional, and its type match what OpenAI sends and accepts.
Message content is marked as deliberately not counted as personal data
here, because Jadpo checks what an app sends a model where the app writes
it.

A request now carries OpenAI's documented bounds, so one OpenAI would refuse
is refused before it is sent: a chat completion, streamed or not, takes at
least one message, and an embedding request takes from 1 to 2,048 inputs
(OpenAI's API reference, `messages` and `input`). OpenAI documents no most
messages for a chat completion. Narrowing what a request takes is a
breaking change, so the package is `OpenAi.v2`: an app moves to it by
changing its package; one that calls `chat_completions` or `embeddings`
itself sends no empty list and no more than 2,048 inputs.

## 1.0.0

- first release

Fills the `ai` capability through OpenAI's API: `ai.generate` as a Chat
Completion in its strict structured-output mode, `ai.stream` as a streamed
Chat Completion, and `ai.embed` through its embeddings, with each model's
context window and price as OpenAI's pages gave them on 2026-10-20.
