# Installing and Using Jekyll
This template is based on the [Jekyll](https://jekyllrb.com/) framework for simple production and release of *static* websites. 
To deploy locally, you must have a [Ruby development environment](https://jekyllrb.com/docs/installation/) installed as
well as the actual Jekyll framework. Assuming you have a Ruby environment installed locally, Jekyll can be installed via 

```
gem install jekyll bundler
```

Once you have Jekyll installed, you can install of the Ruby requirements for
this website by running the following in the command line from the template directory:

```
bundle install
```

The build and preview the website locally, execute the following:

```
bundle exec jekyll serve --watch
```

This will build the website and serve it up at the address:
[http://127.0.0.1:4000](http://127.0.0.1:4000).