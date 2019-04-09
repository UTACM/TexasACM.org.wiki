## Making a Code Change
The master branch is the production branch. The server will automatically sync with the master branch and deploy whatever the master branch holds. To manage the frequency or other settings of auto syncing, sign in to HostGator’s cPanel and go to Cron Jobs. As of time of writing, the server runs `cd ~/public_html && git reset –hard && git pull` every quarter hour (:00, :15, :30, :45).

You should **NOT** develop on the master branch of the repository. Instead, fork a development branch, make changes, test it to ensure it works. The standard format for naming branches is `<issue number>-<issue desciption>`. For example, if issue #123 is to fix a scrolling issue, the branch should be named something like `123-scrolling`.

Sync the master branch into your development branch regularly to reduce the chance of merge conflicts. Finally, submit a code review to the web administration team to merge your changes into master.

