## Presentation

The Network Inspector plugin allows you to inspect your network requests.

## UI features
[View screenshot](../blob/master/assets/images/network_inspector.jpg)  
[View screenshot](../blob/master/assets/images/network_inspector_request.jpg)  
[View screenshot](../blob/master/assets/images/network_inspector_response.jpg)  
[View screenshot](../blob/master/assets/images/network_inspector_response2.jpg)  

## Shortcuts
None (yet)

## Plug the Network Inspector into your Networking library

### OkHttp client
If you’re using [Square’s OkHttp](https://square.github.io/okhttp/) to make your network requests (or a library on top of OkHttp, like [Square’s Retrofit](https://square.github.io/retrofit/) or [Fast Android Networking](https://github.com/amitshekhariitbhu/Fast-Android-Networking)), you have to add an additional dependency:

`implementation "com.toolsfordevs.fast-beta:networkexplorer-module-okhttp:$version"`

Then, you need to add an interceptor on your OkHttp client.

    val client:OkHttpClient = OkHttpClient.Builder()
        .addInterceptor(FastInterceptor())        // Choose between this
        .addNetworkInterceptor(FastInterceptor()) // or this
        .build();

Example if you’re using Retrofit:

    val client:OkHttpClient = OkHttpClient.Builder()
        .addInterceptor(FastInterceptor())        // Choose between this
        .addNetworkInterceptor(FastInterceptor()) // or this
        .build();
    
    val service= Retrofit.Builder()
            .client(client)
            .[...]
            .build()
            .create(MyService::class.java)

If you choose `addInterceptor`: 
* you will only see your custom headers
* you will not see OkHttp’s automatic headers
* you will not see the request’s body data (if any)
* you will not see redirection (if any)

If you choose `addNetworkInterceptor`:
* you will see your custom headers
* you will see OkHttp’s automatic headers
* you will see the request’s body data (if any)
* you will see redirections (if any)

About redirections, let’s take an example. Suppose we want to do a request on http://www.example.com which actually redirects to its SSL counterpart https://www.example.com.

If we choose `addNetworkInterceptor`, two requests will be displayed in the Network Inspector:  
GET http://www.example.com 302 // 302 indicates the redirection  
GET https://www.example.com 200  

If we choose `addInterceptor`, only one request will be displayed in the Network Inspector:  
GET http://www.example.com 200 // OkHttp took care of the redirection and returned content from https://www.example.com  

### Other HTTP clients
We currently don’t support other HTTP clients. But we can. The Network Inspector has been designed with extension in mind, so nothing prevents us to support other HTTP clients (and libraries).

Please reach out via the [contact page](https://www.fast-sdk.com#contact) if you need to get support for another library.