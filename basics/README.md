## TART imaging using widefield tools.

Author: Tim Molteno tim@elec.ac.nz

This directory contains a stimela recipe to generate images from TART data. The data is downloaded, converted to a measurement set and then a high dynamic range image is created using Spotless:

Remember to activate the virtual environment first

The change into the basics directory (cd basics)

    stimela run simple_recipe.yml tart=ghana

(Use `mu-udm` or another TART station name when that telescope is online.)

> **Memory note:** the recipe uses `nvis: 1000` by default. DiSkO memory grows
> with `nvis`; raise it only if the machine has enough RAM.

### Imaging a different measurement set column

By default the images are made from the `DATA` column of the measurement set.
To image another column (for example `CORRECTED_DATA` after calibration), pass
the `data_column` parameter:

    stimela run simple_recipe.yml tart=ghana data_column=CORRECTED_DATA

This parameter is threaded through to the `column` input of both the `spotless`
and `disko` tools. It requires `tart-cargo >= 0.3.8` (the version that added the
`column` arguments); upgrade with `pip install --upgrade tart-cargo` if needed.

### Spotless with an antenna beam

Spotless can model each source through the telescope's antenna beam pattern.
The `spotless_beam.yml` recipe is a minimal Spotless-only pipeline that passes
`--beam` to the imager:

    stimela run spotless_beam.yml tart=ghana

This uses the built-in TART beam (`beam=tart`). To use a measured beam, pass a
JSON file containing a `tart_beam` beam or a list of `{el, az, gain}` samples:

    stimela run spotless_beam.yml tart=ghana beam=my_beam.json

You can also use the Makefile target:

    make beam
    make beam BEAM=my_beam.json

The image is written to `ghana-spotless-beam.sphere` by default, with the
projection at `spotless-beam-ghana.svg`. The example requires `tart-cargo >=
0.5.6`, which adds the string-valued `beam` input to the `spotless` cab.
