# ingress

```mermaid
graph LR;
  pub-->|rtmp|go-rtmp
  gstreamer-->|webrtc|livekit;
  subgraph ingress
  go-rtmp-->|io.copy|relay-->|flv localhost:9090|gstreamer
  end
```

```mermaid
graph TD;
  runService-->svc.Run-->Q[req := <-s.rtmpPublishRequests]-->handleNewRTMPPublisher-->launchHandler-->runHandler-->HandleIngress-->h.buildPipeline--> media.New-->NewInput-->NewHTTPRelaySource-->X["gst.NewElementWithName(appsrc, FlvAppSource)"]-->QQ["gst.NewElement(decodebin3)"]
  runService-->rtmp.NewRTMPServer-->Z["rtmpsrv.Start(conf, svc.HandleRTMPPublishRequest)"].->h.OnPublishCallback-->svc.HandleRTMPPublishRequest-->T[s.rtmpPublishRequests <- r]-->Q

```

# 本地编译

- config.yaml是k8s里的ingress部分，拿过来就行
- `usr/local/bin`执行`ln /home/jinlei/gocodes/src/ingress/main ./ingress -s`
- `GST_DEBUG="*:4"  ./main -config=config.yaml`

# gst调试自己的编码器

- gst库在，直接挪过去就好使`/usr/lib/x86_64-linux-gnu/gstreamer-1.0`

# react
  
- 调试client sdk module： 先要在sdk，yarn build，然后https://classic.yarnpkg.com/en/docs/cli/link
- client sdk里面的log 打不出来文件名 显示` installhook.js`

  原因是装了react chrome插件，停了就好了 😢 
