# Configuration

## Constructor
Creates a new configuration with the value provided.   
Example:  
```csharp  
internal static Configuration MyConfig = new Configuration("ConfigName", "UniqueConfigGUID", InitialValue);  
```  

## InitialValue
This is the value that the player has set the configuration to, not the value represented by the lobby.  

## CurrentValue
When in a lobby, `CurrentValue` will mirror the host's configuration value, when not, it will mirror `InitialValue`.  
This is usually the value you want to read.  

## ConfigChanged
This event is fired whenever `CurrentValue` is updated internally when the host of the lobby changes a setting, syncing with the host and leaving a lobby.

```csharp  
MyConfig.ConfigChanged += delegate
{
    Logger.LogWarning($"MyConfig value changed: {MyConfig.CurrentValue}");
};
```

## SetValue
Sets `CurrentValue` and `InitialValue`, if player is the host the change will propagate.  
`CurrentValue` will not be set if player is in a lobby and the player is not the host.  

Example:
```csharp  
MyConfig.SetValue(1);  
```

# Synchronizer
This class only disponibilizes two helper methods.  

## GetConfigOfName
Gets a created Configuration from the config list from its name.

## GetConfigOfGUID
Gets a created Configuration from the config list from its GUID.