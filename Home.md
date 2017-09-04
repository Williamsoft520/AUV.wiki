## Getting Start 开始

1. Config your Entity（配置实体）

        public int MyEntity : IEntity<int>
        {
           public int Id { get; set; }
           
           //You can define other properties of ORM need
           //定义 ORM 所需的自定义属性
        }
        
2. Use repository in Service（在服务层使用仓储）

        public class DemoService
        {
            readonly IRepository<MyEntity, int> _repository;
            
            public DemoService(IRepository<MyEntity, int> repository)
            {
                //use DI to register the instance
                //使用依赖注入工具注入实例
                
                this._repository = repository;                
            }
            
            public MyEntity GetById(int Id)
            {
                return this._repository.Find(id);
            }
            
            public IEnumerable<MyEntity> GetAll()
            {
                return this._repository.Query().ToList();
            }
        }

3. If you are in MVC, you can use in controller by DI（MVC 的 DI 使用）

        public DemoController()
        {
        }
        
        readonly DemoService _service;
        public DemoController(DemoService service)
        {
            this._service = service;
        }
        
        public ActionResult Detail(int id)
        {
            var entity = this._service.GetById(id);
            return View(entity);
        }
        
4. Config the DI by Autofac(you also can use other DI tool)（配置依赖注入Autofac，你也可以使用其他 DI 工具）

        public static void Configure()
        {
            var builder = new ContainerBuilder();
            
            builder.RegisterGeneric<IRepository<MyEntity,int>>()
            
            // you just can use the code below after installing AUV.Entityframework6 for your provider Entityframework 6.1.3 
            // 如果你使用的是 Entityframework6 的话，请安装包 AUV.Entityframework6，然后可用以下代码
            
                .As<EntityframeworkRepository<,>>() // namespace is AUV.Entitytframeowkr6
            
            // you just can use the code below after installing AUV.PetaPoco5 for your provider PetaPoco
            // 如果你使用的是 PetaPoco 的话，请安装包 AUV.PetaPoco5，然后可用以下代码
            
                .As<PetaPocoRepository<,>>() // namespace is AUV.PetaPoco5
                
            .InstancePerDependency();
            
            buider.RegisterType<DemoService>().AsSelf();
            
            var container = builder.Build();
            
            //this is for mvc5 dependency injection below.
            //下面这段代码是 mvc5 的依赖注入方式。
            DependencyResolver.SetResolver(new AutofacDependencyResolver(container));
            //...
        }
        
5. Config the UnitOfWork（配置工作单元）

    * Use AUV.Entityframework6（使用 AUV.Entityframework6）         
    
            //As normal as you config DbContext
            //使用正常的方法配置你自己的 DbContext            
            public class DemoDbContext : DbContext
            {
                public DemoDbContext() : base("DemoConnection"){ }
                public DbSet<MyEntity> Entities { get; set; }
            }

            //if you want to use AUV with DI, just add this code below and specify the DbContext to EntityframeworkDbContext.
            //如果你使用的是依赖注入方式，只需要按照下面的代码注册实例，并且给 EntityframeworkDbContext 构造函数传入你自己的 DbContext 实现即可。
            builder.Register(instance => new EntityframeworkDbContext(new DemoDbContext()))
            
            //IUnitOfWork is the lowest unit for UnitOfWork, if you want to use some features from EF, you can register the type IDbContext, it is inherit from IUnitOfWork.
            //IUnitOfWork 是工作单元的最小接口，如果你想用 EF 的某些特性，你可以在这里注册为 IDbContext 接口，该接口继承自 IUnitOfWork            
            .As<IUnitOfWork>()
            //or 或者
            .As<IDbContext>()
            
            .InstancePerDependency();
            
    * Use AUV.PetaPoco5（使用 AUV.PetaPoco5）

            //As normal as you config DbContext
            //使用正常的方法配置你自己的 DbContext            
            public class DemoDatabase : Database
            {
                public DemoDatabase() : base("DemoConnection"){ }
            }

            //if you want to use AUV with DI, just add this code below and specify the DbContext to PetaPocoDatabase.
            //如果你使用的是依赖注入方式，只需要按照下面的代码注册实例，并且给 PetaPocoDatabase 构造函数传入你自己的 Database 实现即可。
            builder.Register(instance => new PetaPocoDatabase(new DemoDatabase()))
            
            //IUnitOfWork is the lowest unit for UnitOfWork, if you want to use some features from PetaPoco, you can register the type IDbContext, it is inherit from IUnitOfWork.
            //IUnitOfWork 是工作单元的最小接口，如果你想用 PetaPoco 的某些特性，你可以在这里注册为 IDbContext 接口，该接口继承自 IUnitOfWork            
            .As<IUnitOfWork>()
            //or 或者
            .As<IDbContext>()
            
            .InstancePerDependency();
            
            
    * Use IUnitOfWork in your service（在服务层使用 IUnitOfWork）

            public class DemoService
            {
                readonly IRepository<MyEntity, int> _repository;
                readonly IUnitOfWork _unitOfWork;
                
                public DemoService(IRepository<MyEntity, int> repository, IUnitOfWork unitOfWork)
                {
                    //use DI to register the instance
                    //使用依赖注入工具注入实例
                    
                    this._repository = repository;
                    this._unitOfWork = unitOfWork;                    
                }
                
                public asyn Task Insert(MyEntity entity)
                {
                    this._repository.Add(entity);
                    
                    using(_unitOfWork)
                    {
                        await _unitOfWork.CompleteAsync();
                        //commit transaction or the data will not submit into database. 
                        //提交事务，否则数据不会写入到数据库。
                    }
                }
            } 
            

### Features（特点）
* using namespace and use extension in your repository（只需要引用命名空间即可使用各种扩展）

    * use EF provider
    
            using AUV.Entityframework6;
            public IEnumerable<MyEntity> GetByName(string name)
            {
                return _repository.Query(m => m.Name == name).ToList();
            }
            
    * use PetaPoco provider

            using AUV.PetaPoco5;
            public IEnumerable<MyEntity> GetByName(string name)
            {
                return _repository.Query(Sql.Builder.Where("name = @name",name));
            }            

## Other providers 其他数据源
* AUV.Entityframework6
* AUV.PetaPoco5

### [Click to build project with template](https://github.com/Williamsoft520/AUV/tree/master/template)

### [点这里用模板快速创建项目](https://github.com/Williamsoft520/AUV/tree/master/template)