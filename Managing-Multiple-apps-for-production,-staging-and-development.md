The default `master` branch of this project is alloted to `dev`. So while issuing `firebase init` the `spacetime-education-dev` project was linked to this project.

Further more, two more branches are created, `staging` and `prod` to which tested code will be updated.

Two seperate projects are created under the firebase account, called `spacetime-education-staging` and `spacetime-education` which are meant for staging and production uses.

firebase has a neat command called `firebase use`. We can use the `use` command to connect the staging and prod branches to the respective projects in the firebase account. To connect staging branch to `spacetime-education-staging`, we can do:

```
firebase use --add
```
Select the right project from the list:

```
$ firebase use --add
? Which project do you want to add? spacetime-education-staging
? What alias do you want to use for this project? (e.g. staging) staging

Created alias staging for spacetime-education-staging.
Now using alias staging (spacetime-education-staging)
```

Now, you can make firebase to switch to the `staging` alias using

```
firebase use staging
```

and if you do a `firebase deploy` now, the presently checked out code is deployed to `staging` environment.

Do the same for production and you are good to go!
To deploy to either of these, checkout the respective branch and do

```
firebase deploy -f spacetime-education-*
```

Make sure that the `firebase_config.json` file under `src` has the right credentials for that branch and also that its not checked into the source control.