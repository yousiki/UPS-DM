# UPS-DM

> [!NOTE]
> **This is a lightly modified copy of the original MATLAB code by Paolo Favaro and Thoma Papadhimitri**, packaged to run in GNU Octave via Docker for my own experiments. It is now archived.
> All credit for the method, code and data goes to the original authors (see [Credits](#credits)). The original code has no license; see [LICENSE](LICENSE).

This is the code for [A Closed-Form Solution to Uncalibrated Photometric Stereo via Diffuse Maxima](https://www.cvg.unibe.ch/media/project/papadhimitri/CVPR2012/index.html), adapted for personal usage.

## Usage

First build the docker image, or pull from ghcr.io:

```bash
docker build -t ups-dm:latest .
# or
docker pull ghcr.io/yousiki/ups-dm:latest
docker tag ghcr.io/yousiki/ups-dm:latest ups-dm:latest
```

Then run the docker container:

```bash
docker run -it --rm \
    -v "$(pwd)/data:/workspace/data" \
    ups-dm:latest \
    octave Run_LDR_Method.m \
    data/octopus.mat \
    data/octopus_output.mat
```

## Credits

- Method, code (`src/`) and pre-processed datasets (`data/`): Paolo Favaro and Thoma Papadhimitri, *A Closed-Form Solution to Uncalibrated Photometric Stereo via Diffuse Maxima*, CVPR 2012. Original code and project page: <https://www.cvg.unibe.ch/media/project/papadhimitri/CVPR2012/index.html>.
- `src/uncalibrated_photometric_stereo.m` implements the integrability-based method of A. L. Yuille and D. Snow, *Shape and Albedo from Multiple Images using Integrability*, CVPR 1997.
- If you use this code, please cite the original paper:

```bibtex
@inproceedings{favaro2012closed,
  title     = {A Closed-Form Solution to Uncalibrated Photometric Stereo via Diffuse Maxima},
  author    = {Favaro, Paolo and Papadhimitri, Thoma},
  booktitle = {IEEE Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2012}
}
```

## What I changed

- `Dockerfile` based on `ghcr.io/gnu-octave/octave` with the `image`, `control` and `signal` packages, published to `ghcr.io/yousiki/ups-dm` by GitHub Actions.
- `src/Run_LDR_Method.m` takes the input and output `.mat` paths as arguments and saves results in MATLAB 7 format.

## License

The original authors did not publish a license, so the original code and data remain theirs; only my own modifications are under MIT. See [LICENSE](LICENSE).
