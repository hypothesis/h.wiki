At Hypothesis we use [dokku](https://github.com/progrium/dokku) to deploy test instances for feedback and QA.

Talk to @nickstenning if you would like to upload a public key so that you can share your branches on the [Hypothesis dokku](https://*.dokku.hypothes.is/).

Since the backend has a service dependencies and it's convenient to share them amongst several test instances some services are deployed in docker containers.

The first time you push an application you must configure its docker options to link it to the dependent containers.

```bash
$ ssh dokku@dokku.hypothes.is apps:create feature
$ ssh dokku@dokku.hypothes.is docker-options:add feature deploy \"--link elasticsearch:elasticsearch\"
$ ssh dokku@dokku.hypothes.is docker-options:add feature deploy \"--link mail:mail\"
$ ssh dokku@dokku.hypothes.is docker-options:add feature deploy \"--link nsqd:nsqd\"
$ ssh dokku@dokku.hypothes.is docker-options:add feature deploy \"--link redis:redis\"
$ ssh dokku@dokku.hypothes.is config:set feature MODEL_CREATE_ALL=true
```

The following command will deploy the app named "feature" to the subdomain "feature" from branch "branch"

```bash
$ git push dokku@dokku.hypothes.is:feature branch:master
```

At this point, https://feature.dokku.hypothes.is/ should be hosting the instance.

You may find that race conditions in the asset pipeline cause a few errors on the first request. Simply refresh the page and everything should be working!

Mail is captured by a [MailHog](https://github.com/mailhog/MailHog) instance visible at http://dokku.hypothes.is:8025.

To debug, check the logs for the instance:

```bash
$ ssh dokku@dokku.hypothes.is logs feature
```

Extra commands can be listed with the `help` command:

```bash
$ ssh dokku@dokku.hypothes.is help
```

Running commands in the Docker containers
-----------------------------------------

The h [Dockerfile](https://github.com/hypothesis/h/blob/master/Dockerfile)
uses the [honcho](https://pypi.python.org/pypi/honcho) command as its
`ENTRYPOINT`, so to run a shell command in the context of the container you
need to do `dokku run <dokku_app> run <command>` (the first `run` is the
`dokku run` command, the second one is `honcho run`). For example to run the
`hypothesis` command in the staging container:

```bash
$ ssh dokku@dokku.hypothes.is run stage run hypothesis -h
```

Most `hypothesis` subcommands will require you to give the configuration file
path `conf/production.ini`, for example:

```bash
$ ssh dokku@dokku.hypothes.is run stage run hypothesis admin conf/production.ini seanh
```