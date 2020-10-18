---
layout: post
title:  "python packaging scripts and modules"
date:   2020-10-03 16:41:12
categories: python packaging scripts modules continuous integration
---

Developer mode for module development
-------------------------------------
Python has built in tooling to allow us to develop modules with ease.

Our directory of source code acts like it is 'installed in python', meaning it shows up in a pip list resolves dependancies and is importable via simple import foo.bar.module

Setup.py
--------
{% highlight python %}
from setuptools import setup, find_packages

setup(name='mel-scripts-genclassfile',
  version='0.0.1dev',
  description='generate c++ class file from the command line',
  author='Meleneth',
  author_email='meleneth@gmail.com',
  license='GPL',
  packages=find_packages('src'),
  package_dir={'': 'src'},
  install_requires=[],
  tests_require=['pytest', 'pytest-cov'],
  entry_points = {
    'console_scripts': [
      'genclassfile=mel.scripts.genclassfile.commandline:main'
    ]
  },
  zip_safe=False
)
{% endhighlight %}

That's a lot, so let's look at pieces.
{% highlight python %}
from setuptools import setup, find_packages
{% endhighlight %}

boilerplate includes

{% highlight python %}
setup(name='mel-scripts-genclassfile',
  version='0.0.1dev',
  description='generate c++ class file from the command line',
  author='Meleneth',
  author_email='meleneth@gmail.com',
  license='GPL',
{% endhighlight %}
Not much to say about these, you'll want to provide your own values.
{% highlight python %}
  packages=find_packages('src'),
  package_dir={'': 'src'},
{% endhighlight %}
These tell the packaging system what directory to search for module files.

