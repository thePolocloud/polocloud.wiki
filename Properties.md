## Global cloud properties
You can add or remove all your in your properties in the global `config.json` in the main folder of the cloudsystem.

**Prompt property** 
> Set the input prefix in our cloud console. Option type is a simple text.
```json
"prompt": "YOUR CUSTOM PREFIX"	  
```

**Proxy port range property** 
> The detection range of proxy ports. Option type is a number.
```json
"proxy-port-range": "67780"
```

**Server port range property** 
> The detection range of server ports. Option type is a number.
```json
"server-port-range": "25565"
```

**Node port property** 
> Set the port of node communication. Default: `8192`
```json
"nodePort": "9999"
```

**Maximum queue size property** 
> The the limit of parallel starting services. Option type is a number.
```json
"maxQueueSize": "3"
```


## Group properties

**Static property** 
> Set the server as a static service. Files cannot be deleted after shutdown.
```json
"static": "true"
```

**Maximal online service property** 
> Set the limit of online services
```json
"maxOnlineServices": "10"
```

**Fallback property** 
> Mark all group services as a fallback server.
```json
"fallback": "true"
```

**Maintenance property** 
> Mark all group services as a server with maintenance.
```json
"maintenance": "true"
```

**Debug mode property** 
> Debug error informations in the main folder of the node.
```json
"debugMode": "true"
```
