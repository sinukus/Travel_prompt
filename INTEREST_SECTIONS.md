# Optional travel interest sections

Each topical section of the travel template must be independently selectable. An omitted section is not requested in the generated guide. Defaults should provide a useful general travel guide without requiring a questionnaire. Essential legal, health, and personal safety warnings relevant to the destination remain available regardless of selections.

## Section behavior

- Provide an `include`/`exclude` choice for **every** topical section, including accommodation, transport, food, nightlife, culture, sightseeing, language, accessibility, connectivity, budget, alcohol, tobacco/smoking, recreational drugs, and sexuality/LGBTQ+ information, as well as any other sections present in the canonical template.
- Preserve existing question wording and information when reorganizing; do not silently delete content.
- Keep selections independent: choosing nightlife does not automatically enable alcohol or sexuality topics, for example.
- An omitted section should not appear as an empty heading in the output.
- Maintain a short default selection and allow explicit opt-in for sensitive or specialized topics.

## Sexuality & LGBTQ+ information (optional)

Consolidate all sexuality-related questions previously distributed among other sections here, without duplication:

- Local laws and enforcement affecting sexual activity, dating, LGBTQ+ travelers, and gender expression.
- Social attitudes, discretion, public displays of affection, and cultural expectations.
- Personal safety, discrimination, harassment, scams, and practical precautions.
- Dating culture, venues, and community resources where appropriate.
- Sexual health services and relevant travel considerations.

Present legal and safety information factually, without assumptions about a traveler's identity, orientation, or activities. Avoid implying that an entire destination is uniformly safe or unsafe. Distinguish law from observed practice and verify changing information.

## Migration requirement

When the canonical travel prompt is edited, move existing sexuality-related questions into this one optional section and make **all** original topical sections independently selectable. This document is the behavior specification; it is not a substitute for modifying the original prompt.
