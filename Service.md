# Service
    public interface IExampleService : IServiceBase<Example>
    {
    }
    public class ExampleService : ServiceBase<Example>, IExampleService
    {
    }
# 常用
    var service = ServiceLocator.Current.GetInstance<IExampleService>();
    var entity = service.Get(1);
    var entities = service.Get("Id", OperatorType.Equal, 1);
    var entities = service.Get(new DataFilter().Where("Id", OperatorType.Equal, 1));