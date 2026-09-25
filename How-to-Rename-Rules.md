## Renaming SSW Rules and their URLs

<img width="1172" alt="Video: How to rename a rule" src="https://user-images.githubusercontent.com/12601228/162842658-f31d604c-5bb9-4f80-a5a1-d431a9ba41c8.png">

**[Video: How to rename an SSW Rule?](https://youtu.be/EuV8EVeR9OU )** 

### Step 1: Update the title text

1. Change the `title:` field in the frontmatter

### Step 2: Update the URI + Add the redirect from old URI

1. Change the `uri:` field in the frontmatter
2. Add the old URI to the `redirects:` list in the rule

For example, this rule was changed from:

Path: `public/uploads/rules/accommodation---do-you-know-the-best-online-accommodation-websites/rule.mdx`
```yml
---
type: rule
title: Accommodation - Do you know the best online accommodation websites?
guid: 8d59feea-03b4-4cfc-b26e-77b2655293d9
uri: accommodation---do-you-know-the-best-online-accommodation-websites
redirects: []
---
```

To:

Path: `public/uploads/rules/the-best-accommodation-websites/rule.mdx`
```yml
---
type: rule
title: Accommodation - Do you know the best online accommodation websites?
guid: 8d59feea-03b4-4cfc-b26e-77b2655293d9
uri: the-best-accommodation-websites
redirects: 
 - accommodation---do-you-know-the-best-online-accommodation-websites
---
```

### Step 3: Rename the folder in GitHub

Rename the rule's folder to be the same as the new URI 

1. Open the rule in GitHub
2. Click the 'Edit' button

<img alt="image" src="https://github.com/user-attachments/assets/8bf475bf-b5cf-42c2-8fa0-06da90b80c2c" />

**Figure: Open the Editor in GitHub**

3. Click the file name at the top of the editor
4. Move the cursor to the start of this field

<img alt="image" src="https://github.com/user-attachments/assets/2e21851d-b5ed-48e3-b225-e1d2050ad091" />

**Figure: Place your cursor in the file editor**

5. Press 'backspace' on your keyboard to open the editor field for the folder name
6. Change the folder name

<img alt="image" src="https://github.com/user-attachments/assets/d2ed4cb8-ad51-49e6-8774-05171eb5c95f" />

**Figure: Pressing 'backspace' will move the editor field to the folder**

7. Press '/' on your keyboard to navigate back to the file name
8. Ensure the file name is the same as before (usually 'rule.mdx')

<img alt="image" src="https://github.com/user-attachments/assets/fbd3a9f2-6321-412f-a05b-02a2ced83c32" />

**Figure: Press '/' and make sure the file name is correct**

9. Save your changes at the bottom of the page as you would with any other change

### Step 4: Find and update rules' categories

To find all the categories that this rule is in, follow these steps:

1. Navigate to the rule on ssw.com.au/rules
2. Click on the category in the breadcrumb

<img alt="image" src="https://github.com/user-attachments/assets/56dc1290-cb49-4fed-b108-2d8228b8fe78" />

3. In the category, click the github button in the top right. You will be navigated to the category file in GitHub
4. Open the same file in your fork of the repository
5. Click the edit pencil
6. Find the old URI in the `index` and change it to the new one
7. If there is more than one category in the breadcrumb like [this](https://www.ssw.com.au/rules/8-steps-to-scrum) in step 2, repeat steps 2 - 6 for each category
8. Search the repository for the old URI and update every other match, such as other rules' `related:` entries and image paths (`/uploads/rules/<old-uri>/...`). When you're done, the only match left is the `redirects:` entry from Step 2:

   ```bash
   git grep -n "<old-uri>"
   ```

### Step 5: Deploy SSW.Rules so the redirect starts working

Merging your pull request does not deploy the whole site. The new URL shows up soon after merge, but the redirect from the old URL only starts working after the next production deploy of [SSW.Rules](https://github.com/SSWConsulting/SSW.Rules). Until then, the old URL keeps showing the old version of the rule.

Production deploys run automatically every day at 06:00 UTC (4pm AEST, 5pm AEDT). If the old URL needs to redirect sooner, run the deploy yourself (needs write access to SSW.Rules):

1. Open [Actions | Scheduled Production Deploy](https://github.com/SSWConsulting/SSW.Rules/actions/workflows/scheduled-production-deploy.yml) in SSW.Rules
2. Click **Run workflow** | **Run workflow**

   Or, from a terminal:

   ```bash
   gh workflow run scheduled-production-deploy.yml -R SSWConsulting/SSW.Rules
   ```

3. Wait for the **Deploy Application to Azure Web App (Container)** run it starts to finish (about 40 minutes)
4. Open the old URL and check that it redirects to the new one

If you can't run the deploy, say so in your pull request so the reviewer knows the old URL won't redirect until the next daily deploy.

[SSW.Rules#2722](https://github.com/SSWConsulting/SSW.Rules/issues/2722) tracks removing the need for this step.
