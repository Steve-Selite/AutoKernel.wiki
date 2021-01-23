_* 大批芯片公司都急招做编译器的，AI编译器做什么？_  
_* 自动优化比不上手工优化，还有必要关注自动优化吗？_  
_* 你想了解TVM的前世今生吗？_  
___
# 零、这是一篇直播回顾文章   
**OPEN AI LAB**  
AutoKernel是一个致力于降低优化门槛，提高优化效率的算子自动优化工具。  
欢迎关注： [https://github.com/OAID/AutoKernel](https://github.com/OAID/AutoKernel)  
直播回顾链接：https://www.bilibili.com/video/BV1kX4y1T7Wo?from=search&seid=1129684187772349216  
___
# 一、神经网络编译器
近年来，以机器学习、深度学习为核心的AI技术得到迅猛发展，深度神经网络在各行各业得到广泛应用：  
1.  CV（计算机视觉）：目标检测，场景识别，图像分割等。  
2.  智慧语音：语音识别，声纹识别等。  
3.  NLP（自然语言处理）：自动搜索引擎，对话服务机器人，文本分类，智能翻译等。  
4.  科学研究：应用于物理、生物、医学等多研究领域。高能粒子对撞分类，宇宙天体图数据分析，星系形状建模，生物结构的蛋白质折叠预测，精准医疗与疾病预测。  
![图片1.png](Picture/Article One/)  

这些应用催生更多的新模型出现：CNN, RNN, LSTM, GAN, GNN，也催生着如Tensorflow, Pytorch, Mxnet, Caffe等深度学习框架出现。目前训练框架开始收敛，逐步形成了PyTorch引领学术界，TensorFlow主导工业界的一个双雄局面。  

但是，深度学习算法要实现落地应用，必须被部署到硬件上，例如Google的TPU、华为麒麟NPU， 以及其他在FPGA上的架构创新。  
![图片2.png](Picture/Article One/)
