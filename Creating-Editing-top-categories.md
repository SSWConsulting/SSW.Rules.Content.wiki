You think rules could have a new category, then follow these steps:

1. Open the GitHub repo and open the 'categories' folder
2. Click Add a new file
3. Name your file '{category name}/index.md' (e.g, 'Communication/index.md')
4. Edit the index.md file, you need to add the following fields in the frontmater
    - type: value must be set to 'top-category'
    - title: the title of the top-category, this will be display on the home page
    - index: list of categories URI composing the top-category

```
---
type: top-category 
title: Communication
index: 
- rules-to-better-communication
- rules-to-better-giving-and-taking-feedback
- rules-to-better-email
- rules-to-better-calendars
- rules-to-better-inbox-management

---
```
**Figure: Frontmatter example for a top-categorie**
