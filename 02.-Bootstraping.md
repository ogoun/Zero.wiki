**ZeroLevel** has standart way to initialize your application.

## Console app example
``` csharp
Configuration.Save(Configuration.ReadFromApplicationConfig());
Bootstrap.Startup<MyService>(args, () => Configuration.ReadSetFromIniFile("config.ini"))
    .EnableConsoleLog(ZeroLevel.Services.Logging.LogLevel.System | ZeroLevel.Services.Logging.LogLevel.FullDebug)
    .UseDiscovery()    // More details in the section Microservices
    .Run()             // Run application
    .WaitWhileStatus(ZeroServiceStatus.Running);   // Wait while application running
Bootstrap.Shutdown();  // Dispose resources (log, network, shedullers, etc...)
```

## Windows service with Topshelf
``` csharp
IServiceExecution se = null;
Configuration.Save(Configuration.ReadFromApplicationConfig());
HostFactory.Run(x =>
{
    x.StartAutomatically();
    x.Service<BootstrapFluent>(s =>
    {
        s.ConstructUsing(name => Bootstrap.Startup<MyService>(args).EnableConsoleLog(LogLevel.FullDebug));
        s.WhenStopped(tc => { tc.Stop(); Bootstrap.Shutdown(); });
        s.WhenStarted(tc => { se = tc.Run(); });
    });
    x.RunAsLocalSystem();

    x.SetDescription("MyService");
    x.SetDisplayName("MyService");
    x.SetServiceName("MyService");

    x.OnException(ex =>
    {
        Log.Error(ex, "Service exception");
    });
});
if (Environment.UserInteractive)
{
    se?.WaitWhileStatus(ZeroServiceStatus.Running);
}
```

## Service start class example
``` csharp
public class MyService
        : BaseZeroService
    {
        protected override void StartAction()
        {
            throw new NotImplementedException();
        }

        protected override void StopAction()
        {
            throw new NotImplementedException();
        }
    }
```