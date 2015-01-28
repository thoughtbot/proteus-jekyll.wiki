If your project doesn't need the Bourbon Suite, or if you want to swap them out for something else:

* Remove the following lines from `Gemfile`:
```
gem "bourbon"
gem "neat"
```
* Run "bundle install" from your terminal
* Remove these lines from `/source/_assets/stylesheets/application.scss`:
```
@import "bourbon";
@import "neat";
@import "base/base";
```
* Delete the `/source/_assets/stylesheets/base` directory to remove Bitters as well