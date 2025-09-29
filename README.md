# 前端
webSocket -> 构造函数 -> new WebSocket(url, protocols) -> 返回 WebSocket 对象
open 
close
error
message

# 后端
ws -> 构造函数 -> new WebSocket.Server(options, callback) -> 返回 WebSocket.Server 对象
open 
close
error
connection
   message  ws server -> ws client -> send(data) -> ws client onmessage
