# How To Write A New Thumbnailer

## What is a Thumbnailer?

A Thumbnailer is a class that handles the creation of thumbnail files (PNG) of a certain input format (identified by MIME Types). So if you need to add the support of a specific file format, you can follow this guide.

## HowTo

* First, create a developing environment by [forking](https://github.com/benjaminpick/java-thumbnailer/fork) this Github project, checking out your copy of it, and following the steps explained in [[Building from source]].
* Create a new class implementing the [Thumbnailer interface](https://github.com/benjaminpick/java-thumbnailer/blob/master/src/de/uni_siegen/wineme/come_in/thumbnailer/thumbnailers/Thumbnailer.java) - easier, extend [AbstractThumbnailer](https://github.com/benjaminpick/java-thumbnailer/blob/master/src/de/uni_siegen/wineme/come_in/thumbnailer/thumbnailers/AbstractThumbnailer.java). You can check [DummyThumbnailer](https://github.com/benjaminpick/java-thumbnailer/blob/master/src/de/uni_siegen/wineme/come_in/thumbnailer/thumbnailers/DummyThumbnailer.java) or other Thumbnailers to see how they work.
* Register the thumbnailer:
  * Regain Version: at [ThumbnailerPlugin.java](https://github.com/benjaminpick/java-thumbnailer/blob/master/plugin/src/de/uni_siegen/wineme/come_in/thumbnailer/plugin/ThumbnailerPlugin.java#L168)
  * Standalone Version: at [Main.java](https://github.com/benjaminpick/java-thumbnailer/blob/master/src/de/uni_siegen/wineme/come_in/thumbnailer/Main.java#L139)
* **Testing**: Copy a file of your input file type into test/testfiles. Add your thumbnailer to [ThumbnailerFileTestDummy](https://github.com/benjaminpick/java-thumbnailer/blob/master/test/src/de/uni_siegen/wineme/come_in/thumbnailer/test/ThumbnailerFileTestDummy.java#L47). Then run `ant test` and see if something fails, especially ThumbnailGeneratorBasicTest/ThumbnailGeneratorMIMETest.
* When finished, send me a pull request so that everybody can profit from your improvement!