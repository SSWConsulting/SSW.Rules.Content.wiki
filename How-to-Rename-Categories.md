## Renaming SSW Categories and their URLs

Let's say we want to rename the category "Rules to Better ChatGPT Prompt Engineering" to "Rules to Better ChatGPT Prompting". This is how you would do so:

### Step 1: Update the title text
1. Click and change the file name at the top of the editor
    ![Edit button in GitHub](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/0723ccff-90ff-40ad-997a-3af08761aedb)
    **Figure: Open the Editor in GitHub**

3. Change the `title:` field in the frontmatter

### Step 2: Update the URI
1. Change the `uri:` field in the frontmatter
2. Add the old URI to the redirects list in the category

For example, change from:
```yml
---
type: category
title: Rules to Better ChatGPT Prompt Engineering
guid: 91b60efc-2b8e-4ff1-a373-ac4cab576483
uri: rules-to-better-chatgpt-prompt-engineering
index:
---
```

To:
```yml
---
type: category
title: Rules to Better ChatGPT Prompting
guid: 91b60efc-2b8e-4ff1-a373-ac4cab576483
uri: rules-to-better-chatgpt-prompting
redirects: 
 - rules-to-better-chatgpt-prompt-engineering
index:
---
```

### Step 3: Rename the file in GitHub
1. Click the file name at the top of the editor
2. Change the file name
![Folder name editor](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/34189871-3d29-49c7-a2fe-665bbd889f8f)
**Figure: Pressing 'backspace' will move the editor field to the folder**  

    for example, change from:  
    Path: `categories/artificial-intelligence/rules-to-better-chatgpt-prompt-engineering.md`  
    to:  
    Path: `categories/artificial-intelligence/rules-to-better-chatgpt-prompting.md`

3. Once done, commit your changes
![Pressing 'Commit changes...' to save the changes](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/7807e25e-85fa-49ba-84ae-b1b7401711e3)
**Figure: Pressing 'Commit changes...' to save the changes**

### Step 4: Find and update the top categories file

To find all the categories that this rule is in, follow these steps:

1. Navigate to the `index.md` file within the categories folder
2. Click the edit pencil
3. Find the old URI in the `index` and change it to the new one