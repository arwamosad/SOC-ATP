# SOC-ATP release verification

The application uses a calibrated Random Forest for analyst triage and scores
held-out incidents over localhost. The benchmark evidence documents the data
license, split-before-fit and leakage checks, EDA, Logistic Regression
baseline, tuned Random Forest and LightGBM comparison, classification and
ranking metrics, threshold cost analysis, estimated workload, SHAP error
analysis and drift robustness. The original course brief was reviewed privately.
It requires team roles, a contribution record and individual oral defense.
Team members must supply their own evidence and take part in the defense.

The local suite passed 14 tests, frontend lint, TypeScript and the production
build. Chromium verified 50 page, theme and viewport layouts with external
requests monitored, real SHAP and a single 20,000-row upload with exact ranked
CSV export. The original champion and measured artifacts passed their
previously established checksums.

The executed notebook has seven saved hosted CPU execution counters and
outputs. It evaluates frozen artifacts. The notebook instructions describe
a separate training reproduction workflow.

Windows launchers target Windows 10/11 x64 with Python 3.12 and Node.js 22.
The Windows CI job installs dependencies, runs source tests, builds the
frontend and checks safe launcher behavior from a relocated Unicode path.
Full Windows desktop use and model inference require separate execution
evidence using the complete archive.

A fresh macOS extraction in a path containing non-English characters installed
dependencies and built the frontend. Browser checks exercised administrator
authentication, feedback, development-pool isolation, actual candidate
training, promotion, rollback and persistence after restart. All three
packaged CSV sizes returned every expected key via the real champion. The
primary launchers passed startup, duplicate startup and shutdown. The
Streamlit backup passed readiness and shutdown.

The initial Windows runner completed dependency installation, Python tests,
frontend lint, TypeScript, build and relocated launcher checks successfully.
See [Windows CI evidence](https://github.com/mekkawy777/SOC-ATP/actions/runs/50603552580).
The release-triggered job is configured to verify real packaged model
inference after publication.

The proposal contains one page and the technical report contains twelve.
The PDF report was rendered and visually reviewed. Both PowerPoint files retain speaker notes on all 18 slides. All 18 slides
were rendered in LibreOffice Impress and visually inspected.
