# Changelog

All notable changes to GRSdriver are listed here, most recent first.

## Unreleased

- New tutorial `GRSdriver_S2_viewing_angles`: viewing angles of 2.2 against 2.1 on a near-nadir Sentinel-2
  image (T55KDV, 2016-11-15): error at the metadata nodes (up to 0.49 deg for 2.1, 0.0034 deg for 2.2), change
  of the products, jump of viewing direction at the detector boundaries (underestimated by 5-27 % by 2.1, median
  per band).
- Correction of the figures of the v2.2.0 entry, superseded by those of the tutorial (same image, the 13 bands
  over the whole tile, error measured at the true node positions, so including the node-position error of 2.1):
  the azimuth spans up to 84 deg over one detector (not 50-60 deg); the angle planes of 2.1 missed the metadata
  directions by up to 0.49 deg (not 0.3 deg) and underestimated the change of viewing direction across the
  detector boundaries by 5-27 %, median per band, up to 42 % at one boundary of B02 (not 8-11 %); the vector
  planes of 2.2 reproduce the metadata nodes to at most 0.0017 deg rms per detector and 0.0034 deg at any node
  (the 0.002 deg of v2.2.0 is the rms). The code of 2.2.0 is unchanged.

## v2.2.0 (2026-12-13)

- Sentinel-2 viewing angles: the plane of each band and detector is fitted to the horizontal components of
  the unit vector toward the sensor, `sin(vza) (sin(vaa), cos(vaa))`, and converted back into angles, instead
  of one plane on the zenith and one on the azimuth. Near nadir the azimuth spans 50-60 deg over one detector
  and is far from linear: the angle planes missed the metadata directions by up to 0.3 deg and underestimated
  the change of viewing direction across the detector boundaries by 8-11 % (T55KDV, 2016-11-15), which matters
  for the sunglint (detector stripes, wind from the glint gap). The vector planes reproduce the metadata nodes
  to 0.002 deg. New static methods `view_vector` and `view_angles`; `raw_view_ang` gains `ux` and `uy`.
- Sentinel-2 angle grids: nodes at `ULX + COL_STEP j`, `ULY - ROW_STEP i` (5000 m) instead of 23 nodes spread
  over the 109.8 km of the tile (4991 m), a position error of up to 200 m.
- Products change: `vza` and `raa` of Sentinel-2 (largest near nadir and at the detector boundaries), and
  slightly `sza` (sun-grid node positions).
- Python 3.9 (end of life) no longer supported: `requires-python >= 3.10`; tests on 3.10, 3.12 and 3.13.

## v2.1.1 (2026-11-14)

- Landsat: relative azimuth `raa = (vaa - saa) % 360`, the same convention as Sentinel-2 (VAA is the
  azimuth from the pixel to the sensor). The previous `raa` of the Landsat driver had the opposite
  sense, which broke the sunglint geometry of GRSprocessor on Landsat scenes.

## v2.1.0 (2026-11-13)

- Products in buckets: the drivers open a product from its URL (`s3://`, `gs://`...) in place, nothing
  is downloaded: the product folder is listed once, the metadata are read through fsspec and the
  rasters by GDAL (`/vsis3/`), only the parts needed. Credentials and endpoint from the AWS profile
  (`endpoint_url` of `~/.aws/config` included) or the new `storage_options` argument of the drivers.
  New module `GRSdriver.remote`; new optional extra `remote` (fsspec, s3fs, aiohttp). Identical
  results to the local products (bands, angles, flags; eager and dask modes).
- STAC catalogues: new module `GRSdriver.stac`: `build_catalog` writes a static catalogue of the
  Sentinel-2 L1C and Landsat C2 L1 products of folders or buckets (layout of the grstbx catalogues),
  `search` selects Items of a static catalogue or a STAC API (area, period, cloud cover, tile,
  collection), `open_item` returns the driver of an Item.
- `read_on_grid` takes the GDAL options of a remote file (`env`).

## v2.0.4 (2026-10-17)

- Release workflow: the GitHub release of a version tag is created automatically, with the
  CHANGELOG section as notes and the distributions attached.
- Performance: a band read on its own grid (e.g. Landsat at 30 m, Sentinel-2 bands at their
  native resolution) is copied directly instead of going through the GDAL resampling, and the
  Landsat angle files are read in parallel as float32: full Landsat scene at 30 m ~25 % faster,
  full Sentinel-2 tile at 20 m ~20 % faster. Identical results.
- Landsat: the angles are float32, as documented, also when they are interpolated (subset or
  resolution other than 30 m); they were float64. In dask mode, the angles and the bands were
  computed in float64 while float32 was declared (twice the memory); the lazy product is now
  identical to the eager one. With a subset or a resolution other than 30 m, the bands change by
  a few float32 units in the last place (relative difference < 5e-7).

## v2.0.3 (2026-10-16)

- README: what's new in 2.0 and how to upgrade from 1.x, Python versions, optional extras,
  subset example, badges (Python versions, tests, license).
- New optional extras: `viz` (holoviews, datashader, bokeh, colorcet, panel for
  `GRSdriver.visual`) and `tutorials` (jupyterlab, cartopy, requests); `dev` now holds the test
  and release tools (pytest, build, twine).
- `environment.yml`: minimal conda environment installing the repository with pip (the former
  one was a full 2024 export with `geopandas` 0.14, incompatible with GRSdriver 2.0).
- `grs_driver`: the parsed arguments are no longer printed.

## v2.0.2 (2026-10-16)

- Continuous integration (GitHub Actions): tests with Python 3.9, 3.12 and 3.13 and package checks
  on each push; upload to PyPI on version tags (trusted publishing). New tests of the installed
  package (version, Landsat spectral responses, command line).
- `grs_driver` command line: `--help` and `--version` work without the optional matplotlib and
  cartopy, and a clear message tells to install `GRSdriver[cli]` when they are missing.
- `licences.txt` (outdated list of the licences of a development environment) removed.

## v2.0.1 (2026-10-16)

- Performance: the bands are read by `n_workers` threads in parallel (new parameter of both
  drivers, default 4; `n_workers=1` for the previous memory use), and the viewing angles of the
  Sentinel-2 bands are computed in parallel (`lin2D` compiled with `nogil`). Full Sentinel-2 tile
  at 20 m: ~30 s instead of ~65 s, peak memory 8.5 GB instead of 6.6 GB. Identical results.
- Dask mode (`GRSDRIVER_USE_DASK=1`): really lazy (the Sentinel-2 detector masks were read
  eagerly), and each band is read by one dask task with the fast in-memory reader instead of a
  GDAL warped VRT (JPEG2000 tiles decoded several times): full tile at 20 m in ~20 s instead of
  ~145 s. `utils.read_on_grid` no longer uses a warped VRT.
- `SpatioTemp.wktbox`: the box is now `width` x `height` m as documented; it was twice as large
  in each direction (the corners were placed at the full diagonal from the center). Code relying
  on the old size gets regions 2 x smaller in each direction (grstbx has its own `SpatioTemp`,
  not affected).
- `SpatioTemp.clip_raster`: the clipped square has sides of `extent_m` as documented (it was
  1.41 x larger).
- API documentation: package overview, documented module constants (band tables), main
  attributes of the drivers in the class docstrings, optional `visual` dashboard documented;
  undocumented internal attributes no longer listed. The release history in `__init__.py` is now
  a comment block.

## v2.0.0 (2026-10-15)

Breaking changes: `LandsatDriver`, `Sentinel2Driver` and their `load_product` no longer accept
`**kwargs` (they were passed to EOReader), the `reader` attribute is removed, a `subset` given as
a sequence is the bounding box `(minx, miny, maxx, maxy)` in the product CRS, and some product
attributes changed (see below). Pixel values change at swath edges, with a `subset`, and at
detector boundaries for the angles (details below).

EOReader is no longer a dependency (nor `sertit` and their dependencies), and the GDAL Python
bindings (`osgeo`) are no longer used.

- Sentinel-2: the main metadata (`prod.attrs`: `PRODUCT_URI`, `DATATAKE_1_DATATAKE_SENSING_START`,
  `REFLECTANCE_CONVERSION_U`, `FOOTPRINT`...) are read from `MTD_MSIL1C.xml` with `xmltodict`
  (`driver_S2_SAFE.flat_metadata`) instead of the GDAL SENTINEL2 driver; identical keys and
  values for the 3429 L1C products checked (processing baselines 02.06 to 05.12).
- Dependencies: `scipy`, `xarray` and `shapely` added to the requirements (they were only
  installed through EOReader); `matplotlib` and `cartopy`, needed by the `grs_driver` command
  line, in the new `cli` extra (`pip install "GRSdriver[cli]"`). GRSdriver now installs with pip
  only (no conda GDAL needed): checked in a clean virtualenv.
- Dependencies: `pystac`, `fiona` and `pyyaml` removed (never imported); `geopandas>=1.0`
  (files read with pyogrio).
- Sentinel-2: the plane fit of the viewing angles uses least squares (numpy) instead of the
  orthogonal distance regression of `scipy.odr`, deprecated and removed in SciPy 1.19. Same
  angles (differences below the float32 precision) except for a detector seen on a single
  row or column of the angle grid (tile edge), whose slope across that line is not constrained
  by the data: it is now 0 instead of an arbitrary ODR value (e.g. 0.26 % of the pixels of
  T32TQR on 2018-06-18, up to 0.5 deg on `vza` and 6.7 deg on `raa`).
- Sentinel-2: the bands are read with rasterio/GDAL directly on the output grid and converted
  with the quantification value and `RADIO_ADD_OFFSET` of `MTD_MSIL1C.xml`; the detector
  footprints are read from the `MSK_DETFOO` jp2 (baseline >= 4.0) or GML (< 4.0) masks.
  Results are identical to the EOReader version on full tiles for the native and averaged bands
  (e.g. 10 m bands at 20 m), except:
  - upsampled bands (e.g. 60 m bands at 20 m) are no longer rounded to integer DN (<= 0.5 DN);
  - with a `subset`, the bands are now aligned with the full-tile grid (EOReader windows of the
    10 m bands could be shifted by one pixel before averaging) and the 2 edge pixels are no
    longer removed;
  - at the swath edges, pixels with DN = 0 are NaN (they were 0) and averages ignore them;
  - the detector of each pixel of the angle grid is taken with nearest neighbour (EOReader
    averaged the detector numbers): `vza`/`raa` change on ~0.1 % of the pixels, at the
    detector boundaries.
- Sentinel-2, baseline < 4.0: fixed `vza`/`raa` all NaN when `resolution` differs from
  `resolution_angle` (the GML detector footprints were rasterized with the wrong transform).
- Sentinel-2: product attributes from the metadata (`constellation_id`, `orbit_direction`,
  `cloud_cover`...); `product_filename` removed; `Sentinel2Driver` and `load_product` no longer
  accept `**kwargs` (passed to EOReader); the `reader` attribute is removed.
- Lazy loading switched by `GRSDRIVER_USE_DASK=1` (`EOREADER_USE_DASK` still accepted).
- `utils.stack_bands` now stacks the bands of any reader function (EOReader version removed).

- Landsat: the driver no longer uses EOReader. The bands are read with rasterio/GDAL (warped VRT
  on the output grid, only the needed pixels are read) and converted with the coefficients of the
  `*_MTL.xml` file. Results are identical to the EOReader version at 30 m, except:
  - PAN: the 15 m grid (shifted by 7.5 m) is now correctly averaged onto the 30 m grid;
  - other resolutions: the output pixel size is exact (e.g. 100 m instead of 100.013 m), the bands
    are averaged without the fill pixels, and `flags_l1` is resampled with nearest neighbour
    (it was averaged by EOReader for integer factors).
- Landsat: `prod.attrs['tile']` (WRS path/row, e.g. `196030`) added, as required by GRS to find
  the CAMS files; `orbit_direction` and `product_filename` attributes removed.
- Landsat: `LandsatDriver` no longer accepts `**kwargs` (they were passed to EOReader), `subset`
  given as a sequence takes a bounding box in the product CRS, the `reader` attribute is removed.
- `utils.read_on_grid`: read a raster on a target grid (window decoded once and resampled
  in memory, or lazily through a GDAL warped VRT).

## v1.1.1 (2026-10-14)

- `grs_driver` command line: Sentinel-2 products are now supported (driver chosen from the product
  name), default RGB bands per sensor (Sentinel-2: B04, B03, B02; Landsat: RED, GREEN, BLUE), red and
  blue channels no longer swapped, `.png` added to the output name so that `--no_clobber` works,
  trailing `/` of the input path handled, southern UTM zones detected.

## v1.1.0 (2026-10-14)

- Sentinel-2: the bands of a full tile are now loaded one by one, as intended. The grid check of
  `stack_bands` compares only the x/y values, because the `spatial_ref` coordinate differs between
  resampled and coarsened bands. EOReader `stack` is no longer used as a fallback, and B01 and B02
  are no longer loaded twice. Peak memory of `load_bands` drops from 8.6 GB to 3.75 GB for a full
  tile at 20 m (13 bands).

## v1.0.10 (2026-10-08)

- Lower memory use for large rasters (Sentinel-2): bands loaded one by one into a preallocated array,
  EOReader temporaries freed band by band, nearest resampling of the angles without full-size temporaries.
- Sentinel-2: `lazy_geom` option to keep `vza` and `raa` as dask arrays computed block by block
  from the `resolution_angle` grid (peak memory 7.0 GB -> 3.7 GB for a full tile at 20 m).
- Documentation: new Methods page with the equations of the reflectance, central wavelengths,
  geometry and memory footprint.

## v1.0.9 (2026-10-07)

- Faster loading: Sentinel-2 detector masks read once per band, nearest resampling of the angles
  by index lookup; Landsat angles and flags interpolated only when their grid differs from the bands,
  flags loaded once and on the subset window, vectorized reflectance conversion.
- Dask-backed products with `EOREADER_USE_DASK=1` (eager loading stays the default, as it is faster with EOReader).
- Landsat: valid angle pixels at the swath edges are no longer set to NaN.
- Angles stored as float32, Landsat `flags_l1` as uint32.
- Improved docstrings.

## v1.0.8 (2025-02-10)

- Fix xarray merge policy: `compat='override'`.

## v1.0.7

- Fix for new versions of xarray (>= 2024).

## v1.0.6 (2024-08-28)

- Fix for TIR bands (brightness temperature provided alongside reflectance for the VIS-NIR-SWIR bands).

## v1.0.5

- Add subset tool.

## v1.0.4

- Add thermal bands for Landsat 8 and 9.

## v1.0.3

- Working version for Landsat 8 and 9.

## v1.0.2

- Add documentation.

## v1.0.1

- Package for PyPI.

## v1.0.0

- First commit, from the S2driver package v1.0.6.
