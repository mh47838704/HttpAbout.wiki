rfc协议：https://www.ietf.org/rfc/rfc2616.txt

# http chunk
传输模式解决服务器向客户端推流的问题，通过该方式客户端不会主动关闭与服务器的连接，这样服务器就可以不断的向客户端推送内容的流
19.4.6 Introduction of Transfer-Encoding

   HTTP/1.1 introduces the Transfer-Encoding header field (section
   14.41). Proxies/gateways MUST remove any transfer-coding prior to
   forwarding a message via a MIME-compliant protocol.

   A process for decoding the "chunked" transfer-coding (section 3.6)
   can be represented in pseudo-code as:

       length := 0
       read chunk-size, chunk-extension (if any) and CRLF
       while (chunk-size > 0) {
          read chunk-data and CRLF
          append chunk-data to entity-body
          length := length + chunk-size
          read chunk-size and CRLF
       }
       read entity-header
       while (entity-header not empty) {
          append entity-header to existing header fields
          read entity-header
       }
       Content-Length := length
       Remove "chunked" from Transfer-Encoding

# http range
http range的方式用于支持客户端获取指定对象的部分数据，这种方式有几种应用场景，如用户想要从视频的指定部分开始看起，或者是用户想要通过并发下载大对象的不同部分加速大对象的下载