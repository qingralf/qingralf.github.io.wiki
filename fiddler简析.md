## 1. fiddler的历史  
   fiddler是一款[前微软员工Eric Lawrence开发的](https://technet.microsoft.com/zh-cn/ff966510)的一款web debugger,[在2012年被Telerik公司收购](https://visualstudiomagazine.com/articles/2012/09/13/telerik-buys-fiddler.aspx).  
   
   web调试工具的历史,是伴随浏览器的发展,从debugger指令到windbg,Visual Studio.直到Firefox浏览器插件Firebug,httpwatch工具等的发展,到现在常见浏览器都有的f12开发者工具.有时候会有浏览器调试工具推动了浏览器发展的幻觉.  
   
   fiddler2和fiddler4区别.

## 2. fiddler功能
   [官网](http://www.telerik.com/fiddler)可以看到,主要功能和特点:
   * web调试(cookie,header,cache查看)
   * 性能测试
   * 流量追踪和记录
   * web会话控制(重放,暂停,延时,重新指向,编辑等)
   * 以及https解密和自定义扩展

## 3. 常见用法
   * 查看cookie写入是否正常,是否httponly,重放请求至composer,确定cookie的功能
   * header查看,查看request的ua,请求地址,参数,response的Content-Type等
   * cache的命中情况,缓存时长等
   * 页面加载情况概览
   * 手机端,java程序等请求查看和拦截
   * 不可重复操作的请求记录,偶尔重现的bug请求追踪
   * 简单秒杀类应用的请求重放
   * 请求过程中需要修改参数时设置的请求断点bpu,响应后页面内容替换的响应断点bpafter
   * 测试网络延时时页面的加载情况
   * 在线调试线上js
   * 自定义扩展

## 4. fiddler的界面功能  
   * filters
   * autoresponder

## 5. fiddler之外的工具  

   * 功能之外tcpdump,wireshark  
   * 平台之外charles  
   * 扩展之外burpsuite  
   * X5S插件和内网安全  