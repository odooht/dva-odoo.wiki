odoo 提供 服务    
odoorpc 访问odoo  
dva-odoo 调用 odoorpc 创建 dva model  
目前的版本 odoorpc 没有从 dva-odoo 中独立处理。  

下面描述 odoorpc的设计思路  
* 封装 fetch, 向 odoo 发送请求  
* 封装 基础的两个 web 请求, /json/user/login 和 /json/api  
* const login =  async ({db, login, password})=> { url='/json/user/login'}
* const execute  =  async ({model, methed, args, kwargs })=> {url='/json/api'}
* 初始化传参数 odoo的 host 和 port  
* 模仿 https://pypi.org/project/OdooRPC/ , 用 JS 实现  
* 入口 const odoo = Odoo(host,port), 初始化传入host 和 port  
* 定义 odoo.env
* 通过 odoo.env['res.partner'] 动态定义一个 class, 类名 ResPartner, 对应odoo的模型 res.partner; 
* ResPartner 定义时, 调用 feilds_get 方法 获取 odoo 模型 res.partner的字段, 暂存备用.
* ResPartner 有若干类方法, 动态生成. 
* 如 ResPartner.search 是一个类方法, 在调用时, 动态生成. 是一个异步函数, 发送请求 execute({method:'search'})  
* 定义 ResPartner.browse, 是一个类方法, 一个异步函数.  
* 发送请求 execute({method:'read', [id, fields]}), fields 在前面已经获得,  并处理返回值, 范式化存储在 odooData.
* partner1 = ResPartner.browse(1) 相当于 new ResPartner(), this.id=1.
* partner1.name 是实例属性. 动态创建. 其值 在odooData 中
* partner1.name 赋值时 发送请求 execute({method:'write'}) , 成功后更新 odooData
 



