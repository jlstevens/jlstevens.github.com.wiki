#### Developing

[Pelican docs](https://media.readthedocs.org/pdf/pelican/latest/pelican.pdf)

Following [these instructions](http://docs.getpelican.com/en/3.0/getting_started.html):

```bash
make devserver
```

Then in a new terminal tab, ``../topographica -n`` for working with notebooks.

Stop with:

```bash
./develop_server.sh stop
```

(If all else fails, ``python -m SimpleHTTPServer``)

In ``pelicanconf.py``, this is indeed useful:

```python
#Uncomment following line if you want document-relative URLs
RELATIVE_URLS = True
```

**NOTE:** You need to modify the file before running ``pelican content/`` for the output to be updated!

You may also want to disable [caching](https://stackoverflow.com/questions/5690269/disabling-chrome-cache-for-website-development).

MathJax seems to be running well enough.

#### Building

Just run:

```bash
pelican content/
```

Or in emacs from a content file:

```bash
cd ..; pelican content/ &> /dev/null
```
####  Pushing to ``master`` from the ``source`` branch

This seems useful:

```bash
pip install ghp-import
```

On the 'source' branch build as usual ``pelican content/`` then run this:

```bash
ghp-import -b master output
```

Then finally push the master branch:

```bash
git push origin master
```

The last two steps must be repeated every time the website is to be updated. See [this page](http://docs.getpelican.com/en/3.3.0/tips.html) for more information. In short, this line does all:


```bash
pelican content/; ghp-import -b master output; git push origin master
```

#### Links on interest

* [The summary plugin](https://github.com/getpelican/pelican-plugins/tree/master/summary)
* [Liquid style tags](https://github.com/getpelican/pelican-plugins/blob/master/liquid_tags/Readme.md)
* [More on Liquid style tags](https://jakevdp.github.io/blog/2013/05/07/migrating-from-octopress-to-pelican/)
* [Blogging with IPython Notebook](http://www.southampton.ac.uk/~fangohr/blog/blogging-with-the-ipython-notebook.html)

####  Theming

Clone https://github.com/wrl/pelican-mockingbird then:

``
pelican-themes --install pelican-mockingbird/ --verbose
``

Other interesting themes:

https://github.com/fle/pelican-simplegrey
https://github.com/nairobilug/pelican-alchemy
https://github.com/erfaan/pelican-theme-irfan
https://github.com/fle/pelican-sober
https://github.com/wrl/pelican-mockingbird
https://github.com/gunchu/nikhil-theme
https://github.com/getpelican/pelican-themes/tree/master/built-texts