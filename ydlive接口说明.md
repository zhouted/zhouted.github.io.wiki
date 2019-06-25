## 频道实体类（class Channel）属性：
* 	Integer id
* 	String name
* 	String passwd
* 	String publisher
* 	String status
* 	String stream
* 	String url
* 	String m3u8Url
## 频道meta类（class ChannelMeta）属性：
* 	//用来传入参数：
* 	Integer id
* 	String name
* 	String passwd
* 	String publisher
* 	Integer maxViewer
* 	Boolean enablePlayback
* 	Boolean withStatus
* 	//用来返回操作状态：
* 	Integer resCode
* 	Object resData
* 	String resStatus
* 	String resMessage
* 	boolean isOK() 操作成功
## 频道管理类（class ChannelManager）方法：
1. 设置获取所有频道列表
````java
@param none
@return List<Channel> 仅包含id&name&passwd
public static List<Channel> getChannelList()
````
2. 创建直播频道
````java
@param String name	频道名称，为空随机生成
@param String passwd	频道密码，为空随机生成
@param Boolean playback	频道回放开关，为空关闭
@param String publisher	主持人姓名
@param Integer maxViewer最大在线人数
@return Channel
public static Channel createChannel() {
public static Channel createChannel(String name, String passwd) {
public static Channel createChannel(String name, String passwd, Boolean playback, String publisher, Integer maxViewer)
````
3. 更新频道信息
````java
@param int channelId	频道id。下列参数为空不设置
@param String name	频道名称
@param String passwd	频道密码
@param Boolean playback	频道回放开关
@param String publisher	主持人姓名
@param Integer maxViewer最大在线人数
@return ChannelMeta 操作结果(.resXXX) 
public static ChannelMeta updateChannel(int channelId, String name, String passwd, Boolean playback, String publisher, Integer maxViewer)
````
4. 获取频道信息
````java
@param int channelId
@param  Boolean withStatus
@return Channel
public static Channel getChannel(int channelId)
public static Channel getChannel(int channelId, Boolean withStatus)
````
5. 删除频道
````java
@param int channelId
@return ChannelMeta 操作结果(.resXXX) 
public static ChannelMeta deleteChannel(int channelId)
````
*以上方法的参数均可改为使用`new ChannelMeta()`传入，这样方法执行结果会放到ChannelMeta对象的resXXX字段里。