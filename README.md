I'm a Python developer near Paris. I work on back ends, mostly in Django, and on human-in-the-loop AI agents.

I spent nearly five years at Emencia, a web agency. With our sysadmin, I moved more than 50 Django projects from Ansible to Kubernetes. Some were over ten years old and still on Python 2.7. That meant Helm charts, GitLab CI pipelines and training for the teams.

I also worked on a platform where materials scientists run their calculations on a computing cluster, rebuilt the licence manager of a neurotech company, and helped stabilise a learning platform with 10,000 users.

These days I build my own projects. You can look at each of them in the browser:

| [![django-reststroke](https://django-reststroke.readthedocs.io/en/latest/_static/preview.png)](https://django-reststroke.readthedocs.io/en/latest/#clip) | [![saysold](https://tryph0n.github.io/saysold/preview.png)](https://tryph0n.github.io/saysold/) |
| --- | --- |
| [![priceblind](https://tryph0n.github.io/priceblind/img/partage.png)](https://tryph0n.github.io/priceblind/) | [![hybrid-tracker](https://tryph0n.github.io/hybrid-tracker/preview.png)](https://tryph0n.github.io/hybrid-tracker/en/) |
| [![public-money-fr](https://tryph0n.github.io/public-money-fr/preview.png)](https://tryph0n.github.io/public-money-fr/depenses.html) | |

**django-reststroke** &nbsp; [![Video](badges/video.svg)](https://django-reststroke.readthedocs.io/en/latest/#clip) [![Docs](badges/docs.svg)](https://django-reststroke.readthedocs.io/en/latest/) [![PyPI](badges/pypi.svg)](https://pypi.org/project/django-reststroke/) [![Code](badges/code.svg)](https://github.com/tryph0n/django-reststroke)<br>
An AI agent asks before it acts, and a rule or a person says yes or no. An approved call is checked again under a database lock and never sent twice, even after a crash. Alpha.

**saysold** &nbsp; [![Site](badges/site.svg)](https://tryph0n.github.io/saysold/) [![Code](badges/code.svg)](https://github.com/tryph0n/saysold)<br>
Tells a clothing wholesaler which customers owe him money, and since when. A sale typed without network is sent later and counts once. First version, no real business uses it yet.

**priceblind** &nbsp; [![Site](badges/site.svg)](https://tryph0n.github.io/priceblind/) [![Docs](badges/docs.svg)](https://github.com/tryph0n/priceblind/tree/main/docs) [![Code](badges/code.svg)](https://github.com/tryph0n/priceblind)<br>
Advises the customers of an online shop, with prices that come from the catalogue. Plain code reads each sentence of the AI and removes the prices and promises it recognises. A [test bench](https://github.com/tryph0n/priceblind/tree/main/benchmarks) asks different models the same questions and counts their mistakes. Not open to real customers yet. Page in French.

**hybrid-tracker** &nbsp; [![Site](badges/site.svg)](https://tryph0n.github.io/hybrid-tracker/en/) [![Docs](badges/docs.svg)](https://hybrid-tracker.readthedocs.io/en/latest/) [![Data, licence CC BY-NC 4.0](badges/data-cc-by-nc.svg)](https://huggingface.co/datasets/sam-bot/europe-hybrid-incidents-nc) [![Code](badges/code.svg)](https://github.com/tryph0n/hybrid-tracker)<br>
Drone, sabotage and cyber incidents recorded in Europe, in one table that anyone can filter or download. Reported, confirmed and attributed are separate fields. The pipeline runs every day. The Docker image of the app is scanned and signed before it goes online, and a [runbook](https://github.com/tryph0n/hybrid-tracker/blob/main/docs/operations.md) says what to do when a step fails.

**public-money-fr** &nbsp; [![Site](badges/site.svg)](https://tryph0n.github.io/public-money-fr/depenses.html) [![Docs](badges/docs.svg)](https://public-money-fr.readthedocs.io/en/latest/) [![Data, licence Etalab 2.0](badges/data-etalab.svg)](https://huggingface.co/datasets/sam-bot/public-money-core) [![Code](badges/code.svg)](https://github.com/tryph0n/public-money-fr)<br>
What the French Parliament voted and what the State spent, programme by programme. If a source file changes, the data built from it waits until a person has checked the file. Pre-release, site in French.

AI agents write the code, in a [workflow I designed](https://github.com/tryph0n/hybrid-tracker#how-it-is-built). I'm the human in the loop: the design decisions are mine.

[LinkedIn](https://www.linkedin.com/in/samysaad) · [Hugging Face](https://huggingface.co/sam-bot)
