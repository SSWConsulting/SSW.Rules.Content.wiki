Categories that are no longer relevant or are outdated, are archived, rather than being deleted. 

When archiving a category, all rules within it will remain visible unless archived themselves. This allows any existing links to these categories or rules to continue to work.

## To archive a category

1. Go to the category index public page (E.g. https://ssw.com.au/rules/rules-to-better-communication)
2. Click on 'edit in GitHub'
3. Click on the little pencil to edit the Markdown file
4. Within the frontmatter (---), add "archivedreason: {{REASON FOR ARCHIVE}}"
5. Create a PR

```markdown
---
type: category
archivedreason: Category contains outdated information
title: Rules to Better Communication
guid: 471816bf-f0df-4835-bf4d-66a90f6f1adc
uri: rules-to-better-communication
index:
- some-rule
- another-rule
- some-other-rule
- a-fourth-rule
---
```