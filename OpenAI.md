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

`Convert this job title to a job description, software developer.`

extend to include skills

`Convert this job title to a job description, software developer with skills including, html, c#, javascript, devops.`

## Summarisation

`Summarize this sentence for a child:`

The UK is set to enter recession this year but it will be shorter and less severe than previously thought, according to the Bank of England.
The slump is now expected to last just over a year rather than almost two as energy bills fall and price rises slow.
As a result fewer people are likely to lose their jobs, but the economy remains fragile, said the Bank's governor Andrew Bailey.
The fresh forecast came as the Bank raised interest rates to 4% from 3.5%.
It is the tenth increase in borrowing costs in a row and will add pressure to many households already struggling with the cost of living.
The impact will be felt by borrowers through higher mortgage and loan costs, although it should also mean better returns for savers.
Homeowners with a typical tracker mortgage will now pay about £49 more a month. Those on standard variable rate mortgages face a £31 increase.

extract development skills from this text:

Looking for web development (back end and/or front end) opportunities using modern coding
approaches. Have almost 13 years experience with .net development, I also have 12+ years
experience with SQL. My front end experience includes Angular, Typescript, bootstrap 3 and 4, asp.net,
ajax, Razor, MVC, css3, HTML5, responsive design, javascript, and jQuery. Open to learning the
language of your choice. I am a quick learner and I like to dig around in the code. I am also open to
older web technologies. I have plenty of experience with WPF and winforms as well. I would describe
myself as a passionate all-rounder. My ideal work location would be remote. I can work in Australia or
Canada.