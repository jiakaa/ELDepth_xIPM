

<!-- 项目 LOGO -->
<br />
<div align="center">
  <a href="https://github.com/othneildrew/Best-README-Template">
    <img src="images/logo.png" alt="Logo" width="600" height="320">
  </a>

  <h1 align="center"> Monocular Depth and Ego-Motion Estimation with Road Normal Correction under Dynamic Road Conditions
</h1>

  <p align="center">
    <br />
    <a href="https://github.com/othneildrew/Best-README-Template"><strong>查看论文 » </strong></a> 
    <br />
    <br />
    <a href="https://github.com/othneildrew/Best-README-Template">查看 Demo</a>
    ·
    <a href="https://github.com/othneildrew/Best-README-Template/issues">反馈 Bug</a>
    ·
    <a href="https://github.com/othneildrew/Best-README-Template/issues">请求新功能</a>
  </p>
</div>

<!-- 关于本项目 -->
## Demo

[点击查看 Demo](https://www.youtube.com/watch?v=MXL8E_asOkI)

<div align="center">
  <a href="https://www.youtube.com/watch?v=MXL8E_asOkI">
    <img src="./images/example_preview.jpg" alt="Paper Demo" style="width:100%;">
  </a>
  <p><b>Video: Demo of Our Method</b></p>
</div>

<p align="right">(<a href="#top">返回顶部</a>)</p>

### 依赖

原则上要求不是硬性要求，但可能存在一些差异（未测试）：


  * ubuntu 20.04
  * python 3.10+
  * CUDA 11.7+


### 安装

```sh
git clone https://github.com/jiaka/Project-Name.git
conda create -n ELDepth_xIPM python=3.10
conda install pytorch==2.1.0 torchvision==0.16.0 pytorch-cuda=12.1 -c pytorch -c nvidia
pip intall -r requirements_ELDepth.txt

# 进入xlstm项目中, 使用 cuda121 环境安装
git clone https://github.com/NX-AI/xlstm.git 
cd xlstm
pip install -e .
```
xlstm如果在ELDepth环境中不好安装，可以单独创建一个环境运行xIPM



<p align="right">(<a href="#top">返回顶部</a>)</p>


<!-- 路线图 -->
## 路线

- [x] readme.md
- [x] xIPM benchmark dataset
- [ ] 评估与推理代码
- [ ] xIPM训练代码
- [ ] ELDepth训练代码



<p align="right">(<a href="#top">返回顶部</a>)</p>




<!-- 许可证 -->
## 许可证

根据 MIT 许可证分发。打开 [LICENSE.txt](LICENSE.txt) 查看更多内容。


<p align="right">(<a href="#top">返回顶部</a>)</p>


<!-- 致谢 -->
## 致谢

* [Choose an Open Source License](https://choosealicense.com)
* [GitHub Emoji Cheat Sheet](https://www.webpagefx.com/tools/emoji-cheat-sheet)
* [Malven's Flexbox Cheatsheet](https://flexbox.malven.co/)
* [Malven's Grid Cheatsheet](https://grid.malven.co/)
* [Img Shields](https://shields.io)
* [GitHub Pages](https://pages.github.com)
* [Font Awesome](https://fontawesome.com)
* [React Icons](https://react-icons.github.io/react-icons/search)

<p align="right">(<a href="#top">返回顶部</a>)</p>


