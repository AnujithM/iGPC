<h1 align="center">iGPC</h1>
<h3 align="center">Generative Motion Priors for Object-Aware Humanoid Interaction</h3>

<p align="center">
  <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Muraleedharan,+A">Anujith Muraleedharan</a><sup>1</sup> ·
  <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Butt,+A+A">Abdul Ahad Butt</a><sup>1</sup> ·
  <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Fey,+N">Nolan Fey</a><sup>2</sup> ·
  <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Prabhu,+Y">Yash Prabhu</a><sup>2</sup><br>
  <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=H,+A+J">Anamika J H</a><sup>1</sup> ·
  <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Felber,+S">Sandor Felber</a><sup>2</sup> ·
  <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Rahme,+M">Maurice Rahme</a><sup>2</sup> ·
  <a href="https://arxiv.org/search/cs?searchtype=author&amp;query=Laptev,+I">Ivan Laptev</a><sup>1</sup>
</p>

<p align="center">
  <sup>1</sup> Mohamed bin Zayed University of Artificial Intelligence (MBZUAI) &nbsp;·&nbsp;
  <sup>2</sup> Minerva Humanoids, Inc.
</p>

<p align="center">
  <strong><a href="https://anujithm.github.io/iGPC/">Project page</a></strong> &nbsp;|&nbsp;
  <strong><a href="https://arxiv.org/abs/2610.08120">arXiv</a></strong> &nbsp;|&nbsp;
  <strong><a href="https://anujithm.github.io/iGPC/#project-film">Project film</a></strong>
</p>

<p align="center">
  <a href="https://anujithm.github.io/iGPC/#project-film"><img src="assets/films/project-film-017.jpg" width="100%" alt="Watch the iGPC project film: the Unitree G1 stands in front of a sofa."></a>
</p>

**iGPC** teaches a humanoid *where to make contact* while retaining a pretrained prior for *how to move*. In simulation, task-specific experts learn to reach for a rail, brace against it after a push, and push a box. On the Unitree G1, perceptive students use onboard depth, LiDAR, and proprioceptive history to reproduce the experts’ motion tokens and joint targets without a reference motion at execution time.

## Code and demos

Code is coming soon. In the meantime, [try rail stabilization in your browser](https://anujithm.github.io/iGPC/#rail-lab) or [watch the real-robot demonstrations](https://anujithm.github.io/iGPC/#real-world).

## Citation

```bibtex
@misc{muraleedharan2026igpc,
  title         = {{iGPC}: Generative Motion Priors for Object-Aware Humanoid Interaction},
  author        = {Anujith Muraleedharan and Abdul Ahad Butt and Nolan Fey and
                   Yash Prabhu and Anamika J H and Sandor Felber and
                   Maurice Rahme and Ivan Laptev},
  year          = {2026},
  eprint        = {2610.08120},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  doi           = {10.48550/arXiv.2610.08120},
  url           = {https://arxiv.org/abs/2610.08120}
}
```

## Acknowledgments

We thank the teams behind [SuperMimic](https://github.com/HybridRobotics/supermimic), [GPC](https://xbpeng.github.io/projects/GPC/), [ProtoMotions](https://github.com/NVlabs/ProtoMotions), and [SONIC](https://github.com/NVlabs/GR00T-WholeBodyControl) for sharing their research and open-source tools.
