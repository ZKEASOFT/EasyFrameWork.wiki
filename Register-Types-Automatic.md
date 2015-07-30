# IDependency
所有继承自IDependency的类型都会被自动注册 <Interface,Type>
***

### Service
    IService，IServiceBase<T>，ServiceBase<T>
### Repository
    IRepository<T>，RepositoryBase<T>
***

# IEntity
所有继承自IEntity的类型都会被自动注册 <Type>
***

# IFreeDependency
如果不希望被自动注册，请继承IFreeDependency