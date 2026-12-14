# FaultSense AI — Local setup and deployment guide

**Important:** This page contains instructions; it is not the interactive FaultSense AI application. The application currently runs locally on your computer. GitHub Pages hosts only the static project case study. The Streamlit application has not been deployed to a public hosting service, so there is no public app URL yet.

## Before deploying

1. Run the app locally using the README instructions.
2. Run `python -m pytest -q` and confirm the expected regression suite passes.
3. Do not put private raw measurements, personal information, credentials or unapproved CWRU files in the repository.
4. Check that `models/` artifacts and `data/raw/` contents are ignored by `.gitignore`.
5. Confirm the hosting platform's memory, upload-size, temporary-storage and privacy limitations.

## Streamlit Community Cloud outline

1. Create a GitHub repository containing the source project (not raw measurements or local Joblib artifacts).
2. Sign in to Streamlit Community Cloud using an account you control.
3. Create a new app and select this repository: `pc23eeb0f05-ship-it/engineering-portfolio-v2`, branch `main`.
4. Set the **Main file path** to `faultsense-ai/app.py` (the app is inside the `faultsense-ai` subfolder, not at the repository root).
5. Install dependencies from `faultsense-ai/requirements.txt` if the hosting interface asks you to specify a dependency file; otherwise confirm that the platform detects the requirements file in the app folder.
6. Deploy the app, then open the public URL provided by the hosting platform and test the complete workflow with the synthetic demonstration dataset first.
5. Open the app URL provided by the hosting provider and test the complete workflow with the synthetic demonstration dataset first.
7. If real measurements are uploaded, verify the provider's data retention and privacy terms. Community-hosted app files should not be treated as durable storage for datasets or models.

## Persistence considerations

The current application stores model artifacts under the local `models/` directory and accepts user uploads into the current Streamlit session. Hosted environments may use ephemeral filesystems; model artifacts and datasets may disappear when an instance restarts. Persistent storage requires a deliberate external storage design and access controls, which are not implemented in this project.

## No deployment claim

The source environment used to prepare this project did not have Streamlit installed and could not install packages because network access was unavailable. The dashboard was statically validated but not launched in that environment. Install dependencies locally and launch with `python -m streamlit run app.py` before calling a local or hosted deployment verified.
