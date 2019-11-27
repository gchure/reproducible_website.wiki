# Configuring your website

The `_config.yaml` file in the root directory contains a number of fields needed to properly build the website. Below, we identify the key fields and describe what should be entered. If you are not familiar with `yaml` syntax, I suggest you read up on it [here](https://en.wikipedia.org/wiki/YAML).

## Fields

### URL management
The first two fields of the `_config.yaml` file are relatively self explanatory and define the title and description of your website,

```yaml
title: >
    My Project Title Here
description: >
    Reproducible Research
```

In `yaml`, anything can be a "key", such as `title:` so long as it is appended with a colon (`:`). Therefore, if the title of your project has a title, you must wrap the title in quotes (`"`) or have the title on its own line, which is shown above. The `description` field is what shows up on the browser tab when people visit your website. This should be short (two - three words).

The next two fields are the most critical for properly building your website. They define the `urls` that will direct users around your site as well as relative paths for data and styling files. 

```yaml
url: "https://username.github.io"
baseurl: "/project"
```

Here, the `url` is the address of your root website. If you are hosting on [GitHub Pages]() (as I suggest you do), the `baseurl` should be set to `https://[your username].github.io`. The `baseurl` is the *subpath* of your website where this project will live.

> :warning: :warning: :warning: If this is your first website or you are having trouble seeing your build, change both `baseurl` and `url` to empty strings, `""`. :warning: :warning: :warning:

```yaml
baseurl: "" # Set to blank if this is the first/only website.
```

### Social Icons and Google Analytics

At the bottom of the sidebar of the website is a region entitled "Contact". You can add your Twitter and GitHub handles as well as a link to your email. You can do so by editing the following lines

```yaml
social-twitter: handle
social-github: username
email: your_email@host.com
```

If you are interested in seeing the traffic your website gets, you can set up automatic tracking using [Google Analytics](). Registering an account and declaring a property will give you a unique analytics tracking code beginning with `UA`. To track, the Google tracking javascript must be included in the header of every website page. This can be done automatically by entering your Google tracking ID at the following line

```yaml
analytics: UA-000000-2 # This is an example tracking ID
```


### Logo
Put your artistic skills to work and make a logo for your website! If you have a logo, you can add it to the `assets` folder in the root directory and add the following line to your configuration file

```yaml
author-img: logo.png
```

### Hidden Directories
Some of the folders and files in your work may be very big and don't need to be tracked. Some of these, like `gulpfile.js`, aren't necessary on GitHub's end and can be blocked from being included in the website build. 

```yaml
exclude: ["node_modules", "gulpfile.js", "package.json", "yarn.lock", "assets/data"]
```


### Other Entries
There are a few other entries in the configuration file that you shouldn't have to touch unless you *really* know what you're doing. These define the plugins used by Jekyll to properly build the website

```yaml
markdown: kramdown
plugins:
    - jekyll-sitemap
    - jekyll-paginate
    - jemoji
```