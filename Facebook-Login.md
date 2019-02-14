        
Initialization of CallBackManager And Button.

        CallbackManager  callbackManager = CallbackManager.Factory.create();
        Button loginButton = (Button) findViewById(R.id.facebook);
        loginButton.setOnClickListener(this);

And use this facebookIntegration() method in your onClick method.

      private void facebookIntegration() {
        
        LoginManager.getInstance().logInWithReadPermissions(this, Arrays.asList("email"));
        //  LoginButton.setLoginBehavior(LoginBehavior.WEB_ONLY);
        LoginManager.getInstance().registerCallback(callbackManager,
                new FacebookCallback<LoginResult>() {
                    @Override
                    public void onSuccess(LoginResult loginResult) {
                        // App code
                        
                        Bundle facebookBundle = getFacebookData(loginResult.getAccessToken());
                        
                    }
                    
                    @Override
                    public void onCancel() {
                        //  Log.d("sam", "cancel");
                        // App code
                    }
                    
                    @Override
                    public void onError(FacebookException exception) {
                        // Log.d("sam", new Gson().toJson(exception));
                        // App code
                    }
                });
    }
    
    private Bundle getFacebookData(final AccessToken token) {
        final Bundle facebookBundle = new Bundle();
        facebookBundle.putString("fields", "id,name,email");
        
        GraphRequest request = GraphRequest.newMeRequest(token,
                new GraphRequest.GraphJSONObjectCallback() {
                    
                    @Override
                    public void onCompleted(JSONObject object, GraphResponse response) {
                        String name = "", email = "", id = "";
                        try {
                            name = object.getString("name");
                        } catch (JSONException e) {
                            name = "";
                            e.printStackTrace();
                            
                        }
                        
                        try {
                            email = object.getString("email");
                        } catch (JSONException e) {
                            email = "";
                            e.printStackTrace();
                            
                        }
                        
                        try {
                            id = object.getString("id");
                        } catch (JSONException e) {
                            id = "";
                            e.printStackTrace();
                            
                        }
                        
                        Log.d("sam", name + " " + email + " "+ id);
                        
                        Log.d("sam", "Object = " + object.toString());
                        
                    }
                });
        request.setParameters(facebookBundle);
        request.executeAsync();
        
        
        return facebookBundle;
     }

And use your callbackManager.onActivityResult() method of your activity or fragment onActivityResult method.

    @Override
       public void onActivityResult(int requestCode, int resultCode, Intent data) {
         callbackManager.onActivityResult(requestCode, resultCode, data);
         super.onActivityResult(requestCode, resultCode, data);
      }

1. Go to Android Studio | New Project | Minimum SDK
2. Select "API 15: Android 4.0.3" or higher and create your new project.
3. In your project, open
your_app | Gradle Scripts | build.gradle
4. Add the Maven Central Repository to build.gradle before dependencies:

      repositories {
          mavenCentral()
      } 

5. Add compile 'com.facebook.android:facebook-android-sdk:[4,5)' to your build.gradle dependencies.

> string.xml

           <string name="facebook_app_id">2229060580447282</string>
           <string name="fb_login_protocol_scheme">fb2229060580447282</string>

> menifest.xml

//permission

    <uses-permission android:name="android.permission.INTERNET"/>

//applicaltion tag
    <meta-data android:name="com.facebook.sdk.ApplicationId" 
        android:value="@string/facebook_app_id"/>
    
    <activity android:name="com.facebook.FacebookActivity"
        android:configChanges=
                "keyboard|keyboardHidden|screenLayout|screenSize|orientation"
        android:label="@string/app_name" />
    <activity
        android:name="com.facebook.CustomTabActivity"
        android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.VIEW" />
            <category android:name="android.intent.category.DEFAULT" />
            <category android:name="android.intent.category.BROWSABLE" />
            <data android:scheme="@string/fb_login_protocol_scheme" />
        </intent-filter>
    </activity>

 Note:  Please Config your manifest and gradle before using this code.