At Hypothesis we use [dokku](https://github.com/progrium/dokku) to deploy test instances for feedback and QA.

Talk to @tilgovi, @csillag, or @gergely-ujvari if you would like to upload a public key so that you can share your branches on the [Hypothesis dokku](https://*.dokku.hypothes.is/).

Once you've got your key set up, it's simple to deploy. The following command will deploy the branch named "feature" to the subdomain "feature".

```bash
$ git push dokku@dokku.int.hypothes.is:feature feature:master
```

Since the backend has a service dependencies and it's convenient to share them amongst several test instances some services are deployed in other docker containers.

The first time you push an application you must configure its docker options to link it to the dependent containers.

```bash
$ ssh dokku@dokku.int.hypothes.is docker-options:add feature --link elasticsearch:elasticsearch
$ ssh dokku@dokku.int.hypothes.is docker-options:add feature --link mail_ambassador:mail
$ ssh dokku@dokku.int.hypothes.is docker-options:add feature --link redis:redis
$ ssh dokku@dokku.int.hypothes.is config:set feature MODEL_CREATE_ALL=true 
$ ssh dokku@dokku.int.hypothes.is config:set feature SECRET_KEY=`head -c24 /dev/urandom | base64 | tr -d '\n'`
```

At this point, https://feature.dokku.hypothes.is/ should be hosting the instance.

You may find that race conditions in the asset pipeline cause a few errors on the first request. Simply refresh the page and everything should be working!

To debug, check the logs for the instance:

```bash
$ ssh dokku@dokku.int.hypothes.is logs feature
```

Extra commands can be listed with the `help` command:

```bash
$ ssh dokku@dokku.int.hypothes.is help
    backup:export [file]                            Export dokku configuration files
    backup:import [file]                            Import dokku configuration files
    config <app>                                    display the config vars for an app
    config:get <app> KEY                            display a config value for an app
    config:set <app> KEY1=VALUE1 [KEY2=VALUE2 ...]  set one or more config vars
    config:unset <app> KEY1 [KEY2 ...]              unset one or more config vars
    delete <app>                                    Delete an application
    docker-options:add <app> OPTIONS_STRING         add an option string an app
    docker-options <app>                            display docker options for an app
    docker-options:remove <app> OPTIONS_STRING      remove an option string from an app
    help            Print the list of commands
    logs <app> [-t]                                 Show the last logs for an application (-t follows)
    plugins-install Install active plugins
    plugins         Print active plugins
    run <app> <cmd>                                 Run a command in the environment of an application
    url <app>                                       Show the URL for an application
    version                                         Print dokku's version
```