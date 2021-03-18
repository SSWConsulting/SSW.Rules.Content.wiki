## Automated creation
**TODO: Describe the process**

## Manual creation

To create a rule manually, you will make the changes on your forked repository, and merge them back into the base SSW.Rules.Content repository. Follow these steps:

1. Go to your forked repository: {User}/SSW.Rules.Content. If you don't have a fork of the content repo, see **[Fork the repository (One time setup)](Fork-the-repository)**
2. Go to the 'rules' folder, and click Add a new file
3. Name your file '{rule uri}/index.md' (e.g, 'do-you-encourage-experimentation/index.md')
4. Edit the file by clicking the pencil symbol.
5. Copy the content of the [rule template](https://raw.githubusercontent.com/SSWConsulting/SSW.Rules.Content/main/template/rule.md) to this file.
6. Edit the frontmatter:
    - type: value must be set to 'rule'
    - archivedreason: must be deleted or be left empty, used only for an archived rule
    - title: the title of the rule as it will appear on the rule page
    - guid: unique identifier of the rule in CosmosDb
      - You can use [guidgen.com/](https://www.guidgen.com/) to get a guid
    - uri: uri of the rule
      - [Use dashes in your URLs](https://www.ssw.com.au/rules/use-dashes-in-urls)
      - [Make short and readable URLs](https://www.ssw.com.au/rules/create-friendly-short-urls)
    - created: creation date of the rule
      - **TODO: Add formatting for dates**
    - authors: used in the acknowledgment section
      - [How to add Acknowledgements](https://github.com/SSWConsulting/SSW.Rules.Content/wiki/Editing-rules)
    - related: list of related rules

See this frontmatter example:

```
---
type: rule
archivedreason: 
title: Accommodation - Do you know the best online accommodation websites?
guid: 8d59feea-03b4-4cfc-b26e-77b2655293d9
uri: accommodation---do-you-know-the-best-online-accommodation-websites
created: 2015-04-28T05:06:33.0000000Z
authors: []
related:
- do-you-create-an-online-itinerary
- do-you-check-if-your-qantas-flight-is-eligible-for-a-"bid-now"-upgrade
- do-you-know-how-to-get-the-most-out-of-your-credit-card
- do-you-check-your-boarding-pass
- do-you-take-advantage-of-business-rewards-programs

---
```
**Figure: Example or Rule frontmatter**

7. Add the text of your rule in [markdown](https://github.com/SSWConsulting/SSW.Rules.Content/wiki/Using-Markdown). You can use the tag `<!--endintro-->` to write a summary of your rule. What is written before this tag will be displayed on the category page when 'Show Blurb' is selected. For example:

```
Markdown shown in the blurb.

<!--endintro-->

Markdown not shown in the blurb
```
**Figure: The use of editintro**

8. Save your changes, see [Saving rules](https://github.com/SSWConsulting/SSW.Rules.Content/wiki/Saving-Rules)