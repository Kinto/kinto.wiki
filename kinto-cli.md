# Kinto CLI

Write a tool to navigate in a kinto server without having to craft the HTTP request.

Basically a CLI tool on top of kinto-http.

## Dream API

    $ kinto login --server https://mykinto/v1 --auth johndoe:12345
    $ kinto buckets list
      - blog
      - geophoto
      - formbuilder
    $ kinto buckets select 'blog'
    OK
    $ kinto collections list
    > Collections for `blog`
      - articles
      - comments
    $ kinto groups list
    > Groups for `blog`
      - moderators
