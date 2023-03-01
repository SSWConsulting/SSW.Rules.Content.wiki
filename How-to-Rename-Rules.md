## Renaming Rules


<img width="1172" alt="Video: How to rename a rule" src="https://user-images.githubusercontent.com/12601228/162842658-f31d604c-5bb9-4f80-a5a1-d431a9ba41c8.png">

**[Video: How to rename an SSW Rule?](https://youtu.be/EuV8EVeR9OU )** 

### Step 1: Update the title text

1. Change the `title:` field in the frontmatter

### Step 2: Update the URI

When you change a rule's URI, there are 4 important steps: 

1. Change the `uri:` field in the frontmatter
2. Add the old URI to the redirects list in the rule
3. Rename the rule's folder to be the same as the new URI 
4. Find the URI in the rule's category and update it

For example, this rule was changed from 

Path: `rules/accommodation---do-you-know-the-best-online-accommodation-websites/rule.md`
```yml
---
type: rule
archivedreason: 
title: Accommodation - Do you know the best online accommodation websites?
guid: 8d59feea-03b4-4cfc-b26e-77b2655293d9
uri: accommodation---do-you-know-the-best-online-accommodation-websites
created: 2015-04-28T05:06:33.0000000Z
authors: []
related: []
redirects: []
---
```

To:

Path: `rules/do-you-know-the-best-accommodation-websites/rule.md`
```yml
---
type: rule
archivedreason: 
title: Accommodation - Do you know the best online accommodation websites?
guid: 8d59feea-03b4-4cfc-b26e-77b2655293d9
uri: do-you-know-the-best-accommodation-websites
created: 2015-04-28T05:06:33.0000000Z
authors: []
related: []
redirects: 
 - accommodation---do-you-know-the-best-online-accommodation-websites
---
```

### Step 3: Rename the folder in GitHub

1. Open the rule in GitHub
2. Click the 'Edit' button

![Edit button in GitHub](https://github.com/SSWConsulting/SSW.Rules.Content/blob/main/_docs/images/renameFolder1.jpg)
**Figure: Open the Editor in GitHub**

3. Click the file name at the top of the editor
4. Move the cursor to the start of this field

![File name editor](https://github.com/SSWConsulting/SSW.Rules.Content/blob/main/_docs/images/renameFolder2.jpg)
**Figure: Place your cursor in the file editor**

5. Press 'backspace' on your keyboard to open the editor field for the folder name
6. Change the folder name

![Folder name editor](https://github.com/SSWConsulting/SSW.Rules.Content/blob/main/_docs/images/renameFolder3.jpg)
**Figure: Pressing 'backspace' will move the editor field to the folder**

7. Press '/' on your keyboard to navigate back to the file name
8. Ensure the file name is the same as before (usually 'rule.md'

![Changed folder name](https://github.com/SSWConsulting/SSW.Rules.Content/blob/main/_docs/images/renameFolder4.jpg)
**Figure: Press '/' and make sure the file name is correct**

9. Save your changes at the bottom of the page as you would with any other change

### Step 4: Find and update rules' categories

To find all the categories that this rule is in, follow these steps:

1. Navigate to the rule on ssw.com.au/rules
2. Click on the category in the breadcrumb
![](https://i.ibb.co/zG7qStb/screenshot-10.png)

3. In the category, click the edit button in the top right. You will be navigated to the category file in GitHub
4. Open the same file in your fork of the repository
5. Click the edit pencil
6. Find the old URI in the `index` and change it to the new one
7. If there is more than one category in the breadcrumb like [this](https://www.ssw.com.au/rules/8-steps-to-scrum) in step 2, repeat steps 2 - 6 for each category

### Next Step
See **[How to Create Rules](How-to-Create-Rules)**