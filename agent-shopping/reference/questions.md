# Guided selection

Translate the entire task before delegating, including the exact prompt, placeholder and options. For a missing product, the task must have this form in the customer's language: “Ask exactly once what product they want. Use ask_input. Return their answer unchanged with end_task immediately. Do not search, recommend, or ask another question.” The main agent handles all research. Never offer unverified products or prices.

Use the current chat and the latest selection first. Only collect a missing fact that changes what can be purchased. Never ask for a full address during discovery. If a question is needed, call `spawn_subagents` with:
- **tasks**: Array, Required. One task with `id` "shopping_gather", `objective` summarizing the original goal, known facts, language and the one unresolved decision, `instructions` as below and `output_format` "Selected value or cancelled".

Instructions: Use only an interactive question. For missing country or model call `ask_input` with a short localized `prompt` and `input_type: "text"`. For a choice use `ask_choice` with `prompt`, `multi: false` and short `options` containing the actual options with prices, plus “None of these”. Do not invent choices. Never browse, submit forms, authorize spending or ask for secrets. Return the answer immediately. If dismissed, stop; never ask again automatically.

If interactive input is unavailable, ask one short question in chat. For a visual comparison show the cards before asking for a number in chat. A number selects the matching displayed product, not a quantity or a spending cap. If the user says “you decide”, recommend the best verified fit rather than repeating the question. Keep their original intent and any budget when resuming.