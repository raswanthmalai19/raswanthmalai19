<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Raswanthkrishna M" src="assets/header-light.svg" width="100%">
</picture>

I'm a final year B.Tech student in Artificial Intelligence at Amrita Vishwa Vidyapeetham, Coimbatore. I build things with machine learning, and I try to write down where they fail as carefully as where they work.

Right now I'm building Zeno, a mobile app that turns the promises you make into reminders and follows up on them. It isn't public yet.

[Portfolio](https://raswanthkrishnaportfolio.vercel.app) · [LinkedIn](https://www.linkedin.com/in/raswanthkrishna-m-607a032b6/) · [X](https://x.com/RASWANTH_MALAI) · [ORCID](https://orcid.org/0009-0003-8303-4854) · [Credly](https://www.credly.com/users/raswanthkrishna-m) · [PyPI](https://pypi.org/project/tensorquantlib/)

## Start with these

**[MACHER](https://github.com/raswanthmalai19/Macher-v1)** is an Android app that listens to a call on speaker and warns you when it sounds like a scam. An early version rated a genuine bank call as dangerous, so now a red warning needs the caller's exact words, and plain code checks that they were really said. In the last test on typed scripts, no genuine call got a red warning in 30 runs, but 8 of 30 scam runs were missed. It finished in the top 10% of the AWS 10,000 AIdeas competition. [Demo](https://www.youtube.com/watch?v=3nF1vkQZ5SY) · [Test results](https://github.com/raswanthmalai19/Macher-v1/blob/main/evaluation/README.md)

**[TensorQuantLib](https://github.com/raswanthmalai19/TensorQuantLib)** is an options pricing library on PyPI. The autodiff engine and the tensor train compression are written on NumPy and SciPy alone. A smooth price table for five assets shrinks from 5.79 MB to 4 KB, and a noisy one from a simulation hardly shrinks at all. There is a page on [where not to trust it](https://github.com/raswanthmalai19/TensorQuantLib/blob/main/LIMITATIONS.md).

**[μSAM on LIVECell](https://github.com/raswanthmalai19/MIP-LIVECELL)** started as a course project. A teammate and I took 11 claims from a Nature Methods paper on cell segmentation and tested each one again. All 11 held up. On the way we found that the public loading code was dropping values the model had learned, and fixing one line moved the score from 0.301 to 0.324. The new decoder I designed added only 0.0025 on top of that.

**[InterviewSense](https://github.com/raswanthmalai19/interviewsense-communication-model)** listens to a spoken interview answer and measures pauses, pace, pitch and filler words. Its fluency model was trained on 250 speakers, and nobody in the training set is in the test set.

## More work

**Language models**

- [ARIA](https://github.com/raswanthmalai19/ARIA-ADAPTIVE-RUNTIME-INTELLIGENCE-ARCHITECTURE): skips layers and switches between small and large models to match how hard the prompt is (MLX, Apple Silicon)
- [Multi-LLM orchestration](https://github.com/raswanthmalai19/hardware-aware-multi-llm-orchestration): sends each prompt to the local model that suits it and your hardware (Ollama, ChromaDB)
- [News Summarizer](https://github.com/raswanthmalai19/news-summarizer-bart-lora): TF-IDF and BART summaries, with a LoRA training script
- [TamilScript AI](https://github.com/raswanthmalai19/tamilscrpit-nlp): reading old Tamil inscriptions

**Money and risk**

- [ReconQ](https://github.com/raswanthmalai19/Reconq-Razorpay): payment matching that asks for more certainty as the amount grows (Razorpay AI Buildathon 2026)
- [EVALIX](https://github.com/raswanthmalai19/EVALIX): credit scoring that explains each decision and shows what would change it
- [VORq](https://github.com/raswanthmalai19/VORq--Vectorized-Ontology-for-Risk-Quantification): how a war, a pandemic or a sanction could spread through sectors and companies

**Vision and hardware**

- [VisionQA](https://github.com/raswanthmalai19/VisionQA): tests a website from a goal written in plain English (Gemini Live Agent Challenge)
- [FingerForge](https://github.com/raswanthmalai19/fingerforge-Hand-sculpted-3D-construction): building with 3D blocks by pinching the air in front of a webcam
- [Pest detection robot](https://github.com/raswanthmalai19/robotics-pest-detection): a two wheel Raspberry Pi robot that recognises pests
- [VisionCraft](https://github.com/raswanthmalai19/VisionCraft-Text-to-Comic-Video-Generator): turns text into comic strips and short videos

**Data**

- [Ghost Data Audit](https://github.com/raswanthmalai19/Ghost-Data-Audit): checks whether deleted data is really gone from backups, logs and exports
- [GreenCluster](https://github.com/raswanthmalai19/GreenCluster-Carbon-Optimized-Workload-Forecasting): forecasting load on the 95 million row Alibaba cluster trace so jobs can run when power is cleaner
- [EV charger placement](https://github.com/raswanthmalai19/EV-Charging-Station-Network-Optimization): choosing sites with integer programming
- [PredictCart](https://github.com/raswanthmalai19/PredictCart): Amazon India price prediction from text and product data
- [MOODSYNC](https://github.com/raswanthmalai19/MOODSYNC): recommendations by mood (Auraflix Hackathon)
- [Virus signature detection](https://github.com/raswanthmalai19/fla-virus-detection): malware scanning with KMP, Aho-Corasick and DFA matching

I've also co-authored three papers on farming, climate and migration data. They're on [ORCID](https://orcid.org/0009-0003-8303-4854).

## What I work with

Mostly Python. PyTorch, Hugging Face and scikit-learn for models, FastAPI and AWS to run them, Ollama and MLX when they have to stay on a laptop, and Flutter for Zeno.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/snake-dark.svg">
  <img alt="A snake eating my contribution graph" src="assets/snake.svg" width="100%">
</picture>
