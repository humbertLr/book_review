 # **首要待解决问题**
 1. 程序怎么检查连接性，如何解读输入信息建立验证模型，计算结果如何输出为报告结果，哪种情况是它无法验证的，内部连接问题如何报告出来，怎么样算是有问题。
 
 3DStack在解决什么问题？
 独立的系统要进行组装

多个Die如何组装，接口是否正确匹配

基础概念
- Die裸片，组装的基本对象。
- Interface界面，两个物理组件发生连接的区域。
- Stack-up堆叠关系
- Interconnect互连结构，负责传递信号和电源的物理结构
- Verification Constraint验证约束，结构和关系必须满足什么条件。

rule文件的作用。把客户对物理系统的描述与约束，转换为EDA工具能够正确执行，且可以客观验证的计算模型。

DRM可以同时描述Die内部和Die之间的规则，3DStack主要关注的是跨Die的组装和接口验证。

Argus 3DStack的基本流程
Die Layout -> Assembly Layout -> Layout Netlist -> schematic vs. schematic

关键信息点
1. 界面配对对象
2. 验证对象。

Argus 3DStack能做什么
1. Assembly。根据提供的die layout和坐标信息进行die组装
2. Alignment Check。界面几何验证，可检查Pad的中心对齐、面积覆盖及包围关系。
3. Verifiability check。可验证性检查，界面端口信息的对应，No Text, multi text, floating text.
4. Connectivity Check。连接关系检查，提取相关的连接关系，检查Open/Short问题。==这里应该是界面间的连接关系把，有没有涉及die内部==
5. SVS系统连接一致性检查。与system source netlist做比较，检查port, net的一致性。