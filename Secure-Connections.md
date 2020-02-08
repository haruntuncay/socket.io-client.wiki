
## Secure Connections

You can have your connections use the secure versions of the `http` and `ws` protocols by providing SSL/TLS capable `okhttp3.Call.Factory` and `okhttp3.WebSocket.Factory` instances. You can use the `IO#callFactory(Call.Factory callFactory)` and `IO#webSocketFactory(WebSocket.Factory webSocketFactory)` to provide your call and websocket factories, respectively. Here is an example of how you can create  an `okhttp3.OkHttpClient` that uses custom public certificates and how to secure your socket.io client:
```
CertificateFactory certificateFactory = CertificateFactory.getInstance("X.509");  
Certificate cert = certificateFactory.generateCertificate(new FileInputStream("path\\to\\certificate.pem"));  
  
// Put the certificates a key store.  
char[] password = "password".toCharArray(); // Any password will work.  
  
KeyStore keyStore = KeyStore.getInstance(KeyStore.getDefaultType());  
keyStore.load(null, password);  
keyStore.setCertificateEntry("cert", cert);  
  
// Use it to build an X509 trust manager.  
KeyManagerFactory keyManagerFactory = KeyManagerFactory.getInstance("SunX509");  
keyManagerFactory.init(keyStore, password);  
  
TrustManagerFactory trustManagerFactory = TrustManagerFactory.getInstance("SunX509");  
trustManagerFactory.init(keyStore);  
  
SSLContext sslContext = SSLContext.getInstance("TLS");  
sslContext.init(keyManagerFactory.getKeyManagers(), trustManagerFactory.getTrustManagers(), null);  
SSLSocketFactory sslSocketFactory = sslContext.getSocketFactory();  
  
X509TrustManager trustManager = (X509TrustManager) trustManagerFactory.getTrustManagers()[0];  
  
OkHttpClient secureClient = new OkHttpClient.Builder()  
			        .hostnameVerifier((hostname, session) -> "localhost".equals(hostname))  
			        .sslSocketFactory(sslSocketFactory, trustManager)  
			        .build();

Socket secureSocket = IO.of("https://localhost:3000/")  
                        .callFactory(secureClient)  
                        .webSocketFactory(secureClient)  
                        .socket();
```

**Note**: Notice that in this example, the url you pass to the `IO#of(String url)` is explicitly stated as **"https"**. This is necessary as it's how `OkHttp` can tell that we want to use the secure protocols.

**Note**: You can checkout [okhttp(https) website](https://square.github.io/okhttp/https/) and [custom trust store sample code from okhttp](https://github.com/square/okhttp/blob/master/samples/guide/src/main/java/okhttp3/recipes/CustomTrust.java) for more details on how to create SSL/TLS enabled `OkHttpClient`s.
