Proteus Jekyll is set up to publish to Github Pages' Project Pages right out of the box. Setting it up to use User or Organization Pages is easy too, just follow the instructions below:

* Jekyll doesn't have an easy way to deploy to Github Pages, so we've added it in to `bin/deploy`. Change the line to:
```
bundle exec jekyll build && git subtree push --prefix build origin master
```
* Make sure your repo on Github also follows the convention of `username.github.io`.
* If you are wanting to use a custom domain, make sure to [follow Github's documentation](https://help.github.com/articles/setting-up-a-custom-domain-with-github-pages) for that too. You will want to place the `CNAME` file in the root of the `/source` directory to make sure it ends up in the right place.

Now you can deploy to master with `proteus deploy`