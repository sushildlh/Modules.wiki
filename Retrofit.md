use same method with every interface method Client ...

    public class RetrofitApiClient {
    public static final String Base_URL = " http://xxxxxx.com";
    
    public static Retrofit getClient() {
        HttpLoggingInterceptor interceptor = new HttpLoggingInterceptor();
        interceptor.setLevel(HttpLoggingInterceptor.Level.BODY);
        OkHttpClient client = new OkHttpClient.Builder().addInterceptor(interceptor).build();
        
        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl(Base_URL)
                .client(client)
                .addConverterFactory(GsonConverterFactory.create())
                .build();
        
        return retrofit;
    }
    
    }