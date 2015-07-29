# Global.asax.cs
## UnityMvcApplication
    public class MvcApplication : UnityMvcApplication
    {
        public override void Application_StartUp()
        { 
            Container.RegisterType<IT, T>();
        }
    }
## AutofacMvcApplication
    public class MvcApplication : AutofacMvcApplication
    {
        public override void Application_StartUp()
        {
            AutofacContainerBuilder.RegisterType<T>().As<IT>();
        }
    }
## TaskManager
### 用于执行启动时的任务，需要实现 IStartTask 接口
    public override void Application_StartUp()
    {
        TaskManager.Include<IStartTask>();
    }