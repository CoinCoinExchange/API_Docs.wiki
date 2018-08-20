# 用户API服务接口规范

### 1引言
#### 1.1 文档概述
此文档提供对外标准交互流程、联机接口的定义和安全规范。

### 2 接口描述
#### 2.1 接口约定
接口协议： HTTPS
连接方式： 双向HTTPS协议， 需要TLS1.1及以上

API访问地址： https://uapi.coins95.com

<table>
<tr>
<th>参数</th>
<th>说明</th>
</tr>
<tr>
<td>IP</td>
<td>系统地址(可以为域名或者IP)</td>
</tr>
<tr>
<td>Port</td>
<td>端口</td>
</tr>
<tr>
<td colspan="2"><b>Header 请求参数：</b></td>
</tr>
<tr>
<td>AccessKey</td>
<td>访问key,通过官方网站获取</td>
</tr>
<tr>
<td>Version</td>
<td>版本号,目前默认为1.0</td>
</tr>
<tr>
<td>Timestamp</td>
<td>时间戳，时区Asia/Shanghai 格式：uuuu-MM-dd'T'HH:mm:ss，在请求时会校验时间戳，目前设置20秒内有效。</td>
</tr>
<tr>
<td>Sign</td>
<td>签名</td>
</tr>
<tr>
<td>Content-Type</td>
<td>application/json</td>
</tr>
</table>

消息内容：以HTTPS请求的方式进行相互之间通信，作为参数使用的数据包均以JSON格式进行内容的定义，使用UTF-8的编码方式。为了避免类型错误带来的异常影响，所有数值都是字符型。