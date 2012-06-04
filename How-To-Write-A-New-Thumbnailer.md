# How To Write A New Thumbnailer

## What is a Thumbnailer?

A Thumbnailer is a class that handles the creation of thumbnail files (PNG) of a certain input format (identified by MIME Types). So if you need to add the support of a specific file format, you can follow this guide.

## HowTo

* First, create a developing environment by [forking](https://github.com/benjaminpick/java-thumbnailer/fork) this Github project, checking out your copy of it, and following the steps explained in [[Building from source]].
* Testing: Copy a file of your input file type into test/testfiles. Then run `ant test` and see if something fails.