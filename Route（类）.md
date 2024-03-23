# Route
每当使用 page.route() 或 browser_context.route() 设置网络路由时，Route 对象允许处理该路由。
## 方法
### abort
中止路由的请求。
### 用法
```python
route.abort()
route.abort(**kwargs)
```
### 参数
* error_code 字符串类型（可选）

    可选的错误码，默认为failed。可以是下面的任意一个：

    * 'aborted'-操作被阻止（由于用户操作）

    * 'accessdenied'-访问资源被拒绝

    * 'addressunreachable'-IP 地址无法访问。通常意味着没有到指定主机或网络的路由。

    * 'blockedbyclient'-请求被客户端阻止。

    * 'blockedbyresponse'-请求失败，因为响应中附带了未满足要求的内容（例如 'X-Frame-Options' 和 'Content-Security-Policy'）。

    * 'connectionaborted'-由于未收到已发送数据的确认（ACK），连接超时。

    * 'connectionclosed'-连接已关闭（因为TCP的FIN）。

    * 'connectionfailed'-连接尝试失败。

    * 'connectionrefused'-连接请求被拒绝。

    * 'connectionreset'-连接被重置（因为TCP RST）

    * 'internetdisconnected'-网络连接丢失。

    * 'namenotresolved'-主机名无法解析。

    * 'timedout'-超时。

    * 'failed'-默认值。
### 返回值
* NoneType
### continue_
继续路由的请求。
### 用法
* 同步
```python
def handle(route, request):
    # override headers
    headers = {
        **request.headers,
        "foo": "foo-value", # set "foo" header
        "bar": None # remove "bar" header
    }
    route.continue_(headers=headers)

page.route("**/*", handle)
```
* 异步
```python
async def handle(route, request):
    # override headers
    headers = {
        **request.headers,
        "foo": "foo-value", # set "foo" header
        "bar": None # remove "bar" header
    }
    await route.continue_(headers=headers)

await page.route("**/*", handle)
```
### 参数
* headers 字典类型（可选）

如果设置，将更改请求的 HTTP 标头。标头的值将被转换为字符串。

* method 字符串类型（可选）

改变请求方法（GET POST)

* post_data 字符串、字节串或可序列化对象（可选）

如果设置了post_data参数，它将更改请求的 post 数据。这个参数可以是字符串、字节串或者是一个可序列化的对象。

* url 字符串类型（可选）

如果设置，则更改请求的URL。新的URL必须与原始URL具有相同的协议。
### 返回值
* NoneType
### 细节
请注意，诸如URL或标头的任何覆盖仅适用于正在路由的请求。如果此请求导致重定向，则不会将覆盖应用于新的重定向请求。如果要通过重定向传播标头，请改用route.fetch() 和route.fulfill()的组合。
### fallback
当多个路由匹配给定的模式时，它们按照相反的注册顺序运行。这样，最后注册的路由总是可以覆盖所有之前的路由。在下面的示例中，请求将首先由最底部的处理程序处理，然后会回退到之前的一个，最后将被第一个注册的路由中止。
### 用法
* 同步
```python
page.route("**/*", lambda route: route.abort())  # Runs last.
page.route("**/*", lambda route: route.fallback())  # Runs second.
page.route("**/*", lambda route: route.fallback())  # Runs first.
```
* 异步
```python
await page.route("**/*", lambda route: route.abort())  # Runs last.
await page.route("**/*", lambda route: route.fallback())  # Runs second.
await page.route("**/*", lambda route: route.fallback())  # Runs first.
```
当您想要单独的处理程序处理不同类型的请求时，例如 API 调用与页面资源或 GET 请求与 POST 请求时，注册多个路由非常有用，就像下面的示例中一样。
* 同步
```python
# Handle GET requests.
def handle_get(route):
    if route.request.method != "GET":
        route.fallback()
        return
  # Handling GET only.
  # ...

# Handle POST requests.
def handle_post(route):
    if route.request.method != "POST":
        route.fallback()
        return
  # Handling POST only.
  # ...

page.route("**/*", handle_get)
page.route("**/*", handle_post)
```
* 异步
```python
# Handle GET requests.
async def handle_get(route):
    if route.request.method != "GET":
        await route.fallback()
        return
  # Handling GET only.
  # ...

# Handle POST requests.
async def handle_post(route):
    if route.request.method != "POST":
        await route.fallback()
        return
  # Handling POST only.
  # ...

await page.route("**/*", handle_get)
await page.route("**/*", handle_post)
```
当回退到后续处理程序时，也可以修改请求，这样中间路由处理程序就可以修改请求的URL、方法、标头和postData。
* 同步
```python
def handle(route, request):
    # override headers
    headers = {
        **request.headers,
        "foo": "foo-value", # set "foo" header
        "bar": None # remove "bar" header
    }
    route.fallback(headers=headers)

page.route("**/*", handle)
```
* 异步
```python
async def handle(route, request):
    # override headers
    headers = {
        **request.headers,
        "foo": "foo-value", # set "foo" header
        "bar": None # remove "bar" header
    }
    await route.fallback(headers=headers)

await page.route("**/*", handle)
```
### 参数
* headers 字典类型（可选）

如果设置，将会改变请求头，且会被转成字符串。

* method 字符串类型（可选）

改变请求方法（GET POST)

* post_data 字符串、字节串或可序列化对象（可选）

如果设置了post_data参数，它将更改请求的 post 数据。这个参数可以是字符串、字节串或者是一个可序列化的对象。

* url 字符串类型（可选）

如果设置，则更改请求的URL。新的URL必须与原始URL具有相同的协议。
### 返回值
* NoneType

### fetch
使用 Playwright 中的 fetch 方法时，它会执行请求并获取结果，但不会立即返回结果，而是留下了一个机会让你修改响应，然后再决定是否继续处理响应。换句话说，fetch 方法提供了一种方式来获取请求的结果，并在结果返回之前对其进行修改。这对于需要在处理响应之前进行某些修改或预处理的情况很有用。
### 用法
* 同步
```python
def handle(route):
    response = route.fetch()
    json = response.json()
    json["message"]["big_red_dog"] = []
    route.fulfill(response=response, json=json)

page.route("https://dog.ceo/api/breeds/list/all", handle)
```
* 异步
```python
async def handle(route):
    response = await route.fetch()
    json = await response.json()
    json["message"]["big_red_dog"] = []
    await route.fulfill(response=response, json=json)

await page.route("https://dog.ceo/api/breeds/list/all", handle)
```
### 参数
* headers 这个就不解释了

* max_redirects int类型（可选）

自动跟随的最大重定向次数。如果超过此次数，将会抛出错误。默认为20。将其设置为0以禁止跟随重定向。

* method 字符串类型（可选）POST GET

设置之后将会改变请求方法

* post_data 字符串、字节串或可序列化对象（可选）

允许设置请求的post数据。如果数据参数是一个对象，它将被序列化为json字符串，并且如果没有明确设置，则content-type标头将被设置为application/json。否则，如果没有明确设置，则content-type标头将被设置为application/octet-stream。

* timeout 浮点型（可选）

请求超时时间，单位为毫秒。默认为30000（30秒）。将其设置为0以禁用超时。

* url

### 返回值
* APIResponse
### 细节
请注意，headers 选项将应用于获取的请求以及由其发起的任何重定向。如果您只想将标头应用于原始请求，而不应用于重定向，请查看 route.continue_()。
### fulfill
自定义响应。
### 用法
以下是使用404响应履行所有请求的示例：
* 同步
```python
page.route("**/*", lambda route: route.fulfill(
    status=404,
    content_type="text/plain",
    body="not found!"))
```
* 异步
```python
await page.route("**/*", lambda route: route.fulfill(
    status=404,
    content_type="text/plain",
    body="not found!"))
```
以下是提供静态文件的示例：
* 同步
```python
page.route("**/xhr_endpoint", lambda route: route.fulfill(path="mock_data.json"))
```
* 异步
```python
await page.route("**/xhr_endpoint", lambda route: route.fulfill(path="mock_data.json"))
```
### 参数
* body 字符串或字节串（可选）

作为响应体

* content_type 字符串类型（可选）

如果设置了，相当于设置了Content-Type响应头

* headers

* json （可选）

json响应

* path

用于指定要响应的文件的路径。它可以是一个字符串或者一个 pathlib.Path 对象。如果提供了这个参数，Playwright 将使用指定的文件作为响应的内容。响应的内容类型将根据文件的扩展名自动推断。如果路径是相对路径，则相对于当前的工作目录进行解析。

* response APIResponse类型（可选）

使用 APIResponse 来履行路由的请求。可以使用履行选项覆盖响应的各个字段（如标头）。

* status 响应码，默认200.

### 返回值
* NoneType

## 属性
### request
这个属性指的是在使用 Playwright 中的路由（Route）时，表示要被路由的请求。路由（Route）是 Playwright 中的一个功能，允许你拦截、修改和模拟浏览器中发出的请求。request 属性存储了当前路由的请求信息，包括请求的 URL、方法、头部信息、请求体等。通过访问这个属性，你可以检查和操作当前路由的请求信息，例如根据需要修改请求的 URL、头部或请求体。
### 用法
* route.request
### 返回值
* Request