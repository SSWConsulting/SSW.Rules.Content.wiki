# Make Changes via TinaCMS UI

### Add a new category

1. Go to [SSW Rules](https://www.ssw.com.au/rules/)
2. Click the 'New Rule' button.

<img alt="image" src="https://github.com/user-attachments/assets/94075d77-2d97-4d4d-9f9c-ee0d93f34e91" />

**Figure: New Rule button.**

3. Open the Category collection, you will see a list of top_categories

<img alt="image" src="https://github.com/user-attachments/assets/6f284358-6cc3-4ce9-9a60-ffcfd1a306f4" />

4. Select the top category where you want to create or edit a category

5. Click "Create New" | Category

<img alt="image" src="https://github.com/user-attachments/assets/09322c3e-64c4-4644-bb3b-e4afd9da0d75" />


6. Fill out the form with these fields:
    - `title:` the title of the category, this will be display on the home page and the category page
    - `rules (index):` A list of URIs of the rules composing the category
    - `uri:` same as the name of the file without the .mdx extension
      - [Use dashes in your URLs](https://www.ssw.com.au/rules/use-dashes-in-urls)
      - [Make short and readable URLs](https://www.ssw.com.au/rules/create-friendly-short-urls)
    - `guid:` a unique guid used to identify the category in the Cosmos DB
      - You can use [guidgen.com/](https://www.guidgen.com/) to get a guid
    - `experts:` An optional redirect to the SSW People page with a certain tag, e.g. https://www.ssw.com.au/people/?skill={{skill}}
    - `consulting:` An optional redirect to a consulting page, e.g. https://www.ssw.com.au/consulting/{{consulting-page}}
    - `redirects:` You can add old URI's here so if someone navigates to the old URL, it will redirect them to the new one

7. Click Save when you’re done

8. If you created a new category, don’t forget to add it to a Top Category


### Reorder an existing category

1. Open the Category collection, you will see a list of top_categories

<img alt="image" src="https://github.com/user-attachments/assets/6f284358-6cc3-4ce9-9a60-ffcfd1a306f4" />

2. Select the top category you want to reorder

3. Find the file named index

<img alt="image" src="https://github.com/user-attachments/assets/d3640c6d-f9fc-47e4-bd5c-7ae470c1c8a2" />

4. Drag items in the list to change their order

<img alt="image" src="https://github.com/user-attachments/assets/aa7e5530-fa55-41c3-8707-b190b72088f8" />

5. Click Save to apply your changes



# Make changes via GitHub

## Categories

It is useful to group rules into categories, for better perusal!

### Add a rule to an existing category 

Follow these steps:

1. Go to the category index public page (E.g. https://ssw.com.au/rules/rules-to-better-communication)
2. Click on 'edit in GitHub'
3. Click on the little pencil to edit the Markdown file
4. Add a new rule URI to the "index" list, in the desired position 

### Reorder an existing category

Follow the same steps 1-3 above, then update the list order by moving items around as needed.

```markdown
---
type: category
title: Rules to Better Communication
guid: 471816bf-f0df-4835-bf4d-66a90f6f1adc
uri: rules-to-better-communication
experts: https://www.ssw.com.au/people/?skill=Scrum
consulting: https://www.ssw.com.au/consulting/scrum
index:
- some-rule
- another-rule
- some-other-rule
- a-fourth-rule
---
This is a summary for the category
```

### Add a new category
If you think SSW.Rules need a whole new category for one or more rule, follow these steps to create it:

1. Go to your forked repository.
2. Decide on which Top Category your Category should belong to.
3. Open the `categories/{top-category name}` (e.g. categories/Communication) folder.
4. Click `Add file | Create new file`
5. Name your file `{category name}.mdx` (e.g. 'rules-to-better-communication.mdx').
6. In the your `{category name}.mdx` file, you need to add the following fields in the frontmatter
    - `type:` value must be set to 'category'
    - `title:` the title of the category, this will be display on the home page and the category page
    - `index:` A markdown list of URIs of the rules composing the category
    - `uri:` same as the name of the file without the .mdx extension
      - [Use dashes in your URLs](https://www.ssw.com.au/rules/use-dashes-in-urls)
      - [Make short and readable URLs](https://www.ssw.com.au/rules/create-friendly-short-urls)
    - `guid:` a unique guid used to identify the category in the Cosmos DB
      - You can use [guidgen.com/](https://www.guidgen.com/) to get a guid
    - `experts:` An optional redirect to the SSW People page with a certain tag, e.g. https://www.ssw.com.au/people/?skill={{skill}}
    - `consulting:` An optional redirect to a consulting page, e.g. https://www.ssw.com.au/consulting/{{consulting-page}}
7. You can also add a summary for the category after the frontmatter.
8. **Important:** In the index.mdx file of the top category, add your category URI to the list of categories under `index:`

Frontmatter and summary example:

```markdown
---
_template: category
type: category
title: Rules to Better Communication
guid: 471816bf-f0df-4835-bf4d-66a90f6f1adc
uri: rules-to-better-communication
index:
  - rule: public/uploads/rules/follow-up-effectively/rule.mdx
  - rule: public/uploads/rules/keep-tasks-handy-for-calls/rule.mdx
  - rule: public/uploads/rules/tool-for-facilitating-real-time-collaboration/rule.mdx
  - rule: public/uploads/rules/collaborate-across-timezones/rule.mdx
---
This is a summary for the category
```
**Figure: Frontmatter example for a category**

**Tip: Don't add a new line after the front matter as this has caused issues in the past.**

### Edit a category 
If you need to edit a category, follow these steps:
1. Go to your forked repository.
2. Find the category you want to edit under `categories | {your category's top-category} | {your category}.mdx`
2. Click on the pencil button.
3. Make the changes you want.
4. Merge your changes, see **[Merging Your Fork](Merging-Your-Fork)**

For the SSW.Rules markdown syntax, read the [sample page](https://www.ssw.com.au/rules/rule)

**WARNING: Do not leave categories empty.**

---

## Top Categories

A top category is a group of categories that are related!

### Add a top-category

If you think rules could have a new top-category, follow these steps:

1. Go to your forked repository
2. Open the `categories` folder
2. Click `Add file | Create new file`
3. Name your file `{top-category name}/index.mdx` (e.g, 'software-development/index.mdx')
4. Edit the `index.mdx file`, and add the following fields in the frontmatter
    - `_template:` value must be set to `top-category`
    - `type:` value must be set to `top-category`
    - `title:` the title of the top-category, this will be display on the home page (e.g Software Development)
    - `uri:` the URI for the new category (e.g. software-development)
    - `index:` A markdown list of categories URI composing the top-category

#### Example top category:

```markdown
---
_template: top_category
type: top-category
title: Client Engagement
uri: client-engagement
index:
  - category: categories/client-engagement/rules-to-better-specification-reviews.mdx
  - category: categories/client-engagement/rules-to-better-proposals.mdx
  - category: categories/client-engagement/rules-to-better-sales.mdx
  - category: categories/client-engagement/rules-to-better-account-management.mdx
  - category: categories/client-engagement/rules-to-better-software-consultants-dealing-with-clients.mdx
  - category: categories/client-engagement/rules-to-better-software-consultants-working-in-a-team.mdx
  - category: categories/client-engagement/rules-to-better-software-consultants-happy-clients.mdx
  - category: categories/client-engagement/rules-to-better-tenders.mdx
---
```
**Figure: Frontmatter example for a top-category**

### Edit a top-category

To edit a top-category, follow these steps:

1. Go to your forked repository
2. Open the folder `categories | {top-category name}`
3. Open the `index.mdx` file
4. Click on the pencil to edit
5. Make the changes you want
6. Merge your changes, see **[Merging Your Fork](Merging-Your-Fork)**