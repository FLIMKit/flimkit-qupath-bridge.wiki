# Co-registration

FLIMKit expects ROIs in FLIM image-pixel coordinates. Anything drawn on a different image has to be transformed into that space before it is sent, and that happens on the QuPath side.

This is the same division of labour the Fiji bridge uses: the imaging program owns the alignment, FLIMKit receives coordinates it can use directly.

## What you need

QuPath's [alignment extension](https://github.com/qupath/qupath-extension-align). QuPath does not ship it. Neither 0.6.0 nor 0.7.0 bundles interactive image alignment, so it has to be downloaded and installed separately.

This bridge deliberately contains no alignment code of its own. Reimplementing it would mean maintaining a copy of something QuPath's own developers already maintain, and it would drift.

## The sequence

1. Open your brightfield or mIF image in a QuPath project.
2. `Extensions > FLIMKit bridge > Add FLIMKit images to project` to bring the intensity and lifetime maps into the same project.
3. Align the two with the alignment extension, and transfer the annotations onto the FLIM image.
4. `Extensions > FLIMKit bridge > Send annotations to FLIMKit`, with the FLIM image active.

Step 4 matters. Send from the FLIM image, not from the brightfield, or the coordinates will be in the wrong space and FLIMKit has no way to tell.

## Without alignment

If the two images already share a coordinate system, for example because they came off the same detector at the same magnification, you can skip the alignment extension entirely and send annotations straight across.
