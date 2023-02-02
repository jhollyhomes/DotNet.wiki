OpenAI has trained language models that understand and can generate text.  The API provides access to these models to solve different tasks.

Examples of API Tasks are:

* Content generation
* Summarisation
* Classification, categorisation and sentiment analysis
* Date extraction
* Translation

## Completions endpoint

enables you to input text as a prompt and the API will return a text completion that attempts to match whatever instructions were given.

| Question | Response |
|----------|----------|
| Write a tagline for an icecream shop | We serve up smiles with every scoop |

another example that can cause different results.

| Question | Response |
|----------|----------|
| Suggest a name for a horse | Lightning |
| Suggest a name for a red horse | Scarlet |
| Suggest a name for a big horse | Majestic |
| Suggest a name for a cat | fluffy |
| Suggest a name for a skinny cat | Slimmy |
| Suggest a name for a fat cat | Chubby Cheeks |

further examples to extend the number of responses

| Question | Response 1 | Response 2 |
|----------|----------|----------|
| Suggest two names for a cat | Fluffy| Simba |

## Adjustment of settings

Temperature is a value between 0 and 1 i.e. 0.59

Lower temperature i.e. 0 means responses will be more accurate and take less risks
Higher temperature will result in more diverse responses

## Tokens and Probabilities
Models process text by breaking down into smaller units called **tokens**.  Tokens can be words, chunks of words or single characters.

API Key: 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

## Classification

`Decide whether a statements sentiment is good, bad, or neutral.`

`Statement: "I hate it when the trains are on strike" `

## Translation

`Translate this into French, Spanish and Japanese:`

`What rooms do you have available?`

## Generation

`Brainstorm some ideas combining recruitment and banking`

## Conversation

`The following is a conversation with an AI assistant. The AI assistant is nice and friendly.`

`Human: Hello, who are you?`

extend the AI Assistant by changing there personality

`The following is a conversation with an AI assistant. The AI assistant is tired and angry.`

`Human: Hello, who are you?`

## Conversion

Convert this job title to a job description, software developer.

extend to include skills

Convert this job title to a job description, software developer with skills including, html, c#, javascript, devops.

## Summarisation

