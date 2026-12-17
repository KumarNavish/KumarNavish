[![Navish Kumar · What does a model forget as it learns? Try the alpine experiment.](https://raw.githubusercontent.com/KumarNavish/KumarNavish.github.io/6ebbf061cf335e1cad582c257a2d93dedcaefc7d/assets/trails.jpg)](https://kumarnavish.github.io/#trails)

I’m Navish, a PhD researcher at the University of Basel. I study what happens to a model’s earlier skills when we teach it something new.

Imagine updating your favourite walking app. It still predicts the times for your two usual walks perfectly. Then you take a steeper path and find yourself halfway up a hill when the app says you should be at the pass. **What did those first two walks fail to test?**

[Try the experiment](https://kumarnavish.github.io/#trails) · [Read the calculation](https://github.com/KumarNavish/KumarNavish.github.io/blob/master/modules/trails.mjs)

### What I’m trying to understand

My [first-author TMLR paper](https://arxiv.org/abs/2507.07853) asks when a learning rule is guaranteed to converge. A different question led me to continual learning. Even if an update goes exactly as planned, which old predictions have we changed along the way?

- **What did the model lose?** I [change the way a question is asked](https://kumarnavish.github.io/#project/forgetting) to see whether a skill that appears to be gone is still there.
- **What should it practise?** I study [when a model memorises its practice set](https://kumarnavish.github.io/#project/replay) and [which example might change a particular answer](https://kumarnavish.github.io/#project/influence).
- **What can a small update fix?** I study [what a low-rank adapter can learn from a teacher](https://kumarnavish.github.io/#project/adaptation). My [TiC-LM replication](https://kumarnavish.github.io/#project/time) asks which older information remains useful as the world changes.

### What I build

I like tools that let you go back and check something for yourself. In [CasePath](https://github.com/KumarNavish/casepath), that means following a decision back to a line in a document. In [Sciescape](https://github.com/KumarNavish/sciescape-research), it means looking around a generated place. In [Einstein Lab](https://github.com/KumarNavish/EinsteinLab-public), we asked whether a reader could interrupt a spoken explanation and return to the exact step that lost them. The [prototype review](https://github.com/KumarNavish/EinsteinLab-public/blob/main/docs/OPUS_FINAL_REVIEW.md) shows where that broke down.

[Publications](https://kumarnavish.github.io/#papers) · [Interactive archive](https://kumarnavish.github.io/#timeline) · [Email me](mailto:navish.kumar@unibas.ch)
