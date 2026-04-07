

<!-- Project Logo -->
<br />
<div align="center">
  <a href="https://github.com/othneildrew/Best-README-Template">
    <img src="images/logo.png" alt="Logo" width="600" height="320">
  </a>

  <h1 align="center"> Monocular Depth and Ego-Motion Estimation with Road Normal Correction under Dynamic Road Conditions
</h1>

  <p align="center">
    <br />
    <a href="https://github.com/othneildrew/Best-README-Template"><strong>View Paper » </strong></a> 
    <br />
    <br />
    <a href="https://github.com/othneildrew/Best-README-Template">View Demo</a>
    ·
    <a href="https://github.com/othneildrew/Best-README-Template/issues">Report Bug</a>
    ·
    <a href="https://github.com/othneildrew/Best-README-Template/issues">Request Feature</a>
  </p>
</div>

<!-- About This Project -->
## Demo

[Click to View Demo](https://www.youtube.com/watch?v=MXL8E_asOkI)

<div align="center">
  <a href="https://www.youtube.com/watch?v=MXL8E_asOkI">
    <img src="./images/example_preview.jpg" alt="Paper Demo" style="width:100%;">
  </a>
  <p><b>Video: Demo of Our Method</b></p>
</div>

<p align="right">(<a href="#top">Back to Top</a>)</p>

### Dependencies

These requirements are not strictly mandatory in principle, but there may be some differences (untested):


  * ubuntu 20.04
  * python 3.10+
  * CUDA 11.7+


### Installation

```sh
git clone https://github.com/jiaka/Project-Name.git
conda create -n ELDepth_xIPM python=3.10
conda install pytorch==2.1.0 torchvision==0.16.0 pytorch-cuda=12.1 -c pytorch -c nvidia
pip intall -r requirements_ELDepth.txt

# Enter the xlstm project and install using the cuda121 environment
git clone https://github.com/NX-AI/xlstm.git 
cd xlstm
pip install -e .
```
If xlstm is difficult to install in the ELDepth environment, you can create a separate environment to run xIPM.



<p align="right">(<a href="#top">Back to Top</a>)</p>


<!-- Roadmap -->
## Roadmap

- [x] readme.md
- [x] xIPM benchmark dataset
- [ ] Evaluation and inference code
- [ ] xIPM training code
- [ ] ELDepth training code



<p align="right">(<a href="#top">Back to Top</a>)</p>




<!-- License -->
## License

Distributed under the MIT License. See [LICENSE.txt](LICENSE.txt) for more information.


<p align="right">(<a href="#top">Back to Top</a>)</p>


<!-- Acknowledgments -->
## Acknowledgments

* [litemono](https://github.com/noahzn/Lite-Mono)
* [NMRF](https://github.com/aeolusguan/NMRF)
* [OpenStereo](https://github.com/XiandaGuo/OpenStereo)
* [ground_normal_filter](https://github.com/manymuch/ground_normal_filter.git)
* [RoboDepth](https://github.com/worldbench/RoboDepth)
* [SNE-RoadSeg](https://github.com/hlwang1124/SNE-RoadSeg)
* [xlstm](https://github.com/NX-AI/xlstm)
* [lstmkf_ICCV2017](https://github.com/Seleucia/lstmkf_ICCV2017)

<p align="right">(<a href="#top">Back to Top</a>)</p>


