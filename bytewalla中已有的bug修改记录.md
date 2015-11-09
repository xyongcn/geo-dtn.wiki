EndpointIDPattern中match方法
---
 * 由于在匹配类似dtn://192.168.5.11.wu.com/*这样的连接的时候，需要去掉后面的/*来匹配，原有的匹配代码(如下)不能去掉最后的/*，因此需要修改正则表表达式。
````
return eid.str().trim().startsWith(this.toString().trim().replaceAll("\\*", ""));
修改为
return eid.str().trim().startsWith(this.toString().trim().replaceAll("/*\\*", ""));//匹配的时候去掉前面的/*
````