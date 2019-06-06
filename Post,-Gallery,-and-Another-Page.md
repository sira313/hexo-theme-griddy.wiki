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
