# Check Images
"Check Images" is a GitHub Action designed to scan for all unused images within a rule. Over time, certain rules have images removed or renamed leading to a rule to accumulate a large number of unused or redundant images. This action helps identify and remove these unused images.

## Scanning all rules
To scan all rules
1. Go to **SSWConsulting | SSW.Rules.Content | Actions | Check-Images**
2. Press **Run workflow | Run workflow** ensuring the branch is set to "main"
    ![Screenshot 2023-07-04 at 14 12 52](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/1f771cf5-6601-4160-843a-d5316d6e5f7b)
3. Wait for scan to finish
    ![Screenshot 2023-07-04 at 14 14 48](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/b3cba668-b1d5-4f88-9c5f-3cf8200c31db)
4. Once finished, view the GitHub Action output via the "Summary" tab
    ![Screenshot 2023-07-04 at 14 35 38](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/9380ebfd-1533-45e1-9e1c-332387d9dee9)

## Scanning rules in PRs
The action is automatically run on all PRs. To view the outcome:
1. From the PR, navigate to **Checks | Check-Images**
    ![Screenshot 2023-07-04 at 14 16 39](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/b5231e96-5e64-4d73-b497-2182a5ba0fa8)
    ![Screenshot 2023-07-04 at 14 17 52](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/53bbb2c6-9337-472f-b62c-632c7bf6251c)
2. Once finished, view the GitHub Action output via the "Summary" tab
    ![Screenshot 2023-07-04 at 14 18 55](https://github.com/SSWConsulting/SSW.Rules.Content/assets/25432120/b0500c1e-c3f3-41dd-bfb9-bea560db81d2)



