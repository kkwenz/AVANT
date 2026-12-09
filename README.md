<p align="center">
  <img src="logo/icon.png" align="center" width="40%">

  <h2 align="center"><strong>AVANT: Agentic Audio-Video Editing <br/> with Attention Control</strong></h2>

  <p align="center">
      <a href="https://kkwenz.github.io/" target="_blank">Wen Zhang</a>&nbsp;&nbsp;&nbsp;
      <a href="https://www.jiacongxu.net/" target="_blank">Jiacong Xu</a>&nbsp;&nbsp;&nbsp;
      <a href="https://bugjudger.github.io/" target="_blank">Dingqiang Ye</a>&nbsp;&nbsp;&nbsp;
      <a href="https://engineering.jhu.edu/faculty/vishal-patel/" target="_blank">Vishal M. Patel</a>
  <br />
  Johns Hopkins University
  </p>
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.08199">
    <img src="https://img.shields.io/badge/ArXiv-2612.08199-B31B1B?style=flat-square&logo=arxiv" alt="Paper">
  </a>
  <a href="https://kkwenz.github.io/AVANT/">
    <img src="https://img.shields.io/badge/Project-Website-blue?style=flat-square&logo=googlechrome" alt="Project Website">
  </a>
  <a href="https://github.com/kkwenz/AVANT">
    <img src="https://img.shields.io/badge/GitHub-Code-006400?style=flat-square&logo=github" alt="GitHub">
  </a>
  <a href="https://huggingface.co/datasets/Kkkelsey/AVANT_Bench">
    <img src="https://img.shields.io/badge/Hugging%20Face-Dataset-green?style=flat-square&logo=huggingface" alt="Hugging Face Dataset">
  </a>
</p>

---

`AVANT` (**A**gentic **V**ideo-**A**udio Editing with Atte**N**tion Con**T**rol) is a training-free framework that couples agentic orchestration with attention control, turning natural-language instructions into precise, synchronized audio-video edits.
- To the best of our knowledge, AVANT is the first fully training-free agentic framework for joint audio-video editing. It unifies heterogeneous audio, video, and joint editing tasks within a single system through multimodal understanding, adaptive planning, and tool orchestration.
- We develop a task-adaptive attention control mechanism that selectively modulates self-attention within a task-dependent window of denoising steps, operating on the representations of pretrained audiovisual models at inference time.
- We build AVANT-Bench, a benchmark of 265 samples spanning 16 video-only, audio-only, and joint audio-video editing tasks, with a multi-dimensional evaluation protocol of 8 metrics that combines conventional measures with MLLM-based judgment.
- Experiments on AVANT-Bench and existing benchmarks show that AVANT consistently outperforms prior methods in both joint audio-video and video-only editing.


## :clapper: AVANT Pipeline
| <img src="pipeline.png" align="center" width="98%"> |
| :-- |
| AVANT consists of two stages: (i) Perception-grounded planning: a planner decomposes the instruction into a subtask and queries a perception module, which grounds the request in an audio-visual context of the source clip (sound events, their sources, on-/off-screen status, and timing). From this context the planner composes an editing plan that calls only the tools the edit needs; (ii) Execution: the plan edits the first frame, optionally invokes audio tools and target masks, and drives a frozen audio-video generation model (MiniMax H3) with the source video and audio as reference. Task-adaptive attention control selectively reweights attention between reference and target audio-video tokens within a task-dependent window of denoising steps, yielding an edited video and audio that stay in sync. |


## :fire: News
- 2026.12 Our paper is released on [arXiv](https://arxiv.org/abs/2612.08199)!
- 2026.12 [AVANT-Bench](https://huggingface.co/datasets/Kkkelsey/AVANT_Bench) is released on Hugging Face!


## :bookmark_tabs: Outline

- [AVANT Pipeline](#clapper-avant-pipeline)
- [News](#fire-news)
- [Contact](#contact)
- [License](#license)
- [Citation](#citation)
- [Acknowledgements](#acknowledgements)


## Contact

For questions, feedback, or collaboration opportunities, please contact:

**Email**: [wzhan156@jh.edu](mailto:wzhan156@jh.edu)


## License

The code in this repository is released under the [Apache License 2.0](LICENSE).

AVANT-Bench is released under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) for non-commercial research use, subject to the licenses of its upstream sources (see the [dataset card](https://huggingface.co/datasets/Kkkelsey/AVANT_Bench)).


## Citation
If you find this work helpful for your research, please kindly consider citing our paper:

```bibtex
@article{zhang2026avant,
  title={AVANT: Agentic Audio-Video Editing with Attention Control},
  author={Zhang, Wen and Xu, Jiacong and Ye, Dingqiang and Patel, Vishal M},
  journal={arXiv preprint arXiv:2612.08199},
  year={2026}
}
```


## Acknowledgements

Most source clips in AVANT-Bench are selected from the following datasets. For some of the selected clips, we rewrote or adapted the original editing instructions to fit the AVANT-Bench task taxonomy. We thank the authors for making these datasets publicly available:
- JAVEditBench from [JAVEdit: Joint Audio-Visual Instruction-Guided Video Editing with Agentic Data Curation](https://arxiv.org/abs/2606.03168) ([dataset](https://huggingface.co/datasets/Coraxor/JAVEdit-100k))
- [AVE-Compass: Towards Holistic Evaluation for Audio-Video Editing Abilities](https://arxiv.org/abs/2607.24821) ([dataset](https://huggingface.co/datasets/NJU-LINK/AVE-Compass-v2))
- InsAVE-80K from [InstructAV2AV: Instruction-Guided Audio-Video Joint Editing](https://arxiv.org/abs/2605.18467) ([dataset](https://huggingface.co/datasets/suimu/InsAVE-80K))

We also thank [MiniMax](https://www.minimax.io) for open-sourcing [MiniMax H3](https://huggingface.co/MiniMaxAI/MiniMax-H3), which serves as the audio-video generation backbone of AVANT and was used to generate the remaining AVANT-Bench clips.
