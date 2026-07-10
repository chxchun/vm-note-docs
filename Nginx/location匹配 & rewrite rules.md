# location匹配 & rewrite rules

**一、location匹配**  
1、语法：location [ = | ~ | ~* | ^~ ] uri { ... }   
可选修饰符说明：  
（1）=，表示精确匹配；  
（2）~，正则匹配，区分大小写；  
（3）~*，正则匹配，不区分大小写；  
（4）^~，最大匹配匹配上后，不再进行正则匹配。  

2、简单匹配总结：  
规则：location匹配会先进行左前缀最大匹配（精确匹配、完全匹配其实也相当于左前缀最大匹配，只是刚好全部匹配上了），左前缀最大匹配匹配完后再会根据情况是否继续进行下一步正则匹配，不会再进行正则匹配情况：精确匹配、前面加了^~修饰符的location。  
简单来说就是：先进行左前缀最大匹配（无先后顺序），匹配完（未出现精确匹配、前面加了^~修饰符的location情况）则再进行正则匹配（按先后顺序匹配，匹配上后不再往后匹配），正则匹配上则以正则匹配结果进行资源获取，否则以前面左前缀最大匹配结果进行资源获取。  

3、例子：  
```
......
location / {
	return 200 "A root location\n";
}
location ^~ /test/ {
	return 200 "B 匹配后终止正则匹配\n";
}
location = /test/test.html {
	return 200 "C 精确匹配，匹配后不再进行正则匹配\n";
}
location ~ /regular/[0-9]+/* {
	return 200 "D 正则匹配，匹配上不再进行其他正则匹配\n";
}
location ~ \.html$ {
	return 200 "E 正则匹配html结尾\n";
}
......
```

结果：  
![image.png](../static/uploads/2023-03-02-cg06ojtql1nuk5jq89jg.png)  

**二、rewrite rules**  
1、语法：rewrite regex replacement [flag];   
2、语境（即可在哪些模块下使用）：server if location  
3、flag 解析  
（1）last： 用replacement这个url 重新进行location匹配,即跳出当前location重新进入server块以新的url匹配，超过10次匹配不到报500错误，客户端url不变；  
（2）break： break指令停止当前脚本的执行，不再匹配，即以当前重写的url直接进行资源获取；  
（3）redirect：返回302重定向，只是临时跳转,地址未变，搜索引擎会抓取新的内容而保留旧的地址。因为服务器返回302，所以搜索引擎会认为新的网址是暂时的；  
（4）permanent：返回301重定向，页面永久跳转到新页面，搜索引擎会抓取新的内容的同时将旧的地址替换为重定向后的网址。  

4、应用  
```
......
root html;
#A:
location /first {
	rewrite /first(.*)$ /second$1 last;
	return 200 "first\n";
}

#B:
location /second {
	rewrite /second(.*)$ /third$1 break;
	return 200 "second\n";
}

#C:
location /third {
	return 200 "third\n";
}
......

```

其中html目录结构：  
![image.png](../static/uploads/2023-03-02-cg06p9lql1nuk5jq89kg.png)  

html/third/3.txt 内容：  
![image.png](../static/uploads/2023-03-02-cg06pj5ql1nuk5jq89l0.png)  

请求 /first/3.txt：  

（1）匹配location A，然后规则：rewrite /first(.*)$ /second$1 last; rewrite得到 /second/3.txt；  

（2）使用 /second/3.txt 重新location匹配，匹配到location B，然后规则：rewrite /second(.*)$ /third$1 break; rewrite得到 /third/3.txt;  

（3）由于前面的rewrite flag为break，所以不再进行location 匹配即不会匹配到location C，而是直接进行资源获取，返回 html/third/3.txt 内容。  

![image.png](../static/uploads/2023-03-02-cg06ps5ql1nuk5jq89lg.png)  

请求 /third/3.txt：  
（1）匹配到 location C，该规则直接返回内容third\n  
![image.png](../static/uploads/2023-03-02-cg06q25ql1nuk5jq89m0.png)  