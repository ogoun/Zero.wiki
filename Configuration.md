## Configuration and ConfigurationSet

Configuration - simple key-value storage. Key and value represent in string type. There is possibility convert value to necessary type. For one key may be stored many values. 

Configuration set - named list of Configuration.
Every configuration set has default section,

```csharp
var config = Configuration.CreateSet();
config.Default.Append("a", "b");
```

## Sources

By default it is .config files, .ini and command line arguments. Also there is possibility create configuration in runtime.

## Examples

1. Read configuration and configuration set
```csharp
static void Main(string[] args)
        {
            // Read from app.config, web.config or custom xml config file
            var app_web_config = Configuration.ReadFromApplicationConfig();
            var app_web_config_set = Configuration.ReadSetFromApplicationConfig();
            // Read from ini file
            var ini_config = Configuration.ReadFromIniFile("config.ini");
            var ini_config_set = Configuration.ReadSetFromIniFile("config.ini");
            // Read from command line arguments
            var args_config = Configuration.ReadFromCommandLine(args);
            // Read from presave binary format
            var config_set = Configuration.ReadBinary(new MemoryStreamReader(File.ReadAllBytes("config.bin")));
        }
```
2. Manually created config
```csharp
            var config = Configuration.CreateSet();
            config.Default.Append("ServiceName", "MyService");
            config.Default.Append("ServiceKey", "service.key");
            config.Default.Append("Version", "1.0");
            config.Default.Append("ServiceGroup", "System");
            config.Default.Append("ServiceType", "Service");
            config.Default.Append("StorageFolder", @"D:\DataSets\");
            // Save as default app configuration
            Configuration.Save(config);
```

## Default application configuration
To save config as default application config:
```csharp
Configuration.Save(config);
```

To read default application config:
```csharp
var configSet = Configuration.DefaultSet;
// or get default section
var config = Configuration.Default;
// it is short write of
var _config = Configuration.DefaultSet.Default;
```

## Bind configuration to object

