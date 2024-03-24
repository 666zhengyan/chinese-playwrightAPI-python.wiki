# APIResponse
APIResponse类表示由api_request_context.get()和类似方法返回的响应。
* 同步
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    context = playwright.request.new_context()
    response = context.get("https://example.com/user/repos")
    assert response.ok
    assert response.status == 200
    assert response.headers["content-type"] == "application/json; charset=utf-8"
    assert response.json()["name"] == "foobar"
    assert response.body() == '{"status": "ok"}'
```
* 异步
```python
import asyncio
from playwright.async_api import async_playwright, Playwright

async def run(playwright: Playwright):
    context = await playwright.request.new_context()
    response = await context.get("https://example.com/user/repos")
    assert response.ok
    assert response.status == 200
    assert response.headers["content-type"] == "application/json; charset=utf-8"
    assert response.json()["name"] == "foobar"
    assert await response.body() == '{"status": "ok"}'


async def main():
    async with async_playwright() as playwright:
        await run(playwright)

asyncio.run(main())
```
## 方法
### body
返回响应体
### 用法
* api_response.body()
### 返回值
* 字节
### dispose
释放此响应的正文。如果未调用，则正文将一直保存在内存中，直到上下文关闭。
### 用法
* api_response.dispose()
### 返回值
* NoneType
### json
返回响应主体的JSON表示形式。如果响应主体无法通过JSON.parse解析，则此方法将抛出异常。
### 用法
* api_response.json()
### 返回值
* Serializable
### text
返回响应主体的文本表示形式
### 用法
* api_response.text()
### 返回值
* 字符串
## 属性
### headers
http对象响应头
### 用法
* api_response.headers
### 返回值
* 字典
### headers_array
一个包含与此响应关联的所有请求HTTP头部的数组。头部名称未经小写处理。具有多个条目的头部，例如Set-Cookie，在数组中会出现多次。
### 用法
* api_response.headers_array
### 返回值
* 一个包含字典的列表
### ok
包含一个布尔值，指示响应是否成功（状态在200-299范围内）。
### 用法
* api_response.ok
### 返回值
* 布尔类型
### status
状态码
### 用法
* api_response.status
### 返回值
* 整型
### status_text
包含响应的状态文本（例如，通常对于成功会是“OK”）。
### 用法
* api_response.status_text
### 返回值
* 字符串
### url
包含响应的url
### 用法
* api_response.url
### 返回值
* 字符串