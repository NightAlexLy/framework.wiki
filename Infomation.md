<p>framework-common中存在的问题：</p>
<ul>
   <li>AbstractService.java  insert/insert/select/select/selectAll/selectAll方法反编译存在问题</li>
  <li></li>
</ul>

#### 以framework-common为核心的框架。
	config   提供基本配置的获取以及初始化
	data   数据源的获取，集成一些memcached/mongo/redis
	http   对HTTP请求进行封装。提供用户权限/角色的管理。
		entity  存放用户权限/用户角色的模型接口
		service  权限/角色/用户统计的管理类
		servlet  对一些控制器/页面输出的控制
		session  服务会话的管理/以及验证的生成/以及登录认证
		upload   提供文件上传的管理
	log  日志管理接口
	message  消息管理
		sms  短信消息管理
		email  邮件消息管理
	resource   资源管理/提供服务初始化的加载/提示/服务注册等
	service   基本服务的定义/服务中包装了最基础的CRUD操作


	
