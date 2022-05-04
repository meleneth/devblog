---
layout: post
title:  "git aliases"
date:   2022-04-16 17:59:00
categories: site
---
with thanks to [this site](https://opensource.com/article/20/11/git-aliases)
{% highlight bash %}
git config --global alias.cm 'commit -m'
git config --global alias.co 'checkout'
git config --global alias.d 'diff'
git config --global alias.dv 'difftool -t vimdiff -y'
git config --global alias.gl 'config --global -l'
git config --global alias.ll 'log --oneline'
git config --global alias.rv 'remote -v'
git config --global alias.se '!git rev-list --all | xargs git grep -F'
git config --global alias.st 'status -sb'
{% endhighlight %}
