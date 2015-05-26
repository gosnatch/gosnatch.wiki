you can add as many quality presets as you like, containing as many qualitys as you want. If *archive first match* is checked, every release that meets the quality profile and gets snatched will be used as archive quality. you also have the option to set a custom quality which must be met (at least) for gosnatch to stop looking for better releases.

### Quality Levels / Presets

there are currently 9 different Quality Levels supported:

* SD TV
* SD DVD
* HD TV (720p)
* RawHD TV
* HD TV (1080p)
* 720p WEB-DL
* 1080p WEB-DL
* 720p BluRay
* 1080p BluRay

Those can be mixed and combined in so-called Quality Profiles, which also support __required__, __ignored__ and __prefered__ words, which influence the accept/denial of a release.

**required words**: those must be met for the release to be assumed as valid

**ignored words**: if any of this words is present in the release, the release will be assumed invalid

**prefered words**: releases containing a word from this list will be prefered over others

every of the above fields supports regex like strings for example: if you'll set the required words to `(this|that),myword` it will look for releases containing `myword` and `this` OR `that` given a release name: `Release.myword.this.is.valid` will be accepted. Also will `Release.that.myword.also` but not `Release.myword.invalid.name`