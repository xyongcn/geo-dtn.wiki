时间设置问题
---
同样的long类型的时间，在PC机上和pandaboard上的的Java程序显示出的时间不一样，这个在不同设备间需要进行相应的测试。（这是时区问题，已经解决）

sumo生成地图
---   

[simulator App](https://github.com/Naturekid/RealSimulator) 的距离问题    
---
simulator App最初会出现两个点之间计算的距离变化不符合预期，原因在于编写的simulator的模拟器读取GPS文件时，把经纬度读反了，导致经度和维度在计算时互换。对于普通的对称的地图，计算的记录没有问题，一旦地图部队称，计算则不准确，该问题已经被修复。   

脚本使用配置来进行实验   
---   
 * [PanInShell](https://github.com/thedevilking/pandaboard-intel-Shell) 重命名intel，pandaboard设备的名字，刷入aodv等操作的脚本

DTN向Aodv(模拟器版本)请求邻居问题：   
---
 1. 有模拟器的Aodv在接受DTN邻居请求后，会向上层请求GPS经纬度，这里模拟器占用1003端口，提供请求服务；吴竞邦的程序里面也会占用1003端口提供该服务，所以如果运行吴竞邦的程序，需要关掉其location服务，利用模拟器来提供。
 1. 有模拟器的AODV在接受到DTN的发起邻居请求后，会发起rreq，同时其他DTN收到rreq会向上层请求位置，并返回rrep,在这个过程中，要find_aodv_route，当返回值不为空时再生成rrep，而find_aodv_route在没有修改前会返回空，因此其他DTN不能及时生成rrep。 原因：aodv会把经纬度和tos发给上层，由于tos在吴竞邦交互的版本里面放在第二个字节，而在加了模拟器之后，经纬度占用了第二个字节，导致tos的值发生改变，因而find_aodv_route返回空值。
 1. aodv受到有DTN的邻居AODV返回的rrep后，会向DTN上层发送邻居的ip和经纬度，由于最初aodv和吴竞邦做实验的版本中经纬度是写死的，因此需要改动后，将最新的经纬度赋值后返回给上层DTN。
 1. aodv向上层DTN返回邻居的信息时，会发生经纬度反转的问题。由于吴竞邦最初的DTN返回的经纬还有tos信息与现有的不一致，所以，导致经纬度可能在aodv层处理的格式不兼容现在的。   

DTN向Aodv(模拟器版本)请求邻居代码部署在GeohistoryDTN上：  
---
 1. 原有的discovery过程时根据配置文件设置的DTN完成的主动式邻居发现，DiscoveryTable工厂类根据配置文件生成Discovery，新的discovery改为了AODVDiscovery，同样修改为通过配置文件完成。

        <!-- 利用ip进行主动请求邻居 -->    
        <tns:Discovery id="ipdisc0" address_family="ip" port="9556"></tns:Discovery>    
        <tns:Announce interface_id="tcp0" discovery_id="ipdisc0" conv_layer_type="tcp"></tns:Announce>    
        
        <!-- 利用aodv进行发现DTN的邻居 -->    
        <tns:Discovery id="aodvDiscovery" address_family="aodv" port="-1"></tns:Discovery>    
        <tns:Announce interface_id="tcp0" discovery_id="aodvDiscovery" conv_layer_type="tcp"></tns:Announce>    


DTN查询地图接口，将pbf数据转为sqlite3，然后读取其中的地图接口
---
利用工具将地图文件pbf转换为sqlite3数据库，在利用程序读取接口。

DTN地图接口改成服务，运行于本地，由系统启动时，自动启动
---
 * 由读取sqlite3的地图程序ReadadministrativeArea启动Service, 监听63301端口，当收到了请求（ipStr,longtitude,latitude）之后，则计算该经纬度所对应的分层信息。

在DTN的地图接口程序中加入不同IP的本地的gps请求区域分层的缓存。
--
 * 缓存记录请求每一个ip的gps位置所对应的分层信息。当遇到请求该ip的分层信息时，会将计算这个GPS位置是否属于他的最底层分层，如果不属于则重新计算
 * 由于目前只分三层，所有一旦计算出不在最底层就立刻重新计算了；较好的做法是如果不在最底层，那么递归计算是否属于上一层，知道最底层，然后再往下重新计算。

编写将sumo生成地图的分层信息导入sqlite3数据库程序
--
 * git仓库地址：[GenAreaBoundarySqlite](https://github.com/thedevilking/GenAreaBoundarySqlite)
 * 由于采用pbf文件的sqlite3数据库文件查询分层信息的时间开销太高，5s钟的首次查询延时会严重影响实验结果，因此需要添加简易地图的数据库导入。
 * 由sumo地图生成包含各个层次信息的地图信息，然后利用车辆将边界运动一遍，获得地图边界的GPS轨迹
 * 根据pbf生成的sqlite3的数据库格式，将sumo的地图边界轨迹导入其中;其中，需要注意的事，对每一段重复的线段，都需要利用车辆来得到它的轨迹，这样才可以在导入sqlite3的地图中用上，与pbf生成的地图兼容
 * 导入程序需要手动编写

DTN程序向模拟器请求gps信息
---
 * DTN向模拟器请求gps的时候，模拟器默认向10004端口回复gps以及距离信息，aodv截取所有10004的消息来获取。而DTN不能通过10004来获取，因此修改模拟器既向10004端口回复，同时也向发送请求的端口回复。这样aodv不会截下来，DTN也可以获取到gps结果。   

DTN邻居相遇规律问题
---
 * DTN邻居的相遇规律不正常，邻居规律不能正常变化，需要排查。
 * 节点自身的历史移动规律基本正常。

GeoDTN的分层信息和频率向量
---
 * 由于GeoDTN在模拟的时候，由于地图信息暂且划分为3层做实验，所以地图接口向上层提供地图信息时，如果提供了多层的信息，那么需要在DTN算法里面修改所需要的层次
 * 地图区域的频率向量的修改分为两种：
    1. 计时器到达规定的时间，需要修改频率向量（区域的频率向量或者邻居的频率向量），存放在频率向量管理器队列中的所有向量；
    1. 节点移动到新的区域的时候需要对新区域的频率向量进行修改（因为上一段时间开始的时候，计时器修改本时间段的旧的区域的频率向量，没有及时修改当前区域的频率向量）
    1. 对频率向量进行衰减的时候，需要reset它们的修改标志位。
    1. 已经有的区域的频率向量如果是从文件中读取的，那么它的频率向量并不在频率向量的管理器中，这样不能统一给它进行衰减。需要将这些频率向量在读取的时候加入到频率向量管理器中。

AODV的模拟器不能阻断广播的信息，这是另一个问题；导致原先DTN主动式的广播发现邻居使用的不合理
---
 * 原先DTN使用udp的广播，下层模拟器没有屏蔽它，可以直接通过广播将请求发送给其他的节点，导致其他的节点也发现了该邻居。(由于aodv模拟器根据距离计算来设置路由表)
 * 由于模拟器是计算距离拦截的包是hello包，为了可以拦截上层的UDP广播，可以通过对比当前的路由表，如果源节点在路由表里面且则接受该广播包，如果不在路由表里面则拦截该广播包。（已经解决）
 * 最根源解决办法：直接利用底层的aodv的发现邻居的方式；出现了两个点，一个点能够正常发现邻居，另一个点不能正常发现邻居

GeoDTN发送Bundle时的死锁问题
---
 * GeoHistoryRouter用的是bundleDaemon的线程里面的事件处理机制，在发现邻居的时候会对邻居发送自己移动到各个区域的规律，这些发送过程是在bundleDaemon线程中完成，从而会引发阻塞；所以需要拆开,让发送的部分与处理该事件的不再同一个线程中。
````
BundleDaemon.getInstance().post_and_wait(new BundleAcceptRequest(b, event_source_t.EVENTSRC_APP, result,reason), notifier_, -1, true);

if (at_back) {
	post(event);
} else {
	post_at_head(event);
}

ticket = notifier.take();
````

GeoDTN向邻居发送自己的区域移动频率问题
---
 * 目前，DTN与一个邻居刚建立连接的时候，会把自己的区域频率移动的向量发送给这个邻居。但是，如果邻居一直维持着，那么就不会把新的邻居信息发送给他。（需要后续加入定时重发的功能）

