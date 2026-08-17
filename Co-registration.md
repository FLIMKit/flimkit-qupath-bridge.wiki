# Co-registration

FLIMKit expects ROIs in FLIM image-pixel coordinates. Anything drawn on a different image has to be transformed into that space before it is sent, and that happens on the QuPath side.

This is the same division of labour the Fiji bridge uses: the imaging program owns the alignment, FLIMKit receives coordinates it can use directly.

## What you need

QuPath's [alignment extension](https://github.com/qupath/qupath-extension-align). QuPath does not ship it. Neither 0.6.0 nor 0.7.0 bundles interactive image alignment, so it has to be downloaded and installed separately.

This bridge deliberately contains no alignment code of its own. Reimplementing it would mean maintaining a copy of something QuPath's own developers already maintain, and it would drift.

## The alignment extension will not take 32-bit float

This is the main practical constraint, and it shapes the order you do things in.

The bridge serves both the intensity and the lifetime map as 32-bit float, because that is what preserves real photon counts and real nanoseconds. The alignment extension does not accept 32-bit float images, so neither of them can be the image you align on.

Align on a 16-bit intensity image instead, then apply the transform to the FLIM images. This works because the intensity map and the lifetime map share one pixel grid: a transform computed against one is correct for the other. Nothing is lost by aligning on intensity, and intensity is the better choice anyway, since it has the structure a registration needs while a lifetime map often does not.

## The sequence

1. Open your brightfield or mIF image in a QuPath project.
2. `Extensions > FLIMKit bridge > Add FLIMKit images to project` to bring the intensity and lifetime maps into the same project.
3. Add a 16-bit intensity image of the same field of view to the project, since the alignment extension will not take the 32-bit float ones.
4. Align the brightfield against that 16-bit intensity image, and transfer the annotations onto it.
5. `Extensions > FLIMKit bridge > Send annotations to FLIMKit`, with the aligned image active.

The transform you get from step 4 is valid for the lifetime map as well, because every image of that field of view shares the same pixel grid.

Step 4 matters. Send from the FLIM image, not from the brightfield, or the coordinates will be in the wrong space and FLIMKit has no way to tell.

## Without alignment

If the two images already share a coordinate system, for example because they came off the same detector at the same magnification, you can skip the alignment extension entirely and send annotations straight across.
