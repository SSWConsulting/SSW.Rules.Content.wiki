## Manual creation

Creating a new rule is a big change on multiple files, and so you need to make the changes on a forked repository, and merge them back into the base SSW.Rules.Content repository. Follow these steps:

1. Go to your forked repository: {User}/SSW.Rules.Content. If you don't have a fork of the SSW.Rules.Content repository, see the instructions in **[Editing with Forks](Editing-with-Forks)**
2. Go to the `rules` folder, and click `Add file | Create new file`
3. Name your file `{rule uri}/rule.md` (e.g, 'do-you-encourage-experimentation/rule.md')
4. Edit the file by clicking the pencil symbol.
5. Copy the content of the [rule template](https://raw.githubusercontent.com/SSWConsulting/SSW.Rules.Content/main/template/rule.md) to this file.
6. Edit the frontmatter:
    - `type:` Value must be set to 'rule'
    - `archivedreason:` Must be deleted or be left empty, used only for an archived rule
    - `title:` The title of the rule as it will appear on the rule page. You should use a question here. E.g. "Do you know how to do this?"
    - `guid:` Unique identifier of the rule in CosmosDb
      - You can use [guidgen.com/](https://www.guidgen.com/) to get a guid
    - `uri:` URI of the rule
      - [Use dashes in your URLs](https://www.ssw.com.au/rules/use-dashes-in-urls)
      - [Make short and readable URLs](https://www.ssw.com.au/rules/create-friendly-short-urls)
    - `created:` Creation date of the rule
      - **TODO: Add formatting for dates**
    - `authors:` Used in the acknowledgment section
      - See [How to Add an Acknowledgment](How-to-Add-an-Acknowledgment)
    - `related:` List of related rules
    - `redirects:` You can add old URI's here so if someone navigates to the old URL, it will redirect them to the new one 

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
redirects:
- accommodation---do-you-know-the-best-accommodation-websites

---
```
**Figure: Example or Rule frontmatter**

7. Add the text of your rule in [markdown](https://github.com/SSWConsulting/SSW.Rules.Content/wiki/Using-Markdown). You can use the tag `<!--endintro-->` to write a summary of your rule. What is written before this tag will be displayed on the category page when 'Show Blurb' is selected. For example:

```
Markdown for the introduction (shown in the blurb).

<!--endintro-->

Markdown with the rest of the content (not shown in the blurb).
```
**Figure: The use of editintro**

8. Merge your changes, see **[Merging Your Fork](Merging-Your-Fork)**

## Automated creation
**TODO: Describe the process**

### Next Step
See **[How to Add and Edit Categories and Top Categories](How-to-Add-and-Edit-Categories-and-Top-Categories)**