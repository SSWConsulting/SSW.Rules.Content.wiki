## Renaming SSW Categories and their URLs

Let's say we want to rename the category "Rules to Better ChatGPT Prompt Engineering" to "Rules to Better ChatGPT Prompting". This is how you would do so:

### Step 1: Update the frontmatter fields
1. Open the category in GitHub and click the 'Edit' button
    <img alt="image" src="https://github.com/user-attachments/assets/a6c6e09e-3c50-4e5f-9010-e1b11b15efe9" />

    **Figure: Open the Editor in GitHub**

2. Change the `title:` field in the frontmatter
3. Change the `uri:` field in the frontmatter
4. Add the old URI to the `redirects:` list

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

### Step 2: Rename the file in GitHub
1. Click and change the file name at the top of the editor

<img alt="image" src="https://github.com/user-attachments/assets/e80d1b57-7fab-441c-8438-2d0d8a76a613" />

**Figure: Pressing 'backspace' will move the editor field to the folder**  

    For example, change from path:  
    `categories/artificial-intelligence/rules-to-better-chatgpt-prompt-engineering.mdx`  
    
    To:  
    `categories/artificial-intelligence/rules-to-better-chatgpt-prompting.mdx`

2. Once done, commit your changes as a normal PR

<img alt="image" src="https://github.com/user-attachments/assets/5b778cc0-6259-469c-888a-0168657adba3" />

**Figure: Pressing 'Commit changes...' to save the changes**


### Step 3: Find and update category path in the rule files

The category file’s frontmatter includes an index list of the rules in that category. Open each rule listed there and update its category reference.
For each rule file:
1. Click the edit pencil
2. In the frontmatter, find the categories: section
3. Replace the old category path with the new category path


### Step 4: Find and update category path in the top category file

To find the top category (E.g. Artificial Intelligence) the rule is in, then follow these steps:

1. Navigate to the `index.mdx` file within the categories folder
2. Click the edit pencil
3. Find the old URI in the `index` and change it to the new one
