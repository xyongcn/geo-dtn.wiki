EndpointIDPattern中match方法
---
 * 由于在匹配类似dtn://192.168.5.11.wu.com/*这样的连接的时候，需要去掉后面的/*来匹配，原有的匹配代码(如下)不能去掉最后的/*，因此需要修改正则表表达式。（理论上来说应该是匹配前面的ip标识，暂且先不修改那么多）
````
return eid.str().trim().startsWith(this.toString().trim().replaceAll("\\*", ""));
修改为
return eid.str().trim().startsWith(this.toString().trim().replaceAll("/*\\*", ""));//匹配的时候去掉前面的/*
````

 * 由于在EndpointID的equals方法里面，是通过比对url完全一样才认为这两个EndpointID是一样的。但是，实际中dtn的url不仅包括了这个dtn的节点的名字，还包括了上层应用的名字，所以在判断的时候不能按照EndpointID的equals方法来完成匹配。利用下述的正则表达式来完成匹配，这样只要给最后的id加上‘/‘，或者什么也不用添加就能匹配，从而屏蔽了后续的文件目录的影响。
````
String s1="dtn://192.168.5.11.wu.com/test";
String s2="dtn://192.168.5.11.wu.com//*";
String s3="dtn://192.168.5.11.wu.com";
		
Pattern pattern=Pattern.compile("^dtn://[0-9]{1,3}.[0-9]{1,3}.[0-9]{1,3}.[0-9]{1,3}.[A-Za-z]+.[A-Za-z]+($|/)");
Matcher mat=pattern.matcher(s1);
while(mat.find()){
	System.out.println(mat.group()); 
}
````
