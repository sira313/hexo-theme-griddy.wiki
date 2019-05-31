## Welcome to The Griddy

Let's put your artwork on the clean look of blog

- [Installation](#installation)
- [Site Settings](#site-settings)
- [Getting Started with Gallery](#getting-started-with-gallery)
- [Create Another Page](#create-another-page)
- [Fancybox Image on The Post](#fancybox-image-on-the-post)
- [Lazyload](#lazyload)

### Installation

[Install hexo first](https://hexo.io/)

Go to your hexo directory then clone the theme

```bash
git clone https://github.com/sira313/hexo-theme-griddy themes/griddy && cd themes/griddy && git pull && rm -rf .git
```

Modify file hexo `_config.yml` site

```bash
theme: griddy
```

### Site Settings

Modify the `Config Theme` in `/themes/griddy/_config.yml`

```yaml
# THIS IS MY SAMPLE CONFIG, YOU NEED TO MODIFY TO YOURS

location: Indonesia, West Borneo

menu:
  About: /about #you need to create "about" page first

# Default post title
default_post_title: Untitled #default post title will automatically show if you forgot to write the title of your post

# Default post cover index page
default_cover_index: "/img/seira.jpg" #default cover index will automatically show if you forgot to set up the cover index on your post. This is using square ratio, change to your picture path

favicon: /img/favicon.png #favicon is for your logo on the tab's browser. use transparent BG, more small more good.
logo: img/logo2.svg #logo show in the menu and header
cover_page: img/cover.jpg
profile_pic: /img/450x450/seira.jpg #profil pic will show on the left side of the post's title
author: Sira Argia #name author in post (default)

comments:
  #disqus_shortname: aflasio
  # Facebook comments
  #facebook:
    #appid: 558386947954045
    #comment_count: 5
    #comment_colorscheme: light
  # Valine comments https://valine.js.org
  valine:
    appid:  6jbQfaaH3EJezmsqw43NCcNa-gzGzoHsz
    appkey:  5AsBAiusJURpbNDHTP4LHwA6
    notify: false # true/false:mail notify !!!Test,Caution. https://github.com/xCss/Valine/wiki/Valine-%E8%AF%84%E8%AE%BA%E7%B3%BB%E7%BB%9F%E4%B8%AD%E7%9A%84%E9%82%AE%E4%BB%B6%E6%8F%90%E9%86%92%E8%AE%BE%E7%BD%AE
    verify: false # true/false:verify code
    avatar: mm # avatar style https://github.com/xCss/Valine/wiki/avatar-setting-for-valine
    placeholder: Leave comment # comment box placeholder
    
google_analytics: UA-128493937-1 #get your google analytic on https://analytics.google.com/analytics

# if u want add more profile media social (icon same as Fontawesome 5)
#  just add name ex : Instagram: https://www.instagram.com/you/
social:
  Gitlab: https://gitlab.com/sira313
  Twitter: https://twitter.com/aflasio
  Facebook: https://facebook.com/aflasio.art
  #Google-plus: https://plus.google.com/104751165505597913805
  email: mailto:sira.argia@gmail.com
  #Instagram: https://www.instagram.com/you/
  Telegram: https://t.me/aflasio

# Code Highlight theme
# Available value:
#    default | normal | night | night eighties | night blue | night bright
# https://github.com/chriskempson/tomorrow-theme
highlight_theme: night eighties

```

### Getting Started with Gallery

1. Create post.

```
$ hexo new post "Oh Yeah!"
```

2. Edit file in `source` > `post`
3. Category will autoload to the menu
4. You can load multi images in the header and set different [Open Graph Image](http://ogp.me/) for every post, just like this

```
---
title: Oh Yeah!
date: 2018-10-27 00:06:53
tags: 
  - digipaint
  - OC
  - male
  - black
  - red hair
  - red
categories: Digital Painting
cover_index: /img/450x450/seira.jpg
opengraphimage: /img/450x450/seira.jpg
photos: 
- /img/seira.jpg
- /img/seira2.jpg
---
<!-- Put your content post here -->

```

### Create Another Page

For example

```
hexo new page "About"
```

Then go to `source` > `About`
Edit the `About.md` just like this

```
---
title: About
date: 2018-10-26 17:40:12
comments: false
---
<!-- Put your about content here -->
```

### Fancybox Image on The Post

Just because i didn't find a better way to makes all images in the article content can be pop up with fancybox yet, i recommend you to do that manually with 2 simple way on your markdown file:

- html script 

```html
<a href="/img/picture.jpg" data-fancybox="gallery"><img class="has-rounded-corner" src="/img/picture.jpg" alt="picture"></a>
```

- hexo custom tag 

```
{% fancybox /your_image_url.jpg your_image_alt %}
```

> If you find the better way, please contribute to this project. I'll be happy...

### Lazyload

This Theme use [Jquery Masonry](https://masonry.desandro.com/) to give lazyload effect by default just like [this sample](https://tympanus.net/Development/GridLoadingEffects/index8.html). Just edit the `_config.yml` on your blog's directory, leave `per_page` value empty to get better effect result. And don't worry about webspeed, it's amazing...
![webspeed](https://cdn.statically.io/img/raw.githubusercontent.com/sira313/hexo-theme-griddy/master/webspeed.png)

### Footer Credit
You're 100% free to edit the custom text on the footer. Just go to `yourblogdirectory/themes/griddy/layout/_partial/footer.ejs` and you'll find the html file just like this
```
<div class="footer">
    <div class="content has-text-centered">
      <p>
        &copy; 2018-2019 <a href="<%- config.root %>"><%= config.title %></a><br>
        Powered by <a href="https://hexo.io">Hexo</a> and <a href="https://bulma.io">Bulma</a><br>
        Theme source code is on <a href="https://github.com/sira313/hexo-theme-griddy">Github</a>
      </p>
    </div>
</div>
```