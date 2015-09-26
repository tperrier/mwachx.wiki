# Webfaction Setup
We are in the process of moving our deployment servers from the free accounts on [Openshift](https://www.openshift.com/) to [Webfaction](https://www.webfaction.com/).  This document servers as a reference for how we did this.

## Webfaction Git
We are not using the http git application on webfaction and will access everything over ssh. Instead of git repos living in ~/webapps/git we will make a ~/git directory for them.

```
mkdir ~/git
cd ~/git
git init <project-name>.git --bare
```

### Post Receive Hook
On great thing about Openshift was how a simple git push openshift could be used to deploy changes on the server. The following post-receive hook achieves some of this awesomeness. It might be cool to include a .webfaction directory in the repo similar to the .openshift repo that lets you set the deploy script from the repo.

 ```bash
#!/bin/bash
# ~/git/<project-name>.git/hooks/post-receive
GIT_WORK_TREE=$APP_ROOT git checkout -f master
GIT_WORK_TREE=$APP_ROOT git reset --hard

# aliases from .bashrc aren't available in a script
# http://unix.stackexchange.com/questions/1496/why-doesnt-my-bash-script-recognize-aliases
alias python=python2.7

# Collect Static
python $APP_ROOT/manage.py collectstatic --noinput

# Restart Apache (touch seems to work)
# $APP_ROOT/../apache2/bin/restart
touch $APP_ROOT/DjangoConf/wsgi.py
```

## Local Git
Before the first git push it is necessary to add webfaction as a remote
```
git remote add webfaction -f username@username.webfactional.com:/home/username/git/<project-name>.git

# If nothing is in the webfaction git repo
git push webfaction 
# If something is in the webfaction git repo
git merge webfaction/master -s recursive -X ours

git push webfaction HEAD
```

## Other Useful Links
1. [Environmental Variables in Apache](https://community.webfaction.com/questions/16196/how-to-set-environment-variables-which-should-be-set-in-etcprofile)
1. [Working with Python on Webfaction](https://docs.webfaction.com/software/python.html)
1. [Django Setup STATIC_ROOT](https://docs.webfaction.com/software/django/config.html)
