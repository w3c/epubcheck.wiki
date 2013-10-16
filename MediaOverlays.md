# Media Overlays Validation

Notes on the implementation of Media Overlays validation:

  * The [`OverlayChecker#validate()`](https://github.com/idpf/epubcheck/blob/master/src/main/java/com/adobe/epubcheck/overlay/OverlayChecker.java) method currently only verifies the publication's SMIL file(s), it should also verify the OPF metadata specific to Media Overlays (total duration == sum of individual spine items duration, CSS "active" class checks?).
  * The [`OverlayHandler`](https://github.com/idpf/epubcheck/blob/master/src/main/java/com/adobe/epubcheck/overlay/OverlayHandler.java) class doesn't verify durations (clip-begin / end pairs), it should also cross-check with the corresponding OPF metadata.
  * The [`OverlayCheckerFactory`](https://github.com/idpf/epubcheck/blob/master/src/main/java/com/adobe/epubcheck/overlay/OverlayCheckerFactory.java) doesn't need to do anything else.
