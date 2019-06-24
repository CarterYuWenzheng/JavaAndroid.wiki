## 基本用法 ##

```
/**
* 第一步：将Http请求（API）转换为Java接口
*/
public interface ApiService {
  @GET("users/{user}/repos")
  Call<List<Repo>> listRepos(@Path("user") String user);
}

/**
* 第二步：Retrofit生成API接口的实现
*/
Retrofit retrofit = new Retrofit.Builder()
    .baseUrl("https:******")
    .build();

ApiService service = retrofit.create(ApiService.class);

/**
* 第三步：使用实现好的接口请求
* 同步请求，调用execute；异步请求，调用enqueue；
*/
Call<List<Repo>> repos = service.listRepos("octocat");
call.enqueue(new Callback<Response<PersonalInfo>>() {
            @Override
            public void onResponse(Call<Response<PersonalInfo>> call, Response<Response<PersonalInfo>> response) {
                //数据请求成功
            }

            @Override
            public void onFailure(Call<Response<PersonalInfo>> call, Throwable t) {
                //数据请求失败
            }
        });
```

## 结合Rxjava的用法 ##

```

public interface PersonalProtocol {
    @FormUrlEncoded
    @POST("user/personal_list_info")
    Observable<PersonalInfo> getPersonalListInfo(@Field("cur_page") int page);
}

// 添加公共参数拦截器       
HttpCommonInterceptor commonInterceptor = new HttpCommonInterceptor.Builder()
          .addHeaderParams("paltform","android")
          .addHeaderParams("userToken","1234343434dfdfd3434")
          .addHeaderParams("userId","123445")     
          .build(); 

OkHttpClient okHttpClient = new OkHttpClient()
                    .newBuilder()
                    //设置连接时间
                    .connectTimeout(500, TimeUnit.MILLISECONDS)
                    //设置读时间
                    .readTimeout(1000, TimeUnit.MILLISECONDS)
                    //设置写时间
                    .writeTimeout(1000, TimeUnit.MILLISECONDS)
                    //设置缓存
                    .cache(new Cache(app.getExternalCacheDir(), 10 * 1024 * 1024))
                    //拦截器
                    .addInterceptor(commonInterceptor)
                    .build();;

Retrofit retrofit = new Retrofit.Builder().baseUrl("www.xxxx.com")
        .client(okHttpClient)
        .addConverterFactory(GsonConverterFactory.create(buildGson()))
        .addCallAdapterFactory(RxJavaCallAdapterFactory.create())
        .build();

PersonalProtocol personalProtocol = retrofit.create(PersonalProtocol.class);

rx.Observable<PersonalInfo> observable  = personalProtocol.getPersonalListInfo(12);

observable.subscribeOn(Schedulers.io()) 
          .observeOn(AndroidSchedulers.mainThread())//最后在主线程中执行
          .subscribe(new Subscriber<PersonalInfo>() {
              @Override
              public void onCompleted() {

              }

               @Override
               public void onError(Throwable e) {
                     //请求失败
               }

               @Override
               public void onNext(PersonalInfo personalInfo) {
                     //请求成功
               }
          });

/**
* 添加GSON规则
*/
public static Gson buildGson() {
        Gson gson = new GsonBuilder()
                .serializeNulls()
                .registerTypeAdapter(int.class, new GsonIntegerDefaultAdapter())
                .create();
        return gson;
    }

public class GsonIntegerDefaultAdapter implements JsonSerializer<Integer>, JsonDeserializer<Integer> {
    @Override
    public Integer deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context)
            throws JsonParseException {
        try {
            if (json.getAsString().equals("") || json.getAsString().equals("null")) {//定义为int类型,如果后台返回""或者null,则返回0
                return 0;
            }
        } catch (Exception ignore) {
        }
        try {
            return json.getAsInt();
        } catch (NumberFormatException e) {
            throw new JsonSyntaxException(e);
        }
    }

    @Override
    public JsonElement serialize(Integer src, Type typeOfSrc, JsonSerializationContext context) {
        return new JsonPrimitive(src);
    }
}
```