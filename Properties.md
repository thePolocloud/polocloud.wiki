## Global cloud properties
You can add or remove all your in your properties in the global `config.json` in the main folder of the cloudsystem.

**Prompt property** 
> Set the input prefix in our cloud console. Option type is a simple text.
```json
"properties": {
   "prompt": "YOUR CUSTOM PREFIX"	  
}
```

**Proxy port range property** 
> The detection range of proxy ports. Option type is a number.
```json
"properties": {
   "proxy-port-range": 67780	  
}
```

**Server port range property** 
> The detection range of server ports. Option type is a number.
```json
"properties": {
   "server-port-range": 25565
}
```

**Maximum queue size property** 
> The the limit of parallel starting services. Option type is a number.
```json
"properties": {
   "maxQueueSize": 3
}
```


## Group properties

**Static property** 
> Set the server as a static service. Files cannot be deleted after shutdown.
```json
"static": "true" //Set the server as a static service. Files cannot be deleted after shutdown.
```

