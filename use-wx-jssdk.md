#从微信开放平台下载jssdk点我下载

<p>这里面我使用了php的对应jssdk。
不过下载下来的文件是无法正常使用的，需要修改。
问题出在curl部分。我在测试的时候返回的token和ticket都为空。
将jssdk.php里面的</p>

<p>curl_setopt($curl, CURLOPT_SSL_VERIFYPEER, true);</p>
<p>curl_setopt($curl, CURLOPT_SSL_VERIFYHOST, true);</p>

<p>改成</p>

<p>curl_setopt($curl, CURLOPT_SSL_VERIFYPEER, false);</p>
<p>curl_setopt($curl, CURLOPT_SSL_VERIFYHOST, false); </p>
<p>--OR curl_setopt($curl, CURLOPT_SSL_VERIFYHOST, 2);--
</p>
<p>这样子就不会curl就不会报60错误了 记得先绑定安全服务器域名</p>