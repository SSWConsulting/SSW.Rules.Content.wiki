If the tina/main branch has been deleted, follow these steps to create a new one and set it up properly:

1. **Create a New Branch from `main`**  
   - Start by creating a new branch based on the `main` branch.  
   - You can name it `tina/content` or use another appropriate name.

2. **Copy the Migration Scripts**  
   - Switch to the `tina/migration-dev-content` branch.  
   - Locate the folder: `scripts/tina-migration`.  
   - Copy this entire folder.  
   - Switch back to your newly created branch and paste the folder into the same `scripts/` directory.

3. **Update Top Categories Frontmatter**  
   - In the terminal, run the following script:  
     ```bash
     python scripts/tina-migration/modify-top-categories-frontmatter.py
     ```  
   - This script updates the frontmatter for all top-level category files.

4. **Update Sub-Categories Frontmatter**  
   - Run the following script:  
     ```bash
     python scripts/tina-migration/modify-sub-categories-frontmatter.py
     ```  
   - This updates the frontmatter for all sub-category files.

5. **Convert Rule Files to MDX**  
   - Run the following script:  
     ```bash
     python scripts/tina-migration/convert-rule-md-to-mdx.py
     ```  
   - This converts all rule files from `.md` format to `.mdx`.

6. **Move the `/rules` Folder to `/public/uploads`**  
   - This ensures the static content is available for Tina to access properly.  
   - You can move the folder using the following command:  
     ```bash
     mv rules public/uploads/
     ```
7. **Generate `rule-to-categories.json` and `category-uri-title-map.json`**  
   - These files are needed for Tina to correctly map rules to categories and resolve category titles.  
   - Run the following script to generate them:  
     ```bash
     python scripts/tina-migration/build-rule-category-map.py
     ```

