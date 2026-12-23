# GenomeX / Synaptix

GenomeX is a web application for exploring genomic variants. It combines a Next.js frontend with a FastAPI service that parses uploaded VCF or CSV data, retrieves variant annotations, and runs available tabular and graph-based machine-learning models. The interface presents variant classifications and confidence values, clinical feature scores, an interactive protein view, and downloadable reports.

> **Research/demo software only.** Results are computational predictions, not a medical diagnosis or clinical-grade interpretation. Do not use them to make health-care decisions without independent review by qualified professionals. The structure view is illustrative and should not be interpreted as a validated, variant-specific structural prediction.

## Repository layout

| Path | Purpose |
| --- | --- |
| `api.py` | FastAPI application, variant parsing and annotation, inference, and 3D rendering endpoints |
| `frontend/` | Next.js and React user interface |
| `models/` | Serialized CatBoost, Random Forest, and PyTorch model artifacts loaded by the API |
| `gnn-model-weights/` | Precomputed graph and embedding tensors used for some known genes and variants |
| `datasets/test-data/` | Example VCF and CSV inputs |
| `datasets/train-data/` | Training and annotation datasets |
| `python-notebooks/` | Notebooks used for model development and experimentation |

## Requirements

- Python 3.10 or later is recommended.
- Node.js and npm (use a Node.js release supported by the installed Next.js version).
- The Python packages imported by the API and required to load the serialized models: FastAPI, Uvicorn, `python-multipart`, PyTorch, PyTorch Geometric, joblib, CatBoost, scikit-learn, requests, pandas, NumPy, Biopython, SciPy, and Plotly.

There is currently no Python dependency manifest in the repository. Install PyTorch according to the official instructions for your operating system and hardware, then install PyTorch Geometric and the other API dependencies in the same environment. For example:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install fastapi "uvicorn[standard]" python-multipart torch torch-geometric joblib catboost scikit-learn requests pandas numpy biopython scipy plotly
```

The API uses CPU inference. Model files must remain at the paths shown in the repository layout because `api.py` loads them using paths relative to the working directory.

## Run locally

Start the backend from the repository root so its relative model paths resolve:

```bash
source .venv/bin/activate
python -m uvicorn api:app --reload --host 127.0.0.1 --port 8000
```

The API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

In another terminal, install and start the frontend:

```bash
cd frontend
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Connect the frontend to a local API

The frontend currently uses a hard-coded public tunnel URL for analysis and 3D rendering; it does not yet read an API URL from an environment variable. To use the local backend, replace that URL with `http://127.0.0.1:8000` in:

- `frontend/app/page.tsx` (analysis request)
- `frontend/components/genomex/results-dashboard.tsx` (3D-render iframe)

The backend currently allows cross-origin requests from any origin. Restrict CORS origins before exposing it beyond local development.

## Input formats

The upload interface accepts `.vcf`, `.vcf.gz`, and `.csv` files. While the interface can queue multiple files, the current page submits only the first selected file per analysis.

### VCF

The backend skips VCF header lines and reads the first five tab-separated columns of each variant row: chromosome, position, identifier, reference allele, and alternate allele. The identifier column is not used to construct the variant; the API forms a variant key as `CHROM:POS:REF:ALT`.

Gzipped VCF content is decompressed automatically when its bytes have the gzip signature.

Example:

```bash
curl -X POST http://127.0.0.1:8000/analyze_vcf \
  -F "file=@datasets/test-data/demo_patient_clinvar.vcf"
```

### CSV

The CSV parser looks for a variant column named `Variant_ID`, `variant_id`, or `VARIANT_ID`. Each value should use the format `CHROM:POS:REF:ALT`, for example `17:43092896:C:T`. Other columns are ignored by this inference path; annotations are retrieved by the API.

Example:

```bash
curl -X POST http://127.0.0.1:8000/analyze_csv \
  -F "file=@datasets/test-data/test_payloads.csv"
```

Both `/analyze_vcf` and `/analyze_csv` are aliases for the same upload handler and return JSON with a `results` array. Each result includes the variant ID, gene symbol when available, classification, confidence score, model confidence fields, and CADD, SIFT, and gnomAD allele-frequency features.

## API endpoints

| Method and path | Description |
| --- | --- |
| `POST /analyze_vcf` | Upload a VCF, VCF.GZ, or CSV file for variant analysis |
| `POST /analyze_csv` | Alias of `/analyze_vcf`; accepts the same input formats |
| `GET /render_3d/{gene_symbol}/{variant_id}` | Return an HTML Plotly protein visualization |
| `GET /docs` | Interactive FastAPI / OpenAPI documentation |

## How analysis works

1. The backend extracts variants from the uploaded file.
2. For each variant, it requests annotation information from Ensembl's Variant Effect Predictor service, including available frequency, SIFT, CADD, consequence, and gene information.
3. The tabular models use seven features: gnomAD allele frequency, SIFT score, CADD score, and indicators for nonsense, missense, synonymous, and splice-site consequences.
4. If the PyTorch model and relevant graph/embedding inputs are available, the backend also attempts graph-based inference. Otherwise, it falls back to tabular classification.
5. The frontend displays the returned results and can export a CSV and PDF report in a ZIP archive.

For some variants without precomputed graph and embedding files, the current backend uses a fixed AlphaFold structure as a proxy and a zero-valued sequence embedding. The 3D renderer also uses a fixed proxy structure and picks a display position from a hash of the variant ID. These fallback visuals are not variant-specific biological evidence. Annotation and structure retrieval require network access to the relevant external services.

## Model and data files

The API expects these files to be present:

- `models/genomex_catboost_final.pkl`
- `models/synaptix_RandomForest.pkl`
- `models/genomeX_hybrid_best.pth`
- Precomputed graph and variant embedding tensors under `gnn-model-weights/`

The tabular models are loaded together at API startup; if they cannot be loaded, the analysis endpoint returns a service-unavailable response. The PyTorch model is optional for the endpoint and is skipped when it is unavailable. The checked-in test files can be used to try the upload workflow; training datasets and notebooks are included for development reference.

## Data handling and limitations

- Uploaded data is processed by the backend. The backend sends variant coordinates to Ensembl for annotation and may request structure data from AlphaFold for graph fallback or rendering.
- The frontend currently points to a public tunnel URL until its API URLs are changed as described above. Review the destination before uploading any sensitive or identifiable genomic data.
- The API implementation has not been validated here for clinical use, prediction accuracy, large-file throughput, or production deployment.
- Model confidence values are model outputs and should not be treated as calibrated clinical probabilities.
- The current 3D fallback behavior should not be used to infer the structural impact of a variant.

## Development

Frontend scripts are defined in `frontend/package.json`:

```bash
cd frontend
npm run lint
npm run build
```

No Python test suite or Python dependency manifest is currently present in the repository.
