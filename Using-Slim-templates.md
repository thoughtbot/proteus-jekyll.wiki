* Remove this line from your `Gemfile`...:
```
gem 'jekyll-haml'
```
* ... and add this line in its place:
```
gem "jekyll-slim"
```
* Run `bundle install` from your terminal
* Remove `haml_converter.rb` from the `/_plugins` directory and add in a `jekyll-slim.rb` with this line:
```
require 'jekyll-slim'
```
* Change the file extensions in `/source` from `.haml` to `.slim` and convert your markup.

That's it!

By the way, the [Slim docs](http://slim-lang.com) are a great resource, and [HTML2Slim](https://html2slim.herokuapp.com) is a really handy way to convert templates easily.