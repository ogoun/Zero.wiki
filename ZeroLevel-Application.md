Your app can be starting uniformly in interactive mode, as windows service, and as self installer or uninstaller.
Sample code:
`
public class MyAppService : BaseWindowsService, IZeroService
{
    public MyAppService() : base("MyService"){}
    public override void PauseAction() { Log.Info("Paused"); }
    public override void ResumeAction() { Log.Info("Resumed"); }
    public override void StartAction() { Log.Info("Started"); }
    public override void StopAction() { Log.Info("Stopped"); }
}

class Program
{
    static void Main(string[] args)
    {
        Bootstrap.Startup<MyAppService>(args);
    }
}`