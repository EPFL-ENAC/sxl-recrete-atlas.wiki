# Deploy new versions

## First, and to test your modification : Commit in 'dev' branch to deploy in test
**1. Go in 'dev' branch**

<img width="634" alt="Screenshot 2024-06-06 at 09 36 47" src="https://github.com/EPFL-ENAC/sxl-recrete-atlas/assets/18381609/c9e3ac9a-e7ac-4f6a-9716-5c757b819936">



**2. Naviguate to your file, and make your edits**
<img width="1223" alt="Screenshot 2024-06-06 at 09 37 11" src="https://github.com/EPFL-ENAC/sxl-recrete-atlas/assets/18381609/193c45ef-03fc-4bb5-a724-142d3eb4ef27">



**3. Commit changes**

Use commit messages conventions based on [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
* New features : `feat(scope): details`
* Big fixes : `fix(scope): details`


<img width="979" alt="Screenshot 2024-06-06 at 09 38 09" src="https://github.com/EPFL-ENAC/sxl-recrete-atlas/assets/18381609/b7e50069-c42e-40f5-a0d4-1ca7efe3e6ee" width="100"/>


You can check in GitHub actions that the deployment is under progress. 
After 5mins, you should see your changes onto [concrete-reuse-test.epfl.ch](concrete-reuse-test.epfl.ch)


## Then, Commit in 'main' branch to deploy in production
1. Go in 'main' branch

2. Naviguate to your file, and make your edits

3. Commit changes

Use commit messages conventions based on [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)
* New features : `feat(scope): details`
* Big fixes : `fix(scope): details`

4. A developer must validate the Pull Request (Your commit will automatically create a PR available [here](https://github.com/EPFL-ENAC/sxl-recrete-atlas/pulls) )
Then, you should see your changes onto [concrete-reuse.epfl.ch](concrete-reuse.epfl.ch)
