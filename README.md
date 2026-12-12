### Hi, I'm Michael

I'm a machine learning engineer working on computer vision. Most of my work is figuring out why a model fails in production, then fixing it through the data, the evaluation, or the pipeline.

- **Most recently at Flock Safety**, I owned the training data and evaluation for license plate reading and state classification in a nationwide recognition model. I built a CLIP image search pipeline that starts from a failure case, mines thousands of similar production images, and turns them into training data. It took targeted failure cases from about 0.2 F1 to 0.99 and became a standalone internal service.
- **On the side I do independent research** on domain shift in fossil detection, with every experiment pre-registered, and both studies are now sole-author papers under review. On simulated ground-penetrating radar, 225 detectors trained on voids find bone-like targets but box the wrong echo, and the cause is echo geometry, not the polarity flip I expected (*Journal of Applied Geophysics*, under review). On real museum photos, frozen DINOv2 and SigLIP 2 lose about 0.3 balanced accuracy on a museum they never saw, and cutting the fossil out of its background doesn't fix it: most of the museum signal lives in the outline. ([paleo-gpr-ml](https://github.com/BattleTaco/paleo-gpr-ml))
- **I rebuilt my production CLIP mining idea from scratch on public data** and tested it against random and uncertainty sampling at the same label budget, five pre-registered runs on VMMRdb and one on Stanford Cars. It does fix the failing classes, but mostly by spending more labels on them, and the other classes pay about 2 points. On Stanford Cars it beat random and uncertainty by about 10 points, but not clearly more than CLIP's text side alone. ([clip-hard-example-mining](https://github.com/BattleTaco/clip-hard-example-mining), [DOI](https://doi.org/10.5281/zenodo.24983331))
- **The variant that won is a small open-source tool**, [clip-failure-search](https://github.com/BattleTaco/clip-failure-search): drop in a few failures and get the unlabeled images to label next. It has a CLI, a local web app, an [in-browser demo](https://huggingface.co/spaces/battletaco/clip-failure-search) and a [FiftyOne plugin](https://github.com/BattleTaco/clip-failure-search/tree/main/plugins/failure-search).
- **I care more about results that reproduce than results that impress.** My NFL transformer project is a negative result I'm proud of: after fixing three silent bugs, it ties a zero-parameter physics baseline. ([nfl-receiver-openness](https://github.com/BattleTaco/nfl-receiver-openness))
- **M.S. Computer Science (Machine Learning)** at Georgia Tech, in progress.

**Tools:** Python, PyTorch, ONNX, CLIP, SigLIP, DINOv2, YOLOv8, RT-DETR, gprMax, Hugging Face, FiftyOne, scikit-learn, SQL, Snowflake, AWS, MLflow, Docker

I'm open to ML engineer roles in computer vision, multimodal, or edge ML, remote or in the Twin Cities.

[Portfolio](https://battletaco.github.io) · [LinkedIn](https://www.linkedin.com/in/michael-ramirez-ml/) · [ORCID](https://orcid.org/0009-0009-6923-1062)
