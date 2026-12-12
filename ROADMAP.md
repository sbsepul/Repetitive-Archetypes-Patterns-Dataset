# Repetitive Patterns Dataset roadmap

The goal is to let a researcher reproduce one segmentation result from the [paper](https://doi.org/10.1145/3694789) on a clean machine and inspect how the split affects it. These milestones are proposed work. The [v1.0 files](https://github.com/sbsepul/Repetitive-Archetypes-Patterns-Dataset/releases/tag/v1.0) remain the reference for earlier experiments.

## 1. Make the first run reliable

- [ ] Trace the license for the original meshes, textures, annotations and derived files. The README cites CC BY-SA 4.0 while `convert.py` writes CC BY-NC-SA 4.0. Record the source for each decision and align the citation and exported metadata before distributing another copy.
- [ ] Check the upstream archive and the existing v1.0 mirror. Document the expected directory tree and SHA-256 for each verified input. Fix `download_data.sh` so extraction and cleanup use the same directory. Test a missing URL, a corrupted file and a second run.
- [ ] Document a tested Python environment. Separate conversion dependencies from the optional FiftyOne viewer. Match the README to the generated `annotations.json` filename.
- [ ] Make `visualize.py` read the supplied culture and shape paths and handle missing optional metadata. Add a smoke test with an original synthetic texture and two polygons.

**Acceptance test** — A clean environment can convert the fixture, open the result with and without optional metadata and repeat the run without altering source files.

## 2. Make the benchmark reproducible

- [ ] Document why vessel 0056 is excluded in `convert.py`. Publish the source and output counts separately, including skipped cases and small cropped regions.
- [ ] Store ordered vessel IDs, crop IDs, random seed and split strategy in a manifest. Preserve the standard split and explicitly report shared vessels. Assert that zero-shot validation has no vessel in common with training.
- [ ] Run fixture checks on every pull request. Validate image references, mask bounds, category IDs, COCO polygon and RLE output, and YOLO polygon conversion. Return a clear message for unsupported RLE to YOLO conversion.
- [ ] Provide an evaluation command for the released weights. Record environment, model checksum, thresholds and mask AP at IoU 0.50 and 0.50–0.95 for each applicable split. Include one failure example.

**Acceptance test** — Two clean runs produce identical split manifests and matching metrics within a documented tolerance. Publish the commands alongside the results.

## 3. Let people inspect annotations before downloading

- [ ] Build a [FiftyOne remote Zoo loader](https://docs.voxel51.com/dataset_zoo/remote.html) using [the COCO example](https://github.com/voxel51/coco-2017). Start with the synthetic fixture, then add verified release assets and filters for vessel, culture and split.
- [ ] After checking redistribution terms, prepare a [Hugging Face image dataset](https://huggingface.co/docs/hub/datasets-image) with thumbnails, masks, attribution and split metadata. Keep texture previews and meshes in separate configurations.
- [ ] Add a small portfolio example that toggles the original texture, human annotations and model prediction. Include a citation, version and link back to the exact release.

**Acceptance test** — A visitor can inspect one example without installing Python. A researcher can load the same example by ID and recover the same mask.

## Ways to contribute upstream

- [FiftyOne #5651](https://github.com/voxel51/fiftyone/issues/5651) documents missing holes in rendered polygons. Reproduce it on the latest version with a synthetic ring mask and compare the browser with the exported image. Offer the fixture as a regression test if the discrepancy remains.
- [Hugging Face Datasets #8956](https://github.com/huggingface/datasets/issues/8956) covers 3D models with more textures than meshes. Test [the existing detection change](https://github.com/huggingface/datasets/pull/8962) with one textured vessel and a texture-only control. Report the inferred feature types and versions.

Check current issue status and the project's contribution guide before opening a pull request. Use synthetic data for public bug reports.
