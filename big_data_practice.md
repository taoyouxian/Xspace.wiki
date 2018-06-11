## 报告文档
- [big_data_practice.report](https://github.com/taoyouxian/Xspace/blob/master/docs/pub/big_data_practice/report.pdf)
- [big_data_practice.ppt](https://github.com/taoyouxian/Xspace/blob/master/docs/pub/big_data_practice/report.pptx)
- [Architecture Diagram](https://github.com/taoyouxian/Xspace/blob/master/docs/pub/big_data_practice/architecture_diagram.vsd)
## 系统设计
系统设计将分别从推荐算法设计、数据集选择、数据分析等方面介绍。
## 系统部署
系统部署将分别从集群配置中的软硬件资源、测试数据说明等方面介绍。
## 实验及结果
- 设置运行环境
![params&run](https://github.com/taoyouxian/Xspace/blob/master/docs/pub/big_data_practice/params&run.png)
- 模型训练过程
![train model](https://github.com/taoyouxian/Xspace/blob/master/docs/pub/big_data_practice/train_model.png)
- 电影推荐结果
![result](https://github.com/taoyouxian/Xspace/blob/master/docs/pub/big_data_practice/result.png)
## 附件
- 关于测试数据说明：
1. 使用的ratings.dat的数据样本如下所示：
```
1::1193::5::978300760
1::661::3::978302109
1::914::3::978301968
1::3408::4::978300275
1::2355::5::978824291
1::1197::3::978302268
1::1287::5::978302039
1::2804::5::978300719
```
2. 使用的users.dat的数据样本如下所示：
```
1::F::1::10::48067
2::M::56::16::70072
3::M::25::15::55117
4::M::45::7::02460
5::M::25::20::55455
6::F::50::9::55117
7::M::35::1::06810
8::M::25::12::11413
```
3. 使用的movies.dat的数据样本如下所示
```
1::Toy Story (1995)::Animation|Children's|Comedy
2::Jumanji (1995)::Adventure|Children's|Fantasy
3::Grumpier Old Men (1995)::Comedy|Romance
4::Waiting to Exhale (1995)::Comedy|Drama
5::Father of the Bride Part II (1995)::Comedy
6::Heat (1995)::Action|Crime|Thriller
7::Sabrina (1995)::Comedy|Romance
8::Tom and Huck (1995)::Adventure|Children's
```