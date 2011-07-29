There are two versions of JavaThumbnailer:

* If you want to include this as a library to your own project, or use it from command-line only, you should take the **Standalone Version**.
* For integration into the regain Desktop search, take the **Regain Plugin Version**.

## Standalone Version

1. Get the recent version of JavaThumbnailer at the [Download Page](https://github.com/benjamin4ruby/java-thumbnailer/archives/master) (or [build it from source](Building from Source).)
2. To run it via the commandline: `java -jar javathumbnailer-standalone.jar input.doc [output.png]`
3. To use it in your own project, include this `.jar` in your classpath. For an example of usage (and configuration), see the code in [Main.java](https://github.com/benjamin4ruby/java-thumbnailer/blob/master/src/de/uni_siegen/wineme/come_in/thumbnailer/Main.java).

## Regain Plugin Version

1. Get the recent version of JavaThumbnailer at the [Download Page](https://github.com/benjamin4ruby/java-thumbnailer/archives/master) (or [build it from source](Building from Source).)
2. Save it into the `/plugins/`-Folder of regain.
3. Edit `CrawlerConfiguration.xml` to suit your needs. Here are the default values:

	    <!-- 
	     | Create Thumbnails of the indexed documents during the thumbnailing process.
	     | These Thumbnails can be used in the search results.
	     +-->
	  	<crawlerPlugin enabled="true">
	  	  <class>de.uni_siegen.wineme.come_in.thumbnailer.plugin.ThumbnailerPlugin</class>
	  	  <config>
	  	    <section name="thumbnailing">
	  	  	  <!-- Folder where the created thumbnails should be stored.
	  	  	       If you change this folder and there already are thumbnails indexed, only new thumbnails will go there. -->
	   	      <param name="thumbnailFolder">thumbs/</param>
	  	    
	  	      <!-- Desired Image dimensions of the thumbnail. -->
	  	      <param name="imageWidth">160</param>
	  	      <param name="imageHeight">120</param>
	  	    </section>
	  	    <section name="externalHelpers">
		  	  <!-- Where is OpenOffice installed? If not available, try to auto-detect folders --> 
	  	  	  <!-- <param name="openOfficeHome">file://c:/Programme/OpenOffice.org 3</param> -->
	  	  	  
	  	  	  <!-- Where is the profile to use? If not available, a temporary profile is created (at each crawling process start) -->
	  	  	  <!-- <param name="openOfficeProfile">plugins/ressources/ooo-template-dir</param> -->
	  	    </section>
	  	  </config>
	  	</crawlerPlugin>