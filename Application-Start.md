# Global.asax.cs
## UnityMvcApplication
    public class MvcApplication : UnityMvcApplication
    {
        public override void Application_Starting()
        { 
            Container.RegisterType<IT, T>();
        }
    }
## AutofacMvcApplication
    public class MvcApplication : AutofacMvcApplication
    {
        public override void Application_Starting()
        {
            AutofacContainerBuilder.RegisterType<T>().As<IT>();
        }
    }
# 统一方法
## TaskManager
### 用于执行启动时的任务，需要实现 IStartTask 接口
    public override void Application_Starting()
    {
        TaskManager.Include<IStartTask>();
    }
## ContainerAdapter
### Autofac/Unity MVC 程序都可用 ContainerAdapter 注册
    public override void Application_Starting()
    {
        ContainerAdapter.RegisterType<Interface, Type>(DependencyLifeTime.PerRequest)
            .RegisterType<Interface, Type>();
    }
### Dependency Lifetime 实例生命周期
    DependencyLifeTime.PerDependency; 每次初始化一个实例 （默认）
    DependencyLifeTime.SingleInstance; 单例
    DependencyLifeTime.PerRequest; 每次http请求初始化一个实例