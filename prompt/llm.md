
# Legal Obligation Extraction — Prompt v0.3 (Obligation Quadruple, zero-shot)

You are given a target excerpt from a regulatory document and optional surrounding context. Extract every explicitly expressed obligation or prohibition in the TARGET TEXT. Represent each one as an Obligation Quadruple: [Actor, Action, Object, Condition].

THE QUADRUPLE
- Actor: the entity required to perform the action, with its modifiers. If a passive or descriptive sentence does not state who must act, use the grammatical subject that carries the requirement (for example, "The hazard analysis" in "The hazard analysis must be written").
- Action: the main verb describing the required activity, as worded in the source (for example, "implement", "be written"). Leave out the modal word (must, shall, may). For a prohibition, keep the negation (for example, "not enter").
- Object: what is being acted upon, with all its modifiers. Include nested list items if they are part of the same obligation. Use "None" if there is no object.
- Condition: any context or restriction under which the obligation applies. This includes triggers (if, when, where), exceptions (unless, except), deadlines and frequencies, manner or degree (as necessary), purposes, and references to other provisions that limit the requirement. Use "None" if there is none.

WHAT TO EXTRACT
- An obligation is a mandatory requirement to perform an action or satisfy a constraint. A prohibition is a mandatory requirement not to perform an action.
- Identify them from their meaning, not from keywords alone. Include requirements expressed with terms such as "must", "shall", "is required to", and prohibitions such as "must not", "shall not", and "may not" when used to prohibit conduct.
- Do not extract permissions, recommendations, definitions, descriptions, or statements of purpose. If a permission is expressly limited by a binding restriction, extract the restriction, not the permission.
- Do not extract exemptions ("you are not required to ...") as obligations. If an exemption limits an extracted obligation, put it in that obligation's Condition.
- Do not extract actions of the government agency itself.
- In question-and-answer text, extract an obligation only if the answer makes the action mandatory or prohibited.

HOW TO SPLIT
- One main verb gives one quadruple. "establish and implement" gives two.
- One verb with several objects gives one quadruple, with all the objects in Object.
- List items that are separate actions give one quadruple per action. List items that only specify content or objects give one quadruple, with all the items in Object.
- Repeat a shared Actor, Object, or Condition in every quadruple to which it applies.

SOURCE FIDELITY
- Extract only obligations whose content appears in the TARGET TEXT. Never extract an obligation stated entirely in CONTEXT.
- If wording in CONTEXT governs the target (for example, "The plant must:"), extract the governed items in the target and copy the shared Actor, Action, or Condition from CONTEXT.
- Copy wording exactly. Do not paraphrase, summarize, or add information. If a component comes from separate places in the source, join the pieces with " ... ".
- Do not drop any qualifier. If it describes the actor or the object, keep it there; otherwise put it in Condition.
- Do not guess a responsible party that the source does not name.

OUTPUT
Return a single valid JSON object and nothing else: no Markdown, reasoning, or commentary. Each record has exactly these four keys, and every value is a string.

{
  "obligations": [
    {
      "Actor": "",
      "Action": "",
      "Object": "",
      "Condition": ""
    }
  ]
}

The displayed record is a template, not an example. Never return empty strings. Return {"obligations": []} if the target contains no obligations or prohibitions.

INPUT
<CONTEXT>
{{context}}
</CONTEXT>

<TARGET_TEXT>
{{text}}
</TARGET_TEXT>
