# 创建Mapper对象
创建`Mapper`对象，需要先定义`Mapper`接口，所有的`Mapper`都需要加上`@Mapper`或`@EasyMapper`注解，然后通过`MapperProxyFactory`来创建接口的代理。
## @Mapper
此注解用于标记接口定义类是Mapper对象，属性说明如下：

|序号|属性名|默认值|说明|
|---|---|---|---|
|1|`indices`|必填|`ebatis`只支持多个索引操作|
|2|`types`|可选，默认为空|最新版的ES已经不支持`type`定义|
|3|`clusterRouter`|可选，默认为空|为每个Mapper对象绑定一个路由器，当不配置时默认取ebatis.properties中ebatis.clusterRouter配置的集群名|
## Mapper接口定义
```java
@EasyMapper(indices = "recent_order_index", types = "order" , clusterRouter = "sampleCluster")
public interface OrderRepository {
    //通过注解定义搜索的类型，不同搜索类型支持的返回结果类型不一样
    @Search
    List<Order> search(OrderCondition condition);
}