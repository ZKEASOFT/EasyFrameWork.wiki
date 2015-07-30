# Easy.IOC.IModule
## 对模块进行注册
若有模块需要独立注册接口/类型，请实现IModule，然后会自动注册
***

    public class WebModule : IModule
    {
        public void Load(IContainerAdapter adapter)
        {
            adapter.RegisterType<IT, T>();
        }
    }