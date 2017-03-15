**把OSRM基础版本更新到最新？** [[done]]

我是基于5.5.1 branch的，现在有了更新，似乎有一些对我们有用的新功能。这也是熟悉程序框架的好办法。

**把GPS记录的路径匹配到Edge-based-graph上。**

对于给定的一串GPS坐标点，我们直接调用OSRM的match函数把它对应到路段上，但是程序并不能直接输出路径的底层信息，包括原始路网上的路段编号。这需要我们熟悉OSRM的内部数据结果。所有的东西都包装在*data-facade*里面，这个我们可以下次讨论一下。

**把GPS匹配出来的结果显示在地图上**

这样就有一个直观认识，也有助于查错。

**估计路口通行能力**

**提取路网结构**

其实最简单的做法似乎是注释掉Contractor中的Run函数，这样直接得到没有压缩的路网，同时可以用程序原来的所有数据结构和功能。

>我们不需在osm的原始路段上，而是可以在osrm提供的compressed路网上进行操作，但是我们也用不到contracted路网。所以第一步我们可以参考contractor.cpp里面的做法对网络进行操作。

>contractor.cpp只是读入compressed路网，然后调用graph_contractor.cpp对其进行处理。后者先对compressed路网进行预处理，包括移除一些重复的路段等，在此基础上构建ContactorGraph，这里用到的函数是contractor_graph = std::make_shared<ContractorGraph>(nodes,edges). 之后会对这个contractor_graph进行shortcutting，但暂时不用管它，我们可以先从std::make_shared<ContractorGraph>着手分析代码。

>我们可以模仿ContractorEdgeData建立一个自己用的数据结构SimulatorEdgeData，然后仿照程序构建一个using ContractorGraph = util::DynamicGraph<ContractorEdgeData>; （我们可以叫SimulatorGraph），似乎Graph的功能已经通过模板实现了，只要去用就行了。


**实现路网上的交通流模型**