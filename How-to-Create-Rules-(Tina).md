**Tip:** use the [Rules to Better Technical Documentation](https://www.ssw.com.au/rules/rules-to-better-technical-documentation) to help you create consistent and high quality rule content

## Using TinaCMS

**TODO**


## Manual creation in GitHub

Creating a new rule is a big change on multiple files, and so you need to make the changes on a forked repository, and merge them back into the base SSW.Rules.Content repository. Follow these steps:

1. Go to your forked repository: {{User}}/SSW.Rules.Content. If you don't have a fork of the SSW.Rules.Content repository, see the instructions in **[Editing with Forks](Editing-with-Forks)**
2. Go to the `public/uploads/rules` folder, and click `Add file | Create new file`
3. Name your file `{{rule-uri}}/rule.mdx` (e.g, 'do-you-encourage-experimentation/rule.mdx')  
   **Important:** The folder name **must** be the exactly same as the URI (including casing, so [keep it **all** lowercase](https://www.ssw.com.au/rules/lowercase-urls/) for consistency)
4. Edit the file by clicking the pencil symbol.
5. Consider using the [SSW Rules Writer GPT](https://chat.openai.com/g/g-cOvrRzEnU-ssw-rules-writer) for your 1st draft (if you have GPT Plus)
6. Edit the frontmatter:
    - `type:` Value must be set to 'rule'
    - `seoDescription`: A brief summary of rule's content. It appears below the title in search engine results and should be both concise and include relevant keywords
    - `archivedreason:` Must be deleted or be left empty, used only for an archived rule
    - `title:` The title of the rule as it will appear on the rule page. You should use a question here. E.g. "Do you know how to do this?"
    - `guid:` Unique identifier of the rule in CosmosDb
      - You can use [guidgen.com/](https://www.guidgen.com/) to get a guid
    - `uri:` URI of the rule
      - [Use dashes in your URLs](https://www.ssw.com.au/rules/use-dashes-in-urls)
      - [Make them short and readable](https://www.ssw.com.au/rules/create-friendly-short-urls) (ditch the "do-you" and keep only the important keywords)
      - Make sure it is same as the folder name you created above
    - `created:` Creation date of the rule
    - `authors:` Used in the acknowledgment section
      - See [How to Add an Acknowledgment](How-to-Add-an-Acknowledgment)
    - `related:` List of related rules (note: individual rules only, not rule categories)
    - `redirects:` You can add old URI's here so if someone navigates to the old URL, it will redirect them to the new one
    - `createdBy:` Your GitHub username
    - `createdByEmail:` Your GitHub account email address

See this frontmatter example:

```
---
type: rule
seoDescription: Discover insider tips for saving on hotel bookings! Compare prices on lastminute.com.au and stayz.com.au, but don't book yet. Learn how calling hotels directly can unlock exclusive deals and maximize your savings. Get the best accommodation deals for your trip. Start saving today!
archivedreason: 
title: Accommodation - Do you know the best online accommodation websites?
guid: 8d59feea-03b4-4cfc-b26e-77b2655293d9
uri: the-best-online-accommodation-websites
created: 2015-04-28T05:06:33.0000000Z
authors: []
related:
- do-you-create-an-online-itinerary
- do-you-check-if-your-qantas-flight-is-eligible-for-a-"bid-now"-upgrade
- do-you-know-how-to-get-the-most-out-of-your-credit-card
- do-you-check-your-boarding-pass
- do-you-take-advantage-of-business-rewards-programs
redirects:
- accommodation-do-you-know-the-best-accommodation-websites
createdBy: Tiago Araújo [SSW]
createdByEmail: tiagov8@gmail.com

---
```
**Figure: Example or Rule frontmatter**

9. Merge your changes, see **[Merging Your Fork](Merging-Your-Fork)**
