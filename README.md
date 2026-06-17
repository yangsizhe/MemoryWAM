
<p align="center">
  <h1 align="center"><strong>MemoryWAM: Efficient World Action Modeling with Persistent Memory</strong></h1>
  <p align="center">
    Sizhe Yang*, Juncheng Mu*, Tianming Wei, Chenhao Lu, Xiaofan Li, Linning Xu, Zhengrong Xue, Zhecheng Yuan, Dahua Lin, Jiangmiao Pang, Huazhe Xu
    <br>
    The Chinese University of Hong Kong, Tsinghua University, Zhejiang University
    <br>
    (* equal contribution)
  </p>
</p>

<div id="top" align="center">

[![arXiv](https://img.shields.io/badge/arXiv-XXXX.XXXXX-red)](https://arxiv.org/abs/XXXX.XXXXX)
[![Homepage](https://img.shields.io/badge/Homepage-%F0%9F%8C%90-blue)](https://yangsizhe.github.io/MemoryWAM/)

</div>


## Highlight

<div align="center">
    <img src="./asset/teaser.jpg" alt="teaser" width="90%">
</div>

**MemoryWAM** is a world action model with **efficient persistent memory** for robotic manipulation.

Its hybrid memory design combines recent frames, event-boundary anchors, and compact gist tokens, **reducing inference complexity from O(N) to O(N/d) while preserving long-range context**.

MemoryWAM **outperforms strong VLA and WAM baselines** on long-horizon, memory-dependent tasks in both simulation and the real world.


## The code will be released soon. Stay tuned!


## Citation

If you find our work helpful, please cite:

```bibtex
@article{yang2026memorywam,
  title={MemoryWAM: Efficient World Action Modeling with Persistent Memory},
  author={Yang, Sizhe and Mu, Juncheng and Wei, Tianming and Lu, Chenhao and Li, Xiaofan and Xu, Linning and Xue, Zhengrong and Yuan, Zhecheng and Lin, Dahua and Pang, Jiangmiao and Xu, Huazhe},
  journal={arXiv preprint arXiv:XXXX.XXXXX},
  year={2026}
}
```


## License

This repository is released under the [Apache 2.0 license](./LICENSE).
