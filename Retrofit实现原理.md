# Retrofit注解类型
***

[参考一](https://blog.csdn.net/weixin_36709064/article/details/82468549)

[参考二](https://www.cnblogs.com/ut2016-progam/p/5687798.html)

**请求类**
```
@GET、@POST、@PUT、@DELETE、@PATCH、@HEAD、@OPTIONS、@HTTP
```

**参数类**
```
@Header
  
@GET("login")
Call<UserInfo> login(@Header("Authorization") String authorization);
```
```
@Headers

/**
* 热搜
* https://www.wanandroid.com//hotkey/json
*/

@GET("hotkey/json")
@Headers("Cache-Control: public, max-age=36000")
Observable<BaseResponse<List<TopSearchData>>> getTopSearchData();
```
```
@Part

/**
* 上传一张图片 另一种写法
* @param file
* @return
*/

@Multipart
@POST()
Call<ResponseBody> uploadFile(@Url String url, @Part() RequestBody file);
 
/**
* 上传数量确定的多张图片
* @param description
* @param img1
* @param img2
* @param img3
* @return
*/

@POST("web/shrink")
Call<ResponseBody> uploadFiles(@Part("filename") String description,
                                   @Part("img\"; name=\"img1.png") RequestBody img1,
                                   @Part("img\"; name=\"img2.png") RequestBody img2,
                                   @Part("img\"; name=\"img3.png") RequestBody img3);

```
```
@Parts

/**
* 上报数量不定的多张图片 版本1
* @param params
* @return
*/

@Multipart
@POST("web/shrink")
Call<ResponseBody> uploadFile(@PartMap Map<String, RequestBody> params);
```
```
@Url

自行先访问url

@GET
Call<Movies> requestMovies(@Url String url);
```
```
@Body

将请求参数放到请求体中,适用于POST请求

@POST("/")
Call<WeatherBeans> requestWeatherBeans(@Body RequestParams parama);
 
class RequestParams {
    public String app;
    public int weaid;
    public int appkey;
    public String sign;
    public String format;
}
```
```
@Path

所有在网址中的参数（URL的问号前面）

/**
* https://www.wanandroid.com/lg/collect/list/0/json
*/

@GET("lg/collect/list/{page}/json")
Observable<BaseResponse<ArticleListData>> getCollectList(@Path("page") int page);
```
```
@Query

query：中文翻译是疑问、问好，URL问号后面的参数

/**
* https://www.wanandroid.com/project/list/1/json?cid=294
*/

@GET("project/list/{page}/json")
Observable<BaseResponse<ArticleListData>> getProjectListData(@Path("page") int page, @Query("cid") int cid);
```
```
@QueryMap

相当于多个@Query 

/**
* https://www.wanandroid.com/lg/todo/v2/list/{page}/json
*/

@GET("lg/todo/v2/list/{page}/json")
Observable<BaseResponse<TodoListData>> getTodoListData(@Path("page") int page, @QueryMap Map<String, Object> map);
```
```
@Field

用于POST请求，提交单个数据

/**
* https://www.wanandroid.com/user/login
*/

@POST("user/login")
@FormUrlEncoded
Observable<BaseResponse<LoginData>> login(@Field("username") String username, @Field("password") String password);
```
```
@FieldMap

/**
* 新增一条TODO
* https://www.wanandroid.com/lg/todo/add/json
* <p>
* title: 新增标题（必须）
* content: 新增详情（可选）
* date: 2018-08-01 预定完成时间（不传默认当天，建议传）
* type: 大于0的整数（可选）；
* priority 大于0的整数（可选）；
*/

@POST("lg/todo/add/json")
@FormUrlEncoded
Observable<BaseResponse<TodoItemData>> addTodo(@FieldMap Map<String, Object> map);
```

**标记类**

```
@FormUrlEncoded

主要是做表单提交，与@POST结合使用
```
```
@Multipart

主要是与@POST结合使用做文件的上传
```
```
@streaming

主要做大文件下载

@GET
@Streaming
Call<ResponseBody> downloadImage(@Url String url);
```