use same method with every interface method Client ...

    public class ApiClient {
    public static final String Base_URL = " http://togglebits.in/pet-health/";
    
    public static RetrofitApi getClient() {
        HttpLoggingInterceptor interceptor = new HttpLoggingInterceptor();
        interceptor.setLevel(HttpLoggingInterceptor.Level.BODY);
        OkHttpClient client = new OkHttpClient.Builder().addInterceptor(interceptor).build();
        
        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(Base_URL)
                .client(client)
                .addConverterFactory(GsonConverterFactory.create())
                .build();
        
        return retrofit.create(RetrofitApi.class);
    }
    
    public static <T> void callRetrofit(Call<T> call, final int i) {
        
        call.enqueue(new Callback<T>() {
            @Override
            public void onResponse(Call<T> call, Response<T> response) {
                if(i==1){
                    User user = (User) response.body(); // use the user object for the other fields
                }else if (i==2){
                    Patient user = (Patient) response.body();
                }
                
                
            }
            
            @Override
            public void onFailure(Call<T> call, Throwable t) {
                
            }
        });
        
    }

Create your interface and it's all methods.

        public interface RetrofitApi{
    
        @FormUrlEncoded
        @POST("login")
        Call<Result> login(@Field("mobile") String mobile, @Field("password") String password);
    
    
        }

use like this in your Activity or Fragment.

     Call<User> call = ApiClient.getClient().login("sam","123456");
     ApiClient.callRetrofit(call,1);

Gradle dependencies are 

    implementation 'com.squareup.retrofit2:retrofit:2.4.0'
    implementation 'com.squareup.retrofit2:converter-gson:2.4.0'
    implementation 'com.squareup.okhttp3:okhttp:3.4.1'
    implementation 'com.squareup.okhttp3:logging-interceptor:3.4.1'