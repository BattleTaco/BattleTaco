### Hi, I'm Michael

I'm a machine learning engineer working on computer vision. I find out why a model fails in production and fix it through the data, the evaluation, or the pipeline.

- **Most recently at Flock Safety**, I owned the training data and evaluation for license plate reading in a nationwide recognition model. I built a CLIP image search pipeline that finds production images like the ones a model gets wrong. It took targeted failures from about 0.2 F1 to 0.99 and became a standalone internal service.
- **Research on domain shift, with two sole-author papers under review.** In simulated radar, detectors trained on voids find bone-like targets but box the wrong echo, and the cause is echo geometry, not the polarity flip I expected. On museum photos, frozen DINOv2 and SigLIP 2 pick up the museum more than the fossil, even with the background cut out. ([paleo-gpr-ml](https://github.com/BattleTaco/paleo-gpr-ml))
- **CLIP hard-example mining, rebuilt in public** and tested against random and uncertainty sampling at the same label budget, 6 pre-registered runs on 2 datasets. It lifts the failing classes 2 to 10 points over random, mostly by spending more labels there, and the other classes pay about 2 points. ([clip-hard-example-mining](https://github.com/BattleTaco/clip-hard-example-mining), [DOI](https://doi.org/10.5281/zenodo.24983331))
- **[clip-failure-search](https://github.com/BattleTaco/clip-failure-search)** packages the variant that did best: give it a few failures and get the unlabeled images to label next. CLI, [browser demo](https://huggingface.co/spaces/battletaco/clip-failure-search) and [FiftyOne plugin](https://github.com/BattleTaco/clip-failure-search/tree/main/plugins/failure-search).
- **[nfl-receiver-openness](https://github.com/BattleTaco/nfl-receiver-openness)**, with two Georgia Tech teammates. After we fixed three silent bugs, our transformer ties a zero-parameter physics baseline. A negative result I'm proud of.
- **M.S. Computer Science (Machine Learning)** at Georgia Tech, part time.

**Tools:** Python, PyTorch, ONNX, CLIP, SigLIP, DINOv2, YOLOv8, RT-DETR, gprMax, Hugging Face, FiftyOne, scikit-learn, SQL, Snowflake, AWS, MLflow, Docker

I'm open to ML engineer roles in computer vision, multimodal, or edge ML, remote or in the Twin Cities.

[Portfolio](https://battletaco.github.io) · [LinkedIn](https://www.linkedin.com/in/michael-ramirez-ml/) · [ORCID](https://orcid.org/0009-0009-6923-1062)
