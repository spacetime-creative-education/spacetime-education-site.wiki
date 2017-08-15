The default `master` branch of this project is alloted to `dev`. So while issuing `firebase init` the `spacetime-education-dev` project was linked to this project.

Further more, two more branches are created, `staging` and `prod` to which tested code will be updated.

Two seperate projects are created under the firebase account, called `spacetime-education-staging` and `spacetime-education` which are meant for staging and production uses.

To deploy to either of these, checkout the respective branch and do

```
firebase deploy -f spacetime-education-*
```

Make sure that the `firebase_config.json` file under `src` has the right credentials for that branch and also that its not checked into the source control.