## Note ##
- Developer must test on at least 3 browsers (IE11, Chrome & Firefox)

## Forking
Forks can be created in Bitbucket's user interface. Here are the steps to start using your own fork

1. Create fork in Bitbucket UI
2. Clone the forked repository: **git clone https://{USERNAME}@bitbucket.org/{USERNAME}/{PROJECT}.git .**
3. Make sure the origin points to your own fork: **git remote -v**
4. You must also add repo alias (called upstream) for the main repository: **git remote add upstream https://{USERNAME}@bitbucket.org/managementevents/{PROJECT}.git**
5. Make sure you have both origin and upstream in place: **git remote -v**

After this you can checkout branches either from origin (your fork) or from upstream (main line repository).

### Tips

If you need to access to a colleagues repository you add that repo to your config as well:

*git remote add {COLLEAGUE_NAME} https://{USERNAME}@bitbucket.org/{COLLEAGUE_NAME}/{PROJECT}.git*

or use ssh

git remote add {COLLEAGUE_NAME} git@bitbucket.org:{COLLEAGUE_NAME}/needseeker-marketing-platform.git

#Using branches

Developer **MUST** create branch for each user story, bugfix or hotfix. Feature branches are always created from **develop** branch. Feature branches must be created to both origin and upstream branches. The naming convention is as follows:

**{TYPE}-{ID}-{description}**

    {TYPE} = STORY/BUGFIX/HOTFIX/TASK
    {ID} = The id of the entity in Target Process
    {description} = Short description, e.g. the subject of the entity in Target Process


# Complete a user story (or bugfix)


1. **TARGETPROCESS**: Assign the user story (US) and a task under the user story to you and set state to "In development". In case you are fixing a bug that was found in the testing phase, add the next release version to "Release" in TP if it's not already added.

2. **SHELL**: Sync your fork's (origin) develop with the upstream develop to get the newest codes. (*Note A*)

        git checkout developement
        git pull upstream developement

3. **SHELL**: Create a feature branch (FB) to origin and publish it to upstream in order to be used by other developers. (*Note B*)

        git checkout -b STORY-1234-small-description upstream/developement
        git push upstream STORY-1234-small-description
        git fetch upstream

4. **TARGETPROCESS**: Assign US's task(s) to you and set task state(s) to "In development".

5. **SHELL**: Code. And make sure your code passes all the tests.
        
        cd tests
        codecept run

6. **SHELL**: Commit and publish your new codes.

        git commit -am "TASK-2345 small description"
        git push origin STORY-1234-small-description

7. **TARGETPROCESS**: Set task's state to "Done".

8. **BITBUCKET**: To resolve conflicts proactively sync upstream's FB with upstream's development by creating a PR from upstream development to upstream FB and merge them right away.

9. **BITBUCKET**: Create a pull request (PR) from the origin's FB to upstream's FB and add two reviewers - one from your own team and one from other team (**Juuso for now**). (*Note C*)
The PR will be prefixed by [WIP] if you just want to have your own team's leader review. Once it's done, he/you will remove [WIP] and add Juuso as reviewer only then.

10. Wait for the code reviews (CR) which should happen in a "half day". If not, beat the reviewers. (*Note D*)

11. **SHELL**: Fix and commit codes according to the CR comments.

         git commit -am "CR-FIX ..."
         git push origin STORY-1234-small-description

12. **BITBUCKET**: Communicate reviewers when you have fixed and commented everything that you are going to. Leave a comment to the PR, for example.

13. Wait for the second round of the CR. Then fix the codes again. Third round etc.

14. **BITBUCKET**: When the PR is approved by the reviewers, merge it.

15. **BITBUCKET**: Create a new PR from upstream's FB to upstream's development branch. Add same reviewers as in step 10. (*Note E, F*)

16. Another CR round. See steps 10-14. In case you have to resolve conflicts or CR fixes in this step, you can do the development in your fork's branch and push the changes directly to upstream without going through fork-upstream PR process again.

        git checkout STORY-1234-small-description
        git pull upstream developement
        ... code ...
        git commit -am "CR-FIX ..."
        git push origin STORY-1234-small-description
        git push upstream STORY-1234-small-description

17. **Test on alpha and make sure things work**

18. **TARGETPROCESS**: At the latest add used hours to the tasks and set them as "Done".

19. **TARGETPROCESS**: Set story's state to "Done".

20. **BITBUCKET**: Close the feature branches from origin and upstream.

21. Test again in your env

22. Beer.

*Note A*: .git/config must contain something like:

```
[remote "origin"]
        url = https://LassiHeikkinen@bitbucket.org/LassiHeikkinen/skynet.git
        fetch = +refs/heads/*:refs/remotes/origin/*
[remote "upstream"]
        url = https://LassiHeikkinen@bitbucket.org/managementevents/skynet.git
        fetch = +refs/heads/*:refs/remotes/upstream/*
[branch "development"]
        remote = origin
        merge = refs/heads/developement
```

*Note B*: If the branch already exists ask from other developers if someone is already implementing the same feature or if there's some other misunderstanding in branch naming

*Note C*: Don't add the reviewer(s) until you are happy with the PR yourself. The PR can be created without reviewers and they can be added later.

*Note D*: The reviewer leaves a comment when he's ready.

*Note E*: Merging to development right away is sometimes forbidden when, for example, a release is near and we want to stabilize development. Before merging make sure this is not the case.

*Note F*: Prefix the PR title by "(development) ". 
