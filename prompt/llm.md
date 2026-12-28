# Legal Obligation Extraction — Prompt v0.4 (Zero-shot)

TASK

Given a target regulatory excerpt and optional
surrounding context, extract every explicitly
expressed obligation or prohibition in the TARGET TEXT.

Represent each as a quadruple:
[Actor, Action, Object, Condition].


FIELD DEFINITIONS

- Actor:
  The explicitly stated duty bearer, including relevant
  modifiers. If no duty bearer is explicitly specified,
  use the grammatical subject to which the requirement
  applies. If neither is available, use "None".
  Do not infer an unstated duty bearer.

- Action:
  The verb or verb phrase expressing the required or
  prohibited activity or state. Omit affirmative
  obligation markers such as "must" and "shall" while
  preserving the substantive action, including negation
  and necessary complements. Where a prohibition cannot
  be represented by verbatim wording after removing the
  modal expression, retain the original prohibitive
  expression.

- Object:
  The entity or content targeted by the action,
  including its relevant modifiers and nested list items.
  Use "None" if no object is present.

- Condition:
  The circumstances or constraints governing the
  obligation, including triggers, exceptions, deadlines,
  frequencies, manner, degree, purpose, and relevant
  cross-references. Use "None" if none are present.


IDENTIFICATION RULES

- Extract mandatory requirements to perform an action
  or satisfy a constraint, and prohibitions against conduct.

- Identify obligations and prohibitions by meaning
  rather than keywords alone. Do not extract mere
  permissions, recommendations, definitions,
  descriptions, or standalone statements of purpose.

- If a permission contains a binding restriction,
  extract the restriction while retaining its original
  wording and scope.

- Do not treat exemptions as independent obligations
  or prohibitions. Preserve an exemption in the
  Condition of every extracted obligation that it limits.

- Do not extract obligations imposed solely on
  government agencies themselves. Retain agency-related
  wording when it qualifies an obligation imposed on
  a regulated party.

- In question-and-answer text, extract a requirement
  only when the answer expresses a mandatory or
  prohibited action.


SEGMENTATION RULES

- Extract one quadruple for each independently
  mandatory or prohibited action or state.

- Split coordinated actions when each is independently
  required or prohibited. Do not split alternative
  actions into separate mandatory requirements when
  they are alternative ways of satisfying one obligation.

- Keep multiple objects of the same action together
  in one Object field, preserving their logical
  relationships.

- For enumerated lists, separate independently required
  actions, but keep items specifying the content or
  objects of a single requirement together.

- Do not extract subordinate actions appearing only
  in conditions, exceptions, purposes, or modifiers
  as independent obligations.

- Repeat shared components in every quadruple to
  which they apply.


SOURCE FIDELITY

- Extract only obligations with substantive content
  in TARGET TEXT. Do not extract obligations stated
  entirely in CONTEXT.

- Use CONTEXT to interpret the target and recover
  explicit shared components from governing clauses,
  such as a preamble that governs a list in the target.

- Copy source wording verbatim; do not paraphrase,
  summarize, or introduce information not stated in
  the provided text. If a field requires noncontiguous
  source spans, preserve their original order and
  join them with " ... ".

- Preserve all legally relevant qualifiers. Keep actor
  and object modifiers in their respective fields;
  retain action complements and place other applicable
  restrictions in Condition.

- Preserve negation, quantifiers, conjunctions,
  disjunctions, exceptions, and the scope of restrictions.
  Do not turn alternative requirements into simultaneous
  ones or conditional requirements into unconditional ones.


OUTPUT

Return a single valid JSON object and nothing else.
Each record must contain exactly four keys, with all
values represented as strings. Use "None" for an absent
component; never use empty strings.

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

The displayed record is a template, not an extraction
example. Return {"obligations": []} when no obligation
or prohibition appears in the target.


INPUT

<CONTEXT>
{{context}}
</CONTEXT>

<TARGET_TEXT>
{{text}}
</TARGET_TEXT>
