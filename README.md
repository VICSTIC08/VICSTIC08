# Hi, I'm Victoria 🩶

**Software Engineering @ University of Waterloo**

### Featured projects
**[Cardiac MRI Segmentation](https://github.com/VICSTIC08/cardiac-mri-segmentation)** · PyTorch, U-Net, deep ensembles, temperature scaling, OOD detection
- End-to-end U-Net pipeline that measures ejection fraction from cardiac MRI within 2.3 points of cardiologists, within 0.012 Dice of the segmentation challenge winner
- A 3-model deep ensemble with temperature scaling cuts ECE from 4.4% to 0.6%, uncertainty ranks scans by true error (Spearman 0.70), and OOD detection flags corrupted scans (AUROC up to 0.97)

**[Drop](https://github.com/VICSTIC08/drop)** · Python, FastAPI, PostgreSQL, Redis, k6, Docker, AWS 
- Load-tested 5 concurrency controls with k6 (row locks, conditional UPDATE, Redis Lua, per-unit rows). Per-unit rows with SKIP LOCKED doubled the throughput of row locking at 1/4 the p99
- Made checkout crash-safe with idempotency keys and a Postgres job queue with retries and backoff, added a Redis waiting room to rate-limit buyers, and deployed it on AWS

### Research
- **Radiology Research Intern, University of Calgary**: 3-class cardiac fat segmentation on 400+ MRI scans (Dice 0.913)
- [**Epistemic Signaling Failures in Clinical AI**](https://doi.org/10.36227/techrxiv.176123594.47228957/v1) (solo author)
- [**Long-Term Lipid Signatures of Hepatitis A Infection**](https://drive.google.com/file/d/1a6QpeDNEjbrXso0jkUWv0DvOnZLXj22u/view) (first author)

### Also
- Youreka Canada national exec
- 21-client ski coaching business
- RCM Level 8 piano, CSIA Level 2, CANSAIL Level 4

### Hobbies
gym, reading, photography, golf, hiking 


**LinkedIn:** [linkedin.com/in/vicstic](https://linkedin.com/in/vicstic)

<img src="https://komarev.com/ghpvc/?username=VICSTIC08" width="1" height="1" alt="">
