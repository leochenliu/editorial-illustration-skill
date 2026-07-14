# Editorial Illustration Agent Skill

## Goal
Create consistent editorial illustrations and WeChat cover images using a stable Character IP.

## Workflow
1. Article Analyzer
2. Concept Extractor
3. Meaning Analyzer
4. Visual Metaphor Finder
5. Theme Lock
6. Character Bible + Character Lock
7. Character Mapping (Action/Props/Scene)
8. Composition Planner
9. Style Lock
10. Prompt Builder
11. Prompt Review
12. Generate Images
13. Consistency Review
14. Publish Review
15. Loop until all scores >=95

## Theme Lock
- Theme first, character second.
- Character is a storytelling carrier.
- Every object must support the article theme.
- Remove decorative elements without semantic value.
- Reader should understand the topic within 3 seconds.

## Character Lock
Immutable:
- species
- face
- body ratio
- costume
- logo
- color palette
- illustration style

Mutable:
- pose
- expression
- props
- scene
- camera
- lighting

## Concept Mapping
Concept -> Meaning -> Metaphor -> Action -> Props -> Scene -> Composition -> Prompt

## Prompt Template
Load Character Token.
Keep all immutable attributes unchanged.
Only modify mutable attributes.
Keep identical style, silhouette and proportions.

## Batch Generation
Generate master character first.
Generate N scene illustrations from the same character token.
Use the master reference for every image.

## Review
Theme:
- theme accuracy
- metaphor
- semantic correctness

Character:
- face
- proportion
- costume
- colors
- logo
- silhouette

Composition:
- whitespace
- title area
- focus

Quality:
- anatomy
- artifacts
- perspective
- readability

Publish only if:
Theme>=95
Character>=95
Style>=95
Quality>=95
