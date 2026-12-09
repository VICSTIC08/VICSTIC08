# Hi, I'm Victoria 🩶

**Software Engineering @ University of Waterloo** · ML × medical imaging · backend systems

### Featured projects
**[Cardiac MRI Segmentation](https://github.com/VICSTIC08/cardiac-mri-segmentation)** · PyTorch, pytest, GitHub Actions

A heart MRI model that knows when it's wrong.
- U-Net pipeline from raw MRI to ejection fraction, volumes and mass. Dice **0.947 / 0.914 / 0.905** (LV / RV / myocardium) on 50 held-out patients, within 0.012 of the 2017 ACDC challenge winner on every structure
- 3-model deep ensemble with temperature scaling cuts calibration error from **4.4% to 0.6%**. Its uncertainty ranks scans by how wrong they are (rank correlation 0.70)
- Catches corrupted scans (OOD AUROC up to **0.97**) and flags 6 of its 10 worst scans for review
- Ejection fraction within **2.3 points** of cardiologists, 49 of 50 patients on the right side of the heart failure cutoff

**[Drop](https://github.com/VICSTIC08/drop)** · Python, FastAPI, PostgreSQL, Redis, Docker, AWS · [live demo](https://52-14-9-145.sslip.io)

A flash-sale backend that stays correct under load and through crashes.
- 1,000 buyers, 100 units. **0 oversells in 5 of 5 runs**, on my laptop and on a live AWS server. The naive version oversold every time
- Benchmarked 5 concurrency controls with k6: row locks (`SELECT ... FOR UPDATE`), conditional `UPDATE`, a Redis Lua script and per-unit rows with `SKIP LOCKED`. `SKIP LOCKED` **doubled row-lock throughput** (3,142 vs 1,529 req/s) at **1/4 the p99**, reaching 89% of Redis with no second datastore
- Crash-safe checkout with idempotency keys and an outbox job queue (retries, backoff, dead-lettering). **0 lost orders and 0 double charges** across 60 `SIGKILL`s and 4,500 orders with up to 30% of payments failing
- Redis waiting room cut requests in flight from 1,000 to **21 at most**. 150 tests in CI

### Experience
- **WATonomous** · robot learning for Pioneer, a humanoid robot (imitation learning in MuJoCo)
- **Reverence Services** · Software Engineer, AI and ML. Trained, calibrated and shipped transaction categorization for a small-business accounting app (Python, Go)
- **University of Calgary** · Radiology Research Intern. 3-class cardiac fat segmentation on 400+ MRI scans (Dice 0.913)

### Research
- [**Uncertainty signaling in clinical AI**](https://doi.org/10.36227/techrxiv.176123594.47228957/v1) · solo-authored TechRxiv preprint (380 views, 133 downloads). The cardiac project above builds and tests its framework
- [**Hepatitis A & HDL cholesterol**](https://drive.google.com/file/d/1a6QpeDNEjbrXso0jkUWv0DvOnZLXj22u/view) · first-author paper on 4,855 NHANES participants, **1st regionally and 3rd nationally** of 400+ competitors

### Also
- Youreka Canada national exec, the only high schooler (200k+ views)
- 21-client ski coaching business (CSIA Level 2)
- RCM Level 8 piano

### my free time
gym · reading · photography · golf · sailing 

**Languages:** Python · Go · C · C++ · SQL · TypeScript · R · MATLAB  
**LinkedIn:** [linkedin.com/in/vicstic](https://linkedin.com/in/vicstic)
