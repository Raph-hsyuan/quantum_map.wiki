## Scheme d'architecture
![Architecture Logicielle](https://github.com/huangshenyuan-unice/ELIM_2019/blob/master/doc/dessin_Architecture.jpg?raw=true)

## Description de l'architecture
* Terminal utilisateur - Employé
  * 接收环境信息 ：Beacon 信号强度RSSI和设备编号UUID，以及当前大气压强
  * 选定当前真实的物理方位
  * 上传数据至服务器
  > 统一将数据上传至服务器构建训练集，支持多用户并行收集训练数据，服务器统一进行训练模型

* Terminal utilisateur - Client
  * 从服务器下载训练完成的模型
  * 接收环境信息 ：Beacon 型号强度和设备编号，当前大气压强
  * 推算位置信息
  * 报告定位误差信息
  > 在客户端调用训练完成的模型推算当前位置，减少服务器压力

* Serveur
  * 从用户终端收集信息，构造训练集
  * 将训练集备份至外部数据库
  * 地图数据，商户信息，教室信息存在本地数据库
  * 将训练集发送到其他云平台进行训练，不占用主服务器资源
  > 我们采用Amazon的EC2，对内存大小有一定要求，对cpu要求不高

* Base de données locale
  * 存储地图数据，商户信息，教室信息
  > 我们采用Redis，它是一款基于内存的数据库，读取快，适合存储经常被访问的数据，可以作为服务器缓存

* Base de données externe
  * 外部数据库我们用于备份训练集，以及训练的checkpoint方便日后继续训练模型
  > 对性能要求不高

* Plateforme Machine Learning
  * 训练模型
  * 将完成训练的模型和checkpoint发回主服务器
  > 云训练平台价格高昂，考虑到训练频次不高，选用按时计费的Amazon SageMaker
  



